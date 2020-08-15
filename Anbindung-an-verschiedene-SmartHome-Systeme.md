## FHEM-Anbindung
Für das Smarthome-System FHEM existiert ein spezielles Modul, das die Client-Server-Schnittstelle nutzt. Es ist im Programmpaket enthalten und sollte in das FHEM-Verzeichnis kopiert werden.

Wenn das FHEM auf einem Linux-Rechner installiert ist, kann es mittels Make - wie [hier](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/Installation#installation-des-servers-mittels-make) beschrieben – in das System eingebunden werden. Dabei werden auch die Rechte entsprechend gesetzt.

## IOBroker-Anbindung
Für IOBroker existiert (bisher) kein spezieller Adapter. Zu Anbindung kann der Adapter _MQTT Broker/Client_ oder _MQTT-Client_ verwendet werden.

### Verwendung vom MQTT Broker/Client
Leider habe ich mit der aktuellen Version 2.1.2 des MQTT Broker/Clients keinen stabilen Betrieb. Dieses Problem scheinen auch andere zu besitzen:

[https://forum.iobroker.net/topic/32143/mqtt-problem](https://forum.iobroker.net/topic/32143/mqtt-problem)

Wenn die stable-Version des MQTT Broker wieder aktualisiert ist, werde ich mich damit beschäftigen. Es kann natürlich daher kommen, weil ich IoBroker auf einer virtuellen Maschine laufen lasse und der Server auf dem Entwicklungs-PC läuft. Da ich selber als MQTT Broker den Mosqitto schon jahrelang verwende, hat das aktuell eine niedrige Priorität.

### Verwendung vom MQTT Client
Dazu muss ein MQTT Broker im System existieren. Ich empfehle den Mosquitto. Mit diesem läuft mein SmartHome-System schon seit Jahren problemlos. Den MQTT-Test des SolvisSmartHomeServers erfolgte ebenfalls mit diesem Broker.

Der MQTT-Client ist wie folgt einzurichten:

Einstellung               | Wert                            | Bedeutung
------------------------- | ------------------------------- | ---------
MQTT Broker IP            | 192.168.0.71 (Beispiel)         | IP-Adresse des MQTT Brokers, z.B. Mosquitto (Server)
Client ID                 | IoBrokerSolvisClient (Beispiel) | Im MQTT-System eindeutige ClientId
Topic bei Verbindung      | Topic/Client/online             | Topic, der bei Verbindung gesendet wird
Meldung bei Verbindung    | true                            | Meldung, welche bei Verbindung gesendet wird
last will topic           | Topic/Client/online             | Topic, der bei Verbindungsverlust gelten soll
last will message         | false                           | Meldung, welche bei Verbindungsverlust gilt
Zusätzliche subscriptions | Topic/#                         | Subscription, welche automatisch geholt werden, nur erforderlich, wenn man die Objektliste selber erstellen will.

Hierbei ist

<table>
  <tr><td>Topic</td><td>Der Wert von <i>topicPrefix</i> der in die <i>base.xml</i> einzutragen ist.</td></tr>
  <tr><td>Client </td><td>Ein vom User festzulegender Name, über den der IoBroker MQTT Client beim SolvisSmartHomeServer identifiziert wird (z.B. IoBroker).</td></tr></table>

Im Installationspaket befindet sich die Datei _mqtt.0.SolvisSmartHomeServer.json_. Diese Datei kann man den eigenen Wünschen anpassen und anschließend in die Objekt-Liste des IoBrokers importieren.

Die Beschreibung der MQTT-Topics findet sich im Anhang unter der [MQTT-Schnittstelle](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/MQTT-Schnittstelle).
Die Objekt-Datei _mqtt.0.SolvisSmartHomeServer.json_ basiert auf folgenden Werten:

Name   | Wert
------ | ----
prefix | SolvisSmartHomeServer
client | IoBroker
unit   | mySolvis


Zu jedem Kanal gibt es folgende Objekte:

Objekt | Bedeutung
------ | ----------
data   | Daten des Kanals vom letzten Auslesen
meta   | Die Beschreibung des Kanals
cmnd   | Objekt über das man beschreibbare Werte ändern kann

Das Objekt _cmnd_ existiert nur für beschreibbare Känale, wie Solltemperaturen, Pumpensteuerung etc.
