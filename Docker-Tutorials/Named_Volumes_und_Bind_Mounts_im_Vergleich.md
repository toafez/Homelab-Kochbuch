[Zurück zum Inhaltsverzeichnis](https://github.com/toafez/Homelab-Kochbuch/tree/main)

# Named Volumes vs. Bind Mounts

## Named Volumes
_Named Volumes_ werden für interne Anwendungsoperationen wie Datenbanken (_PostgreSQL, MariaDB etc._), automatisch verwaltete Konfigurationen oder sensible Anwendungsdaten verwendet, die von der Anwendung selbst erstellt und in einem von Docker lokal verwalteten Speicherpfad für Volumes (_volumes storage path_) persistent gespeichert werden. Sie bieten bessere Performance, Datenschutz und Portabilität, da die Daten nicht direkt auf dem Host-System einsehbar sind. _Named Volumes_ werden sowohl im `volumes:`-Eintrag eines Services als Referenz als auch in der globalen `volumes:`-Sektion am Ende des Stacks als Definition konfiguriert. Wichtig zu erwähnen ist hierbei, dass ein Named Volume keine Pfad-Präfixe wie `./` oder `../` enthalten darf.

### Beispiel:
  - **Referenz im Service `db`**
    ```
    db:
      volumes:
        - pgdata:/var/lib/postgresql:rw
    ```

  - **Definition in der globalen `volumes:`-Sektion**
    ```
    volumes:
      pgdata:
    ```

In normalen Docker-Umgebungen befindet sich der Speicherpfad für _Named Volumes_ in der Regel unter `/var/lib/docker/volumes/`. Auf einem UGREEN-NAS mit UGOS Pro unter Verwendung der Docker-App liegt dieser Pfad jedoch z.B. unter `/volume[X]/@docker/volumes/`. Eine Übersicht aller vorhandenen Volumes erhält man durch den Befehl:

```
sudo docker volume ls
```

Detaillierte Informationen zu einem bestimmten Volume inklusive des tatsächlichen Mountpfades zeigt der Befehl:

```
sudo docker volume inspect [VOLUME_NAME]
```

Nachdem der zugehörige Container bzw. das Projekt gestoppt und aus der Docker-App vollständig gelöscht wurde, kann ein Named Volume mit folgendem Befehl gelöscht werden.

```
sudo docker volume rm [VOLUME_NAME]
```

## Bind Mounts
_Bind Mounts_ beziehen sich auf unmittelbar erreichbare Pfade des Host-Systems, auf die der Nutzer direkt zugreifen muss, wie beispielsweise persönliche Daten, Konfigurationsdateien oder Backups. Die Pfade müssen dabei entweder relativ zum Ort des Projektverzeichnisses oder absolut angegeben werden. Diese Pfade werden nur als Referenz im `volumes:`-Eintrag des Services angegeben und erfordern keine globale Definition in der `volumes:`-Sektion am Ende des Stacks.

### Beispiel:

  - **Relative Pfadangabe bezogen auf das beispielhaft genannte Projektverzeichnis `/volume1/docker/project`**
    ```
    volumes:
      - ./data:/app/data:rw
        (Der absolute Pfad entspricht in diesem Beispiel "/volume1/docker/project/data")
      - ../../backup/project:/app/data/export:rw
        (Der absolute Pfad entspricht in diesem Beispiel "/volume1/backup/project")
    ```
    
  - **Absolute Pfadangabe**
    ```
    volumes:
      - /volume1/docker/project/data:/app/data:rw
      - /volume1/backup/project:/app/data/export:rw
    ```

