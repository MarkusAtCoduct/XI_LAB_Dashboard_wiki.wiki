# Xi-LAB-Dashboard
Das Dashboard basiert auf der open source Plattform [OpenRemote 3](https://openremote.io) ([Github](https://github.com/openremote/openremote/))

Zum Starten des Service ist eine aktuelle Version von [Docker Desktop](https://www.docker.com/products/docker-desktop) notwendig.
Verifizieren Sie die erfolgreiche Installation mithilfe des Kommandos: `docker-compose version`.

Das herunterladen, sowie starten aller erforderlichen Daten wird automatisch anhand der vorkonfigurierten docker-compose.yml (Link einfügen) Datei vorgenommen. Diese muss heruntergeladen und in einen beliebigen Ordner abgelegt werden.

Die folgenden Kommandos starten den Service. Sie müssen in einer Eingabeaufforderung im Ordner der die docker-compose.yml Datei enthält ausgeführt werden (`cd /pfad/zu/docker-compose.yml`)

```
    docker-compose pull
    docker-compose -p openremote up
```
Der Service ist nun unter der URL [https://localhost](https://localhost) zugänglich und kann über den Adminzugang in Betrieb genommen werden
#### Adminzugang
Username: admin  
Passwort: secret  

Dieser kann innerhalb der Plattform oder im vorhinein durch Anpassen der docker-compose.yml verändert werden.

## Konfiguration: docker-compose.yml
## Datenquellen hinzufügen / konfigurieren 
## Regeln Hinzufügen
### Flow
### When-Then
### Groovy
## Dashboards hinzufügen / konfigurieren

## Vorkonfigurierte Datenbanken
Im Wurzelverzeichnis dieses Repos befinden sich vorkonfigurierte Datenbanken, die nach belieben aufgespielt werden können.  
Sie dienen der Veranschaulichung der Erstellung von Datenquellen und bilden bestimmte Szenarien ab.  


`docker exec -i custom-postgresql-1 /bin/bash -c "PGPASSWORD=postgres psql --username postgres openremote" < ./test.sql`
