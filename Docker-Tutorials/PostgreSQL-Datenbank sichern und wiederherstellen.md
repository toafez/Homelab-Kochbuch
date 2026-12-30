[Zurück zum Inhaltsverzeichnis](https://github.com/toafez/Homelab-Kochbuch/tree/main)

## PostgreSQL-Datenbank sichern und wiederherstellen

In diesem Beispiel wird zunächst eine PostgreSQL-Datenbank aus einem aktuellen Docker-Compose-Stack exportiert. Im nächsten Schritt wird die exportierte Datenbank in eine Datenbank eines neuen Docker-Compose-Stacks importiert.
Ersetze dabei `[DATENBANK-DIENSTNAME]`, `[BENUTZERNAME]` und `[DATENBANKNAME]` durch die entsprechenden Werte deines aktuellen Docker-Compose-Stacks. In diesem Beispiel heißen sie `db`, `db-user` und `db-name`. 
Führe die Befehle jeweils im entsprechenden Verzeichnis des Docker-Projekts aus, in dem sich die Docker-Compose-Datei befindet. Beim Wiederherstellen muss sich die zuvor erstellte Datenbank-Dump-Datei `dump.sql` ebenfalls in diesem Verzeichnis befinden. Du kannst auch den absoluten Dateipfad zu dieser Datei angeben. 

_***Hinweis 1:*** Texte in Großbuchstaben innerhalb eckiger Klammern dienen als Platzhalter und müssen durch eigene Angaben ersetzt werden, können aber an einigen Stellen auch nur der Information dienen. Es ist zu beachten, dass die eckigen Klammern Teil des Platzhalters sind und beim Ersetzen durch eigene Angaben ebenfalls entfernt werden müssen._

_***Hinweis 2:*** Der Befehl `docker compose down` entfernt Container und Netzwerke, löscht aber normalerweise keine benannten Volumes. Wenn du die darin gespeicherten Daten behalten möchtest, verwende dabei **nicht** die Option `-v`._

## Die PostgreSQL Datenbank des aktuellen Docker-Projekts sichern

- #### Das aktuelle Docker-Projekt und alle in der Docker-Compose-Datei definierten Dienste stoppen
  Die Anwendung und die mit ihr verbundenen Container müssen heruntergefahren werden. Dadurch werden beispielsweise Schreibzugriffe der Anwendung während des Datenbank-Exports vermieden.
  ```
  sudo docker compose down
  ```

- #### Nur die Datenbank starten
  Um das Risiko inkonsistenter Daten zu reduzieren, wird beim Sichern oder Wiederherstellen lediglich die Datenbank gestartet. Die Anwendung selbst sowie weitere Dienste, die auf die Datenbank zugreifen könnten, werden hingegen nicht gestartet. 
  ```
  sudo docker compose up -d [DATENBANK-DIENSTNAME]
  ```
   *Beispiel:*
    ```
    sudo docker compose up -d db
    ```

- #### PostgreSQL-Datenbank-Dump-Datei erstellen
  Nachdem die Datenbank gestartet wurde, kann ein entsprechender Datenbank-Dump erstellt werden.
  ```
  sudo docker compose exec -T [DATENBANK-DIENSTNAME] pg_dump -U [BENUTZERNAME] -d [DATENBANKNAME] --clean --if-exists --no-owner --no-privileges > dump.sql
  ```
  *Beispiel:*
    ```
    sudo docker compose exec -T db pg_dump -U db-user -d db-name --clean --if-exists --no-owner --no-privileges > dump.sql
    ```

    ***Hinweis:*** Die Option `--clean --if-exists` sorgt dafür, dass vorhandene Objekte vor dem Wiederherstellen gelöscht werden. Dadurch können bestehende Tabellen und Daten in der Zieldatenbank ersetzt werden. Stelle deshalb sicher, dass du die richtige Zieldatenbank verwendest.

- #### PostgreSQL-Datenbank-Dump-Datei überprüfen
  Die PostgreSQL-Datenbank-Dump-Datei wird im aktuellen Verzeichnis des Docker-Projekts erstellt, in dem sich auch die Docker-Compose-Datei befindet. Prüfe im aktuellen Verzeichnis, ob die Datei vorhanden und nicht leer ist.
  ```
  ls -lh dump.sql
  ```

- #### Datenbankdienst wieder stoppen
  ```
  sudo docker compose stop [DATENBANK-DIENSTNAME]
  ```
    *Beispiel:*
    ```
    sudo docker compose stop db
    ```
    Bewahre die eben erstellte SQL-Datei sicher auf und kopiere sie bei Bedarf in das Verzeichnis des neuen Docker-Projekts, in dem sich auch die neue Docker-Compose-Datei befindet.
  
## Die gesicherte PostgreSQL-Datenbank-Dump-Datei wiederherstellen

  Die folgenden Schritte beziehen sich auf das Wiederherstellen der zuvor gesicherten PostgreSQL-Datenbank-Dump-Datei. Achte darauf, dass die Docker-Compose-Konfiguration und die Zugangsdaten mit den zuvor verwendeten Werten übereinstimmen.

- #### Das neue, noch weitgehend leere Docker-Projekt bzw. den Docker-Compose-Stack herunterfahren.
  ```
  sudo docker compose down
  ```
  
- #### Nur den Datenbankdienst starten
  ```
  sudo docker compose up -d [DATENBANK-DIENSTNAME]
  ```
   *Beispiel:*
    ```
    sudo docker compose up -d db
    ```

  - #### Warten, bis PostgreSQL-Datenbank bereit ist
  ```
  sudo docker compose exec [DATENBANK-DIENSTNAME] pg_isready -U [BENUTZERNAME] -d [DATENBANKNAME]
  ```
   *Beispiel:*
    ```
    sudo docker compose exec db pg_isready -U db-user -d db-name
    ```
    
    Wenn PostgreSQL-Datenbank noch nicht bereit ist, kurz warten und den Befehl erneut ausführen.

- #### PostgreSQL-Datenbank-Dump-Datei importieren 
  ```
  sudo docker compose exec -T [DATENBANK-DIENSTNAME] psql -U [BENUTZERNAME] -d [DATENBANKNAME] < dump.sql
  ```
   *Beispiel:*
    ```
    sudo docker compose exec -T db psql -U db-user -d db-name < dump.sql
    ```

- #### Datenbankdienst wieder stoppen
    ```
    sudo docker compose stop [DATENBANK-DIENSTNAME]
    ```
*Beispiel:*
    ```   
    sudo docker compose stop db
    ```  

- #### Das neue Docker-Projekt und alle in der Docker-Compose-Datei definierten Dienste starten     
  *Beispiel:*
    ```   
    sudo docker compose up -d
    ```  

Der letzte Befehl startet alle in der Compose-Datei definierten Dienste.

Hinweis: Im Sicherungsbefehl wird pg_dump verwendet, im Wiederherstellungsbefehl psql. Die Ausgabeumleitung > beziehungsweise Eingabeumleitung < wird von deiner Shell auf dem Host verarbeitet, nicht im Container.
