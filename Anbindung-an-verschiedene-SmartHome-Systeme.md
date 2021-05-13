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

### Erstellung Der Objektliste und eines Pairing-Skripts für _iobroker_

Der Server kann über eine Command-Line-Option eine zu der aktuellen Anlagenkonfiguration passende Objektliste mit einem Pairing-Skript generieren.

Dazu ist in der _base.xml_ die Iobroker-Sektion entsprechend der aktuellen iobroker-Konfiguration anzupassen. Dabei handelt es sich um folgende Attribute:

Attribut            | Bedeutung
------------------- | ---------
iobrokerName        | Name, unter dem sich der _iobroker_ beim Server identifiziert (default: IoBroker).
mqttInterface       | Name des Mqtt-Interface auf der _iobroker_-Seite. Dieser wird der Prefix des Objektnamens (default: mqtt-client.0).
javascriptInterface | Prefix der generierten Pairing-Objekte (default: javascript.0).

Den Server kann man mit den entsprechenden CLI-Optionen dann entweder unter Linux mittels dem Makefile mit folgendem Befehl generieren

`sudo make iobroker`

oder man nutzt unter Windiows den Startmenüpunkt _SolvisSmarthomeServer\CreateIobroker_.

**Wichtig:**
Vorher muss einmal das Learning fehlerfrei durchgelaufen sein, da ein Teil der Anlagen-Konfiguration während des Learnings ermittelt wird.

Unter dem im _base.xml_ beschreibaren Pfad liegen dann folgende Dateien:

Name                                              | Bedeutung
------------------------------------------------- | ---------
Appendix/mqtt-client.0.SolvisSmartHomeServer.json | Json-Datei mit den Iobroker-Objekten passen zur Anlage
Appendix/solvis_pairing.js                        | Der dazugehörige Pairing-Skript

Die Beschreibung der MQTT-Topics findet sich im Anhang unter der [MQTT-Schnittstelle](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/MQTT-Schnittstelle).
Die Dateien _mqtt.0.SolvisSmartHomeServer.json_ sowie solvis_pairing.js basierwn auf folgenden Werten:

Zu jedem Kanal gibt es folgende Objekte:

Objekt | Bedeutung
------ | ----------
data   | Daten des Kanals vom letzten Auslesen
meta   | Die Beschreibung des Kanals
cmnd   | Objekt über das man beschreibbare Werte ändern kann
update | Objekt, mit dem man einen Update eines nur von dem Gui der SolvisControl lesbaren Kanals anstoßen kann. (Beliebigen Wert in dieses Objekt schreiben).

Das Objekt _cmnd_ existiert nur für beschreibbare Känale, wie Solltemperaturen, Pumpensteuerung etc.
Das Object _update_ existiert nur für Känale, welche nur über das Gui der SolvisControl gelesen werden können.

Der Pairing-Skript dient dazu, die bei den beschreibbaren Kanälen vorhandenen _cmnd_- und _data_-Objekte zu "pairen". Ich habe mich dabei von diesem [ioBroker-Forums-Beitrag](https://forum.iobroker.net/topic/13639/solved-wie-werden-widgets-genutzt-wenn-ein-aktor-getrennte-objekte-f%C3%BCr-status-und-aktion-hat/15) inspirieren lassen. Auch sie kann entsprechend angepasst werden. Der Hintergrund für das Pairing ist der, dass die meisten ioBroker-Elemente wie z.B. Schieberegeler für Objekte gedacht sind, welche sowohl eine Lese- als auch Schreibmöglichkeit besitzen.

Durch den Script _solvis_pairing.js_ werden noch die sowohl les- als auch beschreibbaren _.rw_-Objekte erstellt. Es sind folgende Objekte (im Maximal-"Ausbau"):

Objekt-Name|
-----|
_javascriptInterface_._id_.C01:StartsBrenner.rw|
_javascriptInterface_._id_.C02:LaufzeitBrenner.rw|
_javascriptInterface_._id_.C03:LaufzeitAnforderung2.rw|
_javascriptInterface_._id_.C04:WarmwasserPumpe.rw|
_javascriptInterface_._id_.C05:WassertemperaturSoll.rw|
_javascriptInterface_._id_.C06:Anlagenmodus_HK1.rw|
_javascriptInterface_._id_.C07:Tagestemperatur_HK1.rw|
_javascriptInterface_._id_.C08:Nachttemperatur_HK1.rw|
_javascriptInterface_._id_.C09:TemperaturFeineinstellung_HK1.rw|
_javascriptInterface_._id_.C10:Raumeinfluss_HK1.rw|
_javascriptInterface_._id_.C11:Vorlauf_Soll_HK1.rw|
_javascriptInterface_._id_.C12:Anlagenmodus_HK2.rw|
_javascriptInterface_._id_.C13:Tagestemperatur_HK2.rw|
_javascriptInterface_._id_.C14:Nachttemperatur_HK2.rw|
_javascriptInterface_._id_.C15:TemperaturFeineinstellung_HK2.rw|
_javascriptInterface_._id_.C16:Raumeinfluss_HK2.rw|
_javascriptInterface_._id_.C17:Vorlauf_Soll_HK2.rw|
_javascriptInterface_._id_.C18:Anlagenmodus_HK3.rw|
_javascriptInterface_._id_.C19:Tagestemperatur_HK3.rw|
_javascriptInterface_._id_.C20:Nachttemperatur_HK3.rw|
_javascriptInterface_._id_.C21:TemperaturFeineinstellung_HK3.rw|
_javascriptInterface_._id_.C22:Raumeinfluss_HK3.rw|
_javascriptInterface_._id_.C23:Vorlauf_Soll_HK3.rw|
_javascriptInterface_._id_.C24:LaufzeitSolarpumpe.rw|
_javascriptInterface_._id_.C25:LaufzeitSolarpumpe2.rw|
_javascriptInterface_._id_.C26:Warmwasserzirkulation_Puls.rw|
_javascriptInterface_._id_.C27:Warmwasserzirkulation_Zeit.rw|
_javascriptInterface_._id_.C28:WW_Pumpe_Min_Laufzeit.rw|
_javascriptInterface_._id_.C29:WaermemengeWW.rw|
_javascriptInterface_._id_.C30:WaermemengeSolar.rw|
_javascriptInterface_._id_.C31:BetriebsartVT_HK1.rw|
_javascriptInterface_._id_.C32:Steilheit_HK1.rw|
_javascriptInterface_._id_.C33:Fix_Vorlauf_Tag_HK1.rw|
_javascriptInterface_._id_.C34:Fix_Vorlauf_Absenk_HK1.rw|
_javascriptInterface_._id_.C35:Min_Vorlauf_Temp_HK1.rw|
_javascriptInterface_._id_.C36:BetriebsartVT_HK2.rw|
_javascriptInterface_._id_.C37:Steilheit_HK2.rw|
_javascriptInterface_._id_.C38:Fix_Vorlauf_Tag_HK2.rw|
_javascriptInterface_._id_.C39:Fix_Vorlauf_Absenk_HK2.rw|
_javascriptInterface_._id_.C40:Min_Vorlauf_Temp_HK2.rw|
_javascriptInterface_._id_.C41:BetriebsartVT_HK3.rw|
_javascriptInterface_._id_.C42:Steilheit_HK3.rw|
_javascriptInterface_._id_.C43:Fix_Vorlauf_Tag_HK3.rw|
_javascriptInterface_._id_.C44:Fix_Vorlauf_Absenk_HK3.rw|
_javascriptInterface_._id_.C45:Min_Vorlauf_Temp_HK3.rw|

Hierbei ist _javascriptInterface_ das Attribut _javascriptInterface_ aus der Sektion _Iobroker_ und _id_ das Attribut _id_ der Sektion _Unit_ aus der _base.xml_.
Je nach Konfiguration gibt es nur eine teilmenge der gepairten Objekte.