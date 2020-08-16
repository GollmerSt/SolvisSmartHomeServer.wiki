## FHEM-Anbindung
Für das Smarthome-System FHEM existiert ein spezielles Modul, das die Client-Server-Schnittstelle nutzt. Es ist im Programmpaket enthalten und sollte in das FHEM-Verzeichnis kopiert werden.

Wenn das FHEM auf einem Linux-Rechner installiert ist, kann es mittels Make - wie [hier](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/Installation#installation-des-servers-mittels-make) beschrieben – in das System eingebunden werden. Dabei werden auch die Rechte entsprechend gesetzt.

## iOBroker-Anbindung
Für ioBroker existiert (bisher) kein spezieller Adapter. Zu Anbindung kann der Adapter _MQTT Broker/Client_ oder _MQTT-Client_ verwendet werden.

### Verwendung vom MQTT Broker/Client
Leider habe ich mit der aktuellen Version 2.1.2 des MQTT Broker/Clients keinen stabilen Betrieb. Dieses Problem scheinen auch andere zu besitzen:

[https://forum.iobroker.net/topic/32143/mqtt-problem](https://forum.iobroker.net/topic/32143/mqtt-problem)

Wenn die stable-Version des MQTT Broker wieder aktualisiert ist, werde ich mich damit beschäftigen. Es kann natürlich daher kommen, weil ich ioBroker auf einer virtuellen Maschine laufen lasse und der Server auf dem Entwicklungs-PC läuft. Da ich selber als MQTT Broker den Mosqitto schon jahrelang verwende, hat das aktuell eine niedrige Priorität.

### Verwendung vom MQTT Client
Dazu muss ein MQTT Broker im System existieren. Ich empfehle den Mosquitto. Mit diesem läuft mein SmartHome-System schon seit Jahren problemlos. Den MQTT-Test des SolvisSmartHomeServers erfolgte ebenfalls mit diesem Broker.

Der MQTT-Client ist wie folgt einzurichten:

Einstellung               | Wert                            | Bedeutung
------------------------- | ------------------------------- | ---------
MQTT Broker IP            | 192.168.0.71 (Beispiel)         | IP-Adresse des MQTT Brokers, z.B. Mosquitto (Server)
Client ID                 | ioBrokerSolvisClient (Beispiel) | Im MQTT-System eindeutige ClientId
Topic bei Verbindung      | Topic/Client/online             | Topic, der bei Verbindung gesendet wird
Meldung bei Verbindung    | true                            | Meldung, welche bei Verbindung gesendet wird
last will topic           | Topic/Client/online             | Topic, der bei Verbindungsverlust gelten soll
last will message         | false                           | Meldung, welche bei Verbindungsverlust gilt
Zusätzliche subscriptions | Topic/#                         | Subscription, welche automatisch geholt werden, nur erforderlich, wenn man die Objektliste selber erstellen will.

Hierbei ist

<table>
  <tr><td>Topic</td><td>Der Wert von <i>topicPrefix</i> der in die <i>base.xml</i> einzutragen ist.</td></tr>
  <tr><td>Client </td><td>Ein vom User festzulegender Name, über den der ioBroker MQTT Client beim SolvisSmartHomeServer identifiziert wird (z.B. ioBroker).</td></tr></table>

Im Installationspaket befindet sich die Datei _mqtt.0.SolvisSmartHomeServer.json_ mit der Objektliste für die Heizungsanlage.

Neben der Obkjektliste befindet sich noch die JavaScript-Datei _solvis_pairing.js_. Diese dient dazu, die bei den beschreibbaren Objekten die _cmnd_- und _data_-Objekte zu "pairen". Ich habe mich dabei von diesem [ioBroker-Forums-Beitrag](https://forum.iobroker.net/topic/13639/solved-wie-werden-widgets-genutzt-wenn-ein-aktor-getrennte-objekte-f%C3%BCr-status-und-aktion-hat/15) inspirieren lassen. Auch sie kann entsprechend angepasst werden. Der Hintergrund für das Pairing ist der, dass die meisten ioBroker-Elemente wie z.B. Schieberegeler für Objekte gedacht sind, welche sowohl eine Lese- als auch Schreibmöglichkeit besitzen.

Sowohl die Objektliste als auch das Skript sind für die Maximalkonfiguration gedacht (3 Heizkreise, Solar, 2 Solarpumpen). Entsprechend der Anlage kann man die Objekte reduzieren. Auch kann man die Namen der Objekte noch den eigenen Wünschen/Umgebung anpassen.

Die Beschreibung der MQTT-Topics findet sich im Anhang unter der [MQTT-Schnittstelle](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/MQTT-Schnittstelle).
Die Dateien _mqtt.0.SolvisSmartHomeServer.json_ sowie solvis_pairing.js basierwn auf folgenden Werten:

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

Durch den Script _solvis_pairing.js_ werden noch die sowohl les- als auch beschreibbaren Objekte erstellt. Es sind folgende Objekte:

    javascript.0.mySolvis.C04:WarmwasserPumpe.rw  
    javascript.0.mySolvis.C05:WassertemperaturSoll.rw  
    javascript.0.mySolvis.C06:Anlagenmodus_HK1.rw  
    javascript.0.mySolvis.C07:Tagestemperatur_HK1.rw  
    javascript.0.mySolvis.C08:Nachttemperatur_HK1.rw  
    javascript.0.mySolvis.C09:TemperaturFeineinstellung_HK1.rw  
    javascript.0.mySolvis.C10:Raumeinfluss_HK1.rw  
    javascript.0.mySolvis.C12:Anlagenmodus_HK2.rw  
    javascript.0.mySolvis.C13:Tagestemperatur_HK2.rw  
    javascript.0.mySolvis.C14:Nachttemperatur_HK2.rw  
    javascript.0.mySolvis.C15:TemperaturFeineinstellung_HK2.rw  
    javascript.0.mySolvis.C16:Raumeinfluss_HK2.rw  
    javascript.0.mySolvis.C18:Anlagenmodus_HK3.rw  
    javascript.0.mySolvis.C19:Tagestemperatur_HK3.rw  
    javascript.0.mySolvis.C20:Nachttemperatur_HK3.rw  
    javascript.0.mySolvis.C21:TemperaturFeineinstellung_HK3.rw  
    javascript.0.mySolvis.C22:Raumeinfluss_HK3.rw  
    javascript.0.mySolvis.C26:Warmwasserzirkulation_Puls.rw  
    javascript.0.mySolvis.C27:Warmwasserzirkulation_Zeit.rw  

