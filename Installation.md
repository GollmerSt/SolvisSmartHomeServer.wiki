## Java

Der SolvisSmartHome-Server benötigt die Laufzeitumgebung von Java (JRE). Auf Windows-Systemen stehen Installtionsdateien unter folgendem Link zur Verfügung: https://www.java.com/en/download/

Unter Linux gibt es ebenfalls Oracle-JRE. Ich habe OpenJDK verwendet, es soll zwar weniger performant sein, wegen der neuen Lizenz-Politik von Oracle verwende ich OpenJDK, das wie folgt installiert werden kann (unter Raspbian Stretch, sollte bei anderen Distributionen ähnlich sein):

Mit
> `apt search openjdk-.*-jre*`

kann man sich die aktuellen JRE-Versionen für das aktuell installierte Betriebssystem ansehen.

Die aktuell stabile Version 9 für Raspbian (hier Stretch) wird dann wie folgt installiert:
> `apt install openjdk-9-jre`
 
Die installierte Version kann dann über
> `java -version`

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

Im Paket liegt die Datei *base.xml.new*. Diese ist in *base.xml* umzubenennen und dann entsprechend anzupassen. Die Anpassungsmöglichkeiten sind auf der Page [Anpassung der *base.xml*](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/Anpassung-der-base.xml) beschrieben.

### Installation des Servers mittels Make

Zur Installation dient das beiliegende Makefile.

Es wird wie folgt aufgerufen:

> `sudo make Installationsart`

Die Aufrufmöglichkeiten werden im Anhang D näher aufgeführt, hier werden nur die wichtigsten genannt, welche zur Erstinstallation und später zum Update notwendig sind.

Bei der Erstinstallation wird das Makefile wie folgt starten:

> `sudo make install`

Nur wenn der SolvisSmartHome-Server nicht auf dem gleichen System wie Fhem läuft, sind die anderen Installationsarten interessant (Fhem-Client wird nicht installiert bei “sudo make installSolvis”).

###	Generieren der AES-Schlüssel für das Solvis-Zugriffspasswort sowie für die Mail
Ab Version 1.00.02 sind die Passworte AES-256-Verschlüsselt in die base.xml einzutragen. Nur das Passwort der Solvis-Anlage kann – wegen der Abwärtskompatibilität - NOCH im Klartext eingetragen werden. Auf längere Sicht sollte jedoch auch bei der Solvis-Anlage auf das verschlüsselte Password übergegangen werden. Um die verschlüsselten Passworte zu erhalten, ist das Makefile wie folgt aufzurufen:

> `sudo make crypt`

Es wird dann anschließend nach dem zu verschlüsselnden Wort gefragt. Danach erfolgt die Ausgabe des verschlüsselnden Wertes.
Diesen Befehl kann man auch schon aufrufen, bevor man die *base.xml* fertig bearbeitet hat.

### Senden einer Testmail
Um die Funktionalität der Mail zu testen, kann das Makefile wie folgt gestartet werden:

> `sudo make testmail`

Anschließend wird mit den Daten der base.xml-Datei eine Testmail verschickt. Diese Make-Funktion arbeitet lokal in dem Verzeichnis, in dem das Makefile liegt und berücksichtigt die dort liegende base.xml.

Sollte man beim Austesten des Mail-Versands die base.xml geändert haben, ist anschließend noch ein `sudo make update` notwendig.

### Automatisches Anlernen der Grafiken
Nach `sudo make install` oder `sudo make installSolvis` kann der Server auf dem System ausgeführt werden.

Wie unter 7.1 und 7.2 erwähnt wird, muss als Erstes der Server die Grafiken der Solvis-Anlage lernen.

Dazu ist erst die Solvis-Anlage wie folgt einzurichten: (Ab Version 1.02.00 nicht mehr nötig)

* Unter „Sonstig./Anlagenstatus“ ist der Bildschirm des Warmwasser-Heizkreises auszuwählen

Nun kann der Learn-Modus mittels des Makefiles wie folgt gestartet werden:

> `sudo make  learn`

Nun beginnt das Lernen der Grafiken. Dieses Anlernen ist etwas kritisch. Man sollte dabei die Terminal-Ausgaben als auch den Solvis-Bildschirm im Auge behalten. Da die SolvisControl leider manchmal Touchs verschluckt, kann der Learn-Vorgang fehlerhaft sein. Ich habe sehr viel Aufwand dazu verwendet, dass dies erkannt wird und in den meisten Fällen wird auch richtig darauf reagiert und der fehlgelaufene Lern-Vorgang wird wiederholt. 100%ig ist es noch nicht, ganz selten muss man den Lernvorgang wiederholen.

Sollte er nicht durchlaufen, bitte nochmal versuchen, wenn kein prinzipielles Problem (z.B. mit der speziellen Anlagenkonfiguration) vorliegt, sollte er dann fehlerfrei durchkommen.

#### Zu beachten:

> Während des Anlernens sollte niemand unter der Dusche stehen, da kurz die Warmwasser-Pumpe ein- /ausgeschaltet wird um die Grafik einer eingeschalteten Pumpe zu lernen (ca. 4s). Je nach Kesseltemperatur kann das zu Überraschungen führen.

### Starten des Servers auf der Console
Will man die Meldungen des Servers direkt sehen, kann man den Server auch in der Console mittels folgenden Make-Aufrufs starten:

> `sudo make  foreground`

Das empfiehlt sich auch für die ersten Beobachtungen nach einer Neuinstallation.

### Einrichten des Servers als Service
Ist der Lernvorgang erfolgreich, ist der Server als Service einzurichten. Das erfolgt mit folgendem Makefile-Aufruf:

