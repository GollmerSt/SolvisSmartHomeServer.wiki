MQTT-Schnittstelle
### Allgemeines
Der SolvisSmartHomeServer unterstützt neben seiner proprietären [Server-Client-Schnittstelle](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/Schnittstelle-Server-%E2%80%93-Client)noch das MQTT-Protokoll. Aktuell jedoch nur die nichtverschlüsselte Version. Sollte bzgl. einer SSL-Verschlüsselung Bedarf bestehen, bitte eine PM an mich: Stefan.Gollmer57@gmail.com

Bei MQTT kennen sich die Clients untereinander nicht. Für den Server (ist ebenfalls ein MQTT-Client, wird aber weiterhin als Server benannt) ist dies jedoch für bestimmte Befehle notwendig. So muss beispielsweise der Server Informationen an den Client liefern können, wenn der Client selber bei Publish einen Befehl fehlerhaft angewendet hat. Daher muss der Client eine im System eindeutige Id besitzen.

Alle Publish-Befehle des Client müssen daher die Id des Clients im Topic besitzen. Der Aufbau der Topics, den die Clients versetzen muss immer folgenden Aufbau besitzen:

> `prefix/client/……`

Hierbei ist prefix in base.xml unter dem Attribut topicPrefix definiert.

_client_ ist die eindeutige ID des Clients im MQTT-Netzwerk.

Topics, welche der Server versendet sind immer im folgenden Format:

> `prefix/……`

Hierbei ist prefix in base.xml unter dem Attribut topicPrefix definiert.

Eine Ausnahme hierzu ist die Rückmeldung des Servers bei einem Fehler auf Grund eines Publish eines Clients. In diesem Fall wird die Fehlermeldung in folgendes Topic geschrieben:

> `prefix/client/error`

### Present Topics

Alle Topics, welche der Server schreibt (publish) sind vom Typ „present“ mit Ausnahme von „prefix/ client /error“.

### Serverspezifische Topics
Folgende rein Server-spezifischen Topics existieren:

Topic                     | Richtung (Server-bezogen) | Bedeutung / Werte
------------------------- | ------------------------- | ---------------------------------
prefix/server/meta        | publish                   | JSON-Meta-Beschreibung der Server-Befehle
prefix/server/online      | publish                   | true/false
prefix/client/server/cmnd | subscribe                 | Befehle: backup, restart
prefix/client /error      | publish                   | Fehlermeldung für den Client client
prefix/client/online      | subscribe                 | Status: true/false (Client online). Der LWT (last will) des Client sollte diesen Wert auf false setzen.

Die JSON-Meta-Beschreibung der Server Befehle sieht folgendermaßen aus:
```JSON
["backup","restart"]
```
### Unit- & Serverspezifische Topics
Folgende Topics sind Anlagen-abhängige den Server-Einstellungen/-Status:

Topic                          | Richtung (Server-bezogen) | Bedeutung / Werte
------------------------------ | ------------------------- | ------------------
prefix/unit/server/meta        | publish                   | JSON-Meta-Beschreibung der Anlage-spezifischen Befehle
prefix/client/unit/server/cmnd | subscribe                 | Befehle:<br/>SCREEN_RESTORE_INHIBIT, SCREEN_RESTORE_ENABLE, COMMAND_OPTIMIZATION_INHIBIT, COMMAND_OPTIMIZATION_ENABLE, GUI_COMMANDS_ENABLE, GUI_COMMANDS_DISABLE, SERVICE_RESET, UPDATE_CHANNELS

Die JSON-Beschreibung der Anlage-spezifischen Befehle sieht folgendermaßen aus:
``` JSON
["SCREEN_RESTORE_INHIBIT","SCREEN_RESTORE_ENABLE","COMMAND_OPTIMIZATION_INHIBIT","COMMAND_OPTIMIZATION_ENABLE","GUI_COMMANDS_ENABLE",
"GUI_COMMANDS_DISABLE","SERVICE_RESET","UPDATE_CHANNELS"]
```
### Unit-spezifische Topics
Folgende Unit-spezifische Topics existieren:

Topic                             | Richtung (Server-bezogen) | Bedeutung / Werte
prefix/unit/status                | publish                   | Status der Unit (POWER_OFF, REMOTE_CONNECTED, SOLVIS_CONNECTED, SOLVIS_DISCONNECTED, ERROR)
prefix/unit/human_access          | publish                   | none, user, service
prefix/unit/channel/meta          | publish                   | JSON-Meta-Beschreibung des Kanals
prefix/unit/channel/data          | publish                   | Aktuelles Datum des Kanals
prefix/client/unit/channel/cmnd   | subscribe                 | Zu setzender Wert des Kanals
prefix/client/unit/channel/update | subscribe                 | Kanal aktualisieren

Die JSON-Meta-Beschreibung eines Kanalnamens besitzt folgenden Aufbau:
```JSON
{
	"Writeable":	boolean,
	"Type":		"type",
	"Unit":		"unit",
	"Accuracy":	float,
	"IsBoolean":	boolean,
	"Upper":	float,
	"Lower":	float,
	"Step":		float,
	"Modes": 	["mode1","mode2", …, "moden"]
}
```

Nähere Beschreibung hierzu [hier](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/Schnittstelle-Server-%E2%80%93-Client#descriptions)
