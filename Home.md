# Xi-LAB-Dashboard
Das Dashboard basiert auf der open source Plattform [OpenRemote 3](https://openremote.io) ([Github](https://github.com/openremote/openremote/))

Zum Starten des Service ist eine aktuelle Version von [Docker Desktop](https://www.docker.com/products/docker-desktop) notwendig.
Verifizieren Sie die erfolgreiche Installation mithilfe des Kommandos: `docker-compose version`.

Das herunterladen, sowie starten aller erforderlichen Daten wird automatisch anhand der vorkonfigurierten docker-compose.yml (Link einfügen) Datei vorgenommen. Diese muss heruntergeladen und in einen beliebigen Ordner abgelegt werden.

Die erforderlichen Daten werden anhand der folgenden Kommandos automatisch heruntergeladen und gestartet. Sie müssen in einer Eingabeaufforderung im Ordner der die docker-compose.yml Datei enthält ausgeführt werden.

```
    docker-compose pull
    docker-compose -p openremote up
```
Der Service ist nun unter der URL [https://localhost](https://localhost) zugänglich und kann über den Adminzugang in Betrieb genommen werden

## Datenquellen hinzufügen / konfigurieren 
## Regeln Hinzufügen
### Flow
### When-Then
### Groovy
## Dashboards hinzufügen / konfigurieren