> `make installService`

Hierbei werden die Datei *SolvisSmartHomeServer.service* bzw. *DebugSolvisSmartHomeServer.service* in das Verzeichnis `/etc/systemd/system` abgelegt, anschließend der Service enabled und gestartet.

Der Server sollte nicht gleichzeitig im debug und normalem Mode gestartet sein. Nur der zuerst gestartete würde dann laufen.

U.a. stehen folgende Befehle zur Verfügung, hierbei ist <server> im normalen mode „SolvisSmartHomeServer“, im Debug-Mode *DebugSolvisSmartHomeServer*:

Make-Befehl                       | Bedeutung
--------------------------------- | ----
`sudo systemctl status <server>`  | Liefert den aktuellen Status des Servers
`sudo systemctl start <server>`   | Startet den Server
`sudo systemctl stop <server>`    | Stoppt den Service
`sudo systemctl restart <server>` | Beendet den Server und startet ihn wieder neu
`sudo systemctl disable <server>` | Disabled den Dienst, der Server wird nach dem nächsten Boot-Vorgang nicht mehr automatisch gestartet
`sudo systemctl enable <server>`  | Enabled den Dienst, der Server wird nach dem nächsten Boot-Vorgang wieder automatisch gestartet.

Der Server sollte nun bei jedem Bootvorgang gestartet werden.
### Einrichten des Fhem-Clients unter Linux
Die Datei „73_SolvisClient.pm“ wurde durch das Makefile in das FHEM-Verzeichnis kopiert.

Läuft FHEM auf einem anderen System kann das durch

> `sudo make installFHEM`

erfolgen.

Nach einem FHEM-Neustart kann das Modul mittels folgender Define-Anweisung in FHEM eingebunden werden:

> `define <Anlagen-Id wie in base.xml> SolvisClient <tcp-ip-Adresse des Servers>:10735`

Meistens wird der Server auf dem System des SmartHome-Systems laufen. Dann reicht folgende Anweisung:

> `define <Anlagen-Id wie in base.xml> SolvisClient localhost:10735`

Zum ersten Einrichten reicht das schon. Die Readings der Solvis-Anlage sollten jetzt schon erscheinen. Auch die entsprechenden Pull-Down-Menüs für die möglichen SET/GET-Befehle sollten jetzt auswählbar sein.

Die Dokumentation des FHEM-Moduls ist wie üblich über das Web-Interface von FHEM ereichtbar und ist daher nicht Bestandteil dieser Dokumentation.

### Update des Servers

Solange der Server noch nicht als Service in das System eingebunden ist (mittels sudo make installService) reicht es, einfach sudo make install aufzurufen.

Ist der Service integriert, sollte folgender Make-Aufruf genutzt werden:

> `sudo make update`

Der bewirkt, dass zuerst der Service gestoppt wird, dann die Dateien ausgetauscht werden und zum Schluss der Service wieder gestartet wird.
Falls der Fhem-Client „73_SolvisClient.pm“ upgedatet worden sein sollte, sicherheitshalber Fhem mittels

> `shutdown restart`

neu starten.

#### Zu beachten:
Sollten sich die Grafik-Definitionen im neuen Programmpaket geändert haben, ist statt des Update-Aufrufs der Learn-Aufruf wie folgt auszuführen:

### Erneutes Anlernen der Grafik
Sollte jemand die *control.xml* an seine eigenen Wünschen anpassen oder enthält das Update-Paket ein aktualisierte *control.xml*-Datei ist immer ein neuer Lern-Vorgang auszuführen.

Dazu ist folgender Make-Aufruf notwendig:

> `sudo make learn`

Dieser Aufruf bewirkt bei einem installierten Server ein Stoppen des Servers, ein Austausch der geänderten Dateien und anschließend wird der Lernvorgang gestartet Am Ende (bei fehlerfreiem Durchlauf) wird dann der Server wieder als Server gestartet.

### Deinstallation
Das Programmpaket kann mit folgendem Make-Befehl deinstalliert werden:

> `sudo make uninstall`

Dieser Befehl löscht die vom Makefile angelegten Dateien. Auch der Dienst wird abgemeldet.

### Veränderungen am Linux-System durch die Installation und durch das Programm

* Die Datei “73_SolvisClient.pm” wird in den Ordner “/opt/fhem/FHEM” kopiert
* Es wird ein Ordner „/opt/SolvisSmartHomeServer“ angelegt
* In diesen werden die Dateien base.xml,  base.xsd und  SolvisSmartHomeServer.jar kopiert und mit entsprechenden Rechten versehen
* In den Ordner „/etc/systemd/system“ wird die Datei „SolvisSmartHomeServer.service“ sowie  „DebugSolvisSmartHomeServer.service“ kopiert
* Durch den Befehl „systemctl enable SolvisSmartHomeServer“ erstellt das System einen Link zur Datei „/etc/systemd/system/SolvisSmartHomeServer.service“ im Ordner „/etc/systemd/system/multi-user.target.wants“
* Durch den Befehl „systemctl enable DebugSolvisSmartHomeServer“ erstellt das System einen Link zur Datei „/etc/systemd/system/DebugSolvisSmartHomeServer.service“ im Ordner „/etc/systemd/system/multi-user.target.wants“

Das Programm selber legt in das Verzeichnis „<writablePathLinux>/SolvisServerData folgende Dateien an:

    control.xml, control.xsd, graficData.xml, graficData.xsd, log4j2.xml, measurements.xml, measurements.xsd

Sowie die Log-Dateien

    solvis.log, solvis.log.*, solvis-error.log
