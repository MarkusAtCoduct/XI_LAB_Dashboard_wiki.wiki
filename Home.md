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
#
### Adminzugang
Username: admin  
Passwort: secret  

Dieser kann innerhalb der Plattform oder im vorhinein durch Anpassen der docker-compose.yml verändert werden.
#

## Konfiguration: docker-compose.yml
Zur rudimentären Konfiguration des Service dient die `docker-compose.yml`. Sie bietet die Möglichkeit einzelne anwendungsspezifische Umgebungsvariablen zu verändern, um beispielsweise einen SMTP Server einzubinden oder das Admin Passwort festzulegen. 


### SMPT Server einbinden  
Innerhalb der `docker-compose.yml` befindet sich eine Sektion, die durch die durch den Kommentar `#SMTP setup` gekennzeichnet ist. Hier lassen sich die relevanten Daten eines SMTP Servers eintragen. Dieser dient dann dem Versand von E-mails an die User, beispielsweise bei auslösen einer vorher eingestellten Regel.

```
    OR_EMAIL_HOST: ${OR_EMAIL_HOST:-}
    OR_EMAIL_USER: ${OR_EMAIL_USER:-}
    OR_EMAIL_PASSWORD: ${OR_EMAIL_PASSWORD:-}
    OR_EMAIL_X_HEADERS: ${OR_EMAIL_X_HEADERS:-}
    OR_EMAIL_FROM: ${OR_EMAIL_FROM:-}
    OR_EMAIL_ADMIN: ${OR_EMAIL_ADMIN:-}
```
### Admin Passwort verändern
Durch den Kommentar `#Server setup` gekennzeichnet befinden sich die Konfigurationsparameter für:
* .. den Hostnamen (also die IP auf der der Service zu erreichen ist)
* .. das Admin Passwort (das Passwort, welches dem Usernamen "Admin" zugewiesen ist und zur initialen Konfiguration nötig ist)
* .. den SSL Port (der Port auf den der Proxy Server der den Service hostet)
```
    OR_HOSTNAME: ${OR_HOSTNAME:-localhost}
    OR_ADMIN_PASSWORD: ${OR_ADMIN_PASSWORD:-secret}
    OR_SSL_PORT: ${OR_SSL_PORT:-443}
```
## Datenquellen hinzufügen / konfigurieren 
## Regeln Hinzufügen
### Flow
### When-Then
### Groovy
## Dashboards hinzufügen / konfigurieren
Um ein neues Dashboard hinzuzufügen, muss auf den Reiter **`Dashboards`** auf der Plattform navigiert werden. Hier wird dann durch klicken auf das **`+`** Symbol und auswählen einer Größe ein neues Dashboard angelegt. Dieses hat standardmäßig den Namen **"Dashboard[aufsteigende Ziffer]"** und kann durch klicken der **`Modify`** Schaltfläche bearbeitet werden. 
   
Die auf der rechten Seite befindlichen `WIDGETS` lassen sich nun durch ziehen auf dem Dashboard platzieren sowie skalieren. Erneutes klicken auf ein platziertes Widget versetzt es in den Bearbeitungsmodus. Hier können dem Widget über die Schaltfläche **`+ Attribute`** beliebig viele Attribute von Datenquellen hinzugefügt werden.  
  
Ein Widget kann von einem Dashboard gelöscht werden, indem es in den Bearbeitungsmodus versetzt wird und die unten-rechts befindliche Schaltfläche **`Delete Component`** geklickt wird.  
  
Um ein Dashboard zu speichern kann die Schaltfläche **`Save`** geklickt werden.

## Vorkonfigurierte Datenbanken  
Im Wurzelverzeichnis dieses Repos befinden sich vorkonfigurierte Datenbanken, die nach belieben aufgespielt werden können.  
Sie dienen der Veranschaulichung der Erstellung von Datenquellen und bilden bestimmte Szenarien ab.  

