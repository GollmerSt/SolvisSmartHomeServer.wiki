## Java

Der SolvisSmartHome-Server benötigt die Laufzeitumgebung von Java (JRE). Auf Windows-Systemen stehen Installtionsdateien unter folgendem Link zur Verfügung: https://www.java.com/en/download/

Unter Linux gibt es ebenfalls Oracle-JRE. Ich habe OpenJDK verwendet, es soll zwar weniger performant sein, wegen der neuen Lizenz-Politik von Oracle verwende ich OpenJDK, das wie folgt installiert werden kann (unter Raspbian Stretch, sollte bei anderen Distributionen ähnlich sein):

Mit
> apt search openjdk-.*-jre*

kann man sich die aktuellen JRE-Versionen für das aktuell installierte Betriebssystem ansehen.

Die aktuell stabile Version 9 für Raspbian (hier Stretch) wird dann wie folgt installiert:
> apt install openjdk-9-jre
 
Die installierte Version kann dann über
> java -version

angezeigt werden.

Getestet wurde es auf Windows mit der Oracle-JRE-Version jre1.8.0_251, auf der Linux-Seite (Raspbian) mittels OpenJDK 9.

## SolvisSmartHome-Server Linux-Installation
### Dateien des Linux-Installationspaketes

Das Installationspaket beinhaltet folgende Dateien:

Datei | Bedeutung
------|----------
Makefile | Zur Installation
SolvisSmartHomeServer.jar | Das eigentliche Programm
SolvisSmartHomeServer.pdf | Diese Dokumentation
base.xml.new | Steuerdatei mit den Basis-Daten
base.xsd | XML Schema hierzu
SolvisSmartHomeServer.service | SystemD-Datei für die Service-Einrichtung
DebugSolvisSmartHomeServer.service | SystemD-Datei für die Service-Einrichtung im Debug-Mode (Remote-Debugging)
CHANGES.txt | Datei mit den Änderungen
mqtt-client.0.SolvisSmartHomeServer.json | JSON-Objekt-Liste für IoBroker unter Verwendung des MQTT-Client
73_SolvisClient.pm | FHEM-Modul

### Anpassung der Datei *base.xml*

Im Paket liegt die Datei *base.xml.new*. Diese ist in *base.xml* umzubenennen und dann entsprechend anzupassen.

### Installation des Servers mittels Make

Zur Installation dient das beiliegende Makefile.

Es wird wie folgt aufgerufen:

> sudo make Installationsart

Die Aufrufmöglichkeiten werden im Anhang D näher aufgeführt, hier werden nur die wichtigsten genannt, welche zur Erstinstallation und später zum Update notwendig sind.

Bei der Erstinstallation wird das Makefile wie folgt starten:

> sudo make install

Nur wenn der SolvisSmartHome-Server nicht auf dem gleichen System wie Fhem läuft, sind die anderen installationsarten interessant (Fhem-Client wird nicht installiert bei “sudo make installSolvis”).
