Das Skript zum erzeugen von Backups liegt in `$HOME/backups` (`create_backup.sh`). Falls sich an den Pfaden auf dem Server etwas ändert, müssen die Variablen APP_DIR und BACKUP_DIR angepasst werden.

Diese Schnipsel `> /dev/null 2>&1` hinter Docker-Operationen sorgen dafür, dass die Konsole nicht mit zusätzlichen Logs der Docker-Container vollläuft.

```
#!/bin/bash

APP_DIR="$HOME/atag_editor"
BACKUP_DIR="$HOME/backups"

# Stop the database (required)
cd $APP_DIR

echo "Stopping database..."

docker compose -f docker-compose.prod.yml stop neo4j > /dev/null 2>&1

if [ $? -eq 0 ]; then
    echo "Database stopped."
else
    echo "Error: Failed to stop the database."
    exit 1
fi

# Create the backup directory if it doesn't exist
mkdir -p "$BACKUP_DIR"

# Generate the timestamped filename for the backup
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="backup_hildegard_${TIMESTAMP}.dump"

echo "Creating backup..."

# Create the neo4j.dump file with a temporary neo4j-admin container and rename it
docker run --interactive --tty --rm \
   --volume=$HOME/hildegard/atag_editor/neo4j/data:/data \
   --volume=$BACKUP_DIR:/backups \
   neo4j/neo4j-admin:latest \
bash -c "neo4j-admin database dump neo4j --to-path=/backups && mv /backups/neo4j.dump /backups/${BACKUP_FILE}" > /dev/null 2>&1

if [ $? -eq 0 ]; then
   echo "Backup created successfully: $BACKUP_FILE"
else
   echo "Error: Backup failed. The database may be in use. Please stop the database and try again."
fi

echo "Restarting database..."

# Restart the database
# TODO: Use prod file
docker compose -f docker-compose.prod.yml up neo4j -d > /dev/null 2>&1

echo "Database restarted."
```