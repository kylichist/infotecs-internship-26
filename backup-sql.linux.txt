#!/usr/bin/env bash
set -Eeuo pipefail

# Crontab job example:
# 5 1 * * 1-5 /path/to/backup-sql.sh /path/to/config.config

CONFIG="$1"
[[ -r "$CONFIG" ]] || {
  echo "[FATAL] $(date '+%F %T') Config file not readable"
  exit 1
}

while IFS= read -r line; do
  line=${line%%#*}
  [[ -z "$line" ]] && continue

  if [[ $line =~ ^[[:space:]]*([A-Za-z_][A-Za-z0-9_]*)[[:space:]]*=[[:space:]]*(.*)$ ]]; then
    key=${BASH_REMATCH[1]}
    value=${BASH_REMATCH[2]}
    export "$key=$value"
  else
    printf '[WARN] invalid config line: %s\n' "$line" >&2
  fi
done < "$CONFIG"

: "${DB_HOST:?missing DB_HOST}"
: "${DB_USER:?missing DB_USER}"
: "${DB_PASS:?missing DB_PASS}"
: "${DB_BASE:?missing DB_BASE}"
: "${BACKUP_PATH:?missing BACKUP_PATH}"
: "${BACKUP_PREFIX:?missing BACKUP_PREFIX}"
: "${BACKUP_COUNT:?missing BACKUP_COUNT}"

mkdir -p "$BACKUP_PATH"

TIMESTAMP=$(date '+%Y.%m.%d_%H%M%S')
SQL_DUMP_FILE="$BACKUP_PATH/$BACKUP_PREFIX.$TIMESTAMP.sql"
BACKUP_FILE="$BACKUP_PATH/$BACKUP_PREFIX.$TIMESTAMP.tar.gz"
LOG_FILE="$BACKUP_PATH/$BACKUP_PREFIX.$TIMESTAMP.log"

log() {
  printf '[%s] %s\n' "$(date '+%F %T')" "$1" | tee -a "$LOG_FILE"
}

trap 'log "ERROR: unexpected failure at line $LINENO"' ERR

log "Backup started"

[[ -d "$BACKUP_PATH" ]] || {
  log "ERROR: backup directory does not exist"
  exit 2
}

FREE_MB=$(df -Pm "$BACKUP_PATH" | awk 'NR==2 {print $4}')
if (( FREE_MB < 1024 )); then
  log "ERROR: insufficient disk space (${FREE_MB}MB free)"
  exit 3
fi

export PGPASSWORD="$DB_PASS"

log "Dumping PostgreSQL database to $SQL_DUMP_FILE"
if ! pg_dump -h "$DB_HOST" -U "$DB_USER" "$DB_BASE" > "$SQL_DUMP_FILE"; then
  log "ERROR: pg_dump failed (connection or server error)"
  unset PGPASSWORD
  exit 4
fi

log "Archiving SQL dump to $BACKUP_FILE"
if ! tar -czf "$BACKUP_FILE" -C "$BACKUP_PATH" "$(basename "$SQL_DUMP_FILE")"; then
  log "ERROR: tar compression failed"
  rm -f -- "$SQL_DUMP_FILE"
  unset PGPASSWORD
  exit 5
fi

rm -f -- "$SQL_DUMP_FILE"
unset PGPASSWORD

log "Rotating old backups (archives + logs)"

mapfile -t BACKUPS < <(
  ls -1t "$BACKUP_PATH"/"$BACKUP_PREFIX".*.tar.gz 2>/dev/null | sort
)
EXCESS=$(( ${#BACKUPS[@]} - BACKUP_COUNT ))
if (( EXCESS > 0 )); then
  for (( i=0; i<EXCESS; i++ )); do
    ARCHIVE="${BACKUPS[i]}"
    LOG="${ARCHIVE%.tar.gz}.log"
    log "Removing old backup $ARCHIVE and log $LOG"
    rm -f -- "$ARCHIVE" "$LOG"
  done
fi


log "Backup completed successfully"
exit 0