Zum Aufspielen der verschiendenen Datenbanken, wird der Service wie zuvor beschrieben gestartet. Nachdem verifiziert wurde, dass die Plattform erreichbar und interaktiv ist, kann das unten aufgeführte Kommando in einer Eingabeaufforderung ausgeführt werden. Hierbei ist zu beachten, dass `Datenbankname` zuvor durch die gewünschte Datenbank zu ersetzen ist.  
Hierfür stehen zur Verfügung:
* `bewässerungstechnik.sql`
* `beispielKonfiguration.sql`
# 

```
docker exec -i custom-postgresql-1 /bin/bash -c "PGPASSWORD=postgres psql --username postgres openremote" < ./Datenbankname.sql
```
#
## Datenbank Vorkonfigurieren  
Sollte eine eigene Initialkonfiguration benötigt werden, so ist das Erstellen eines eigenen Datenbankdump (der Inhalt einer bestehenden Datenbank wird in einer Datei zusammengefasst) notwendig.  
Hierfür muss zunächst der OpenRemote Service gestartet und wie gewünscht mit Datenquellen, Regeln und Dashboards gefüllt werden.
  
  
Die hier beschriebene Methode setzt die Software [pgAdmin4](https://www.pgadmin.org/download/) voraus.  
  
#
Nach dem Starten der Software, muss eine Verbindung zur Datenbank hergestellt werden. Dazu klickt man auf die Schaltfläche `"Object" -> "Register" -> "Server"`.  
<details>
<summary>Bild anzeigen..</summary>  
<p align="center">    
<img src="https://github.com/MarkusAtCoduct/XI_LAB_Dashboard_wiki/blob/main/images/pgAdmin_01.png" alt="01" width="300"/>
</p> 
</details>  
  
#
Ein Fenster öffnet sich, unter dessen `"General"` Reiter der Name der Datenbank `"openremote"` eingetragen werden muss.
<details>
<summary>Bild anzeigen..</summary> 
<p align="center">   
<img src="https://github.com/MarkusAtCoduct/XI_LAB_Dashboard_wiki/blob/main/images/pgadmin_02.png" alt="02" width="300"/>
</p> 
</details>  
  
#
Daraufhin kann in den Reiter ´"Connection"´ gewechselt werden. Hier muss der `Hostname` "localhost" eingetragen und der `Port` zu "5433" geändert werden. Ebenso muss das Passwort angegeben werden, dieses ist standardmäßig `postgres`.  
Nun kann die Schaltfläche "Save" geklickt werden und die Software verbindet sich mit der Datenbank.  
  
<details>
<summary>Bild anzeigen..</summary> 
<p align="center">   
<img src="https://github.com/MarkusAtCoduct/XI_LAB_Dashboard_wiki/blob/main/images/pgadmin_03.png" alt="03" width="300"/>  
</p> 
</details>  
  
#
Nun kann die Datenbank im "Browser" durch klicken auf `openremote -> Databases -> openremote` aufgeklappt werden.
  
<details>
<summary>Bild anzeigen..</summary> 
<p align="center">   
<img src="https://github.com/MarkusAtCoduct/XI_LAB_Dashboard_wiki/blob/main/images/pgadmin_04.png" alt="03" width="300"/>  
</p> 
</details> 
  
#
Unter dem Reiter "Tools" kann jetzt der Eintrag "Backup..." gewählt werden, woraufhin sich dessen Konfigurationsfenster öffnet.

<details>
<summary>Bild anzeigen..</summary> 
<p align="center">   
<img src="https://github.com/MarkusAtCoduct/XI_LAB_Dashboard_wiki/blob/main/images/pgadmin_05.png" alt="03" width="300"/>  
</p> 
</details>  
  
#
Als letzter Schritt muss nun lediglich ein Dateiname und ein Speicherort für die zu exportierende Datenbank gewählt und auf die Schaltfläche "Backup" geklickt werden.

<details>
<summary>Bild anzeigen..</summary> 
<p align="center">   
<img src="https://github.com/MarkusAtCoduct/XI_LAB_Dashboard_wiki/blob/main/images/pgadmin_06.png" alt="03" width="300"/>  
</p> 
</details>  
  
#
Die Datenbank íst nun als .sql Datei am zuvor ausgewählten Speicherort zu finden und kann wie die anderen zuvor konfigurierten Datenbanken nach belieben in den Service eingespielt werden.