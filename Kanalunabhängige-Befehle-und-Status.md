Neben der Kanäle, welche die Anlageparameter und Aktor-/Sensor-Werte wiederspiegeln gibt es noch einen Reihe weiterer Status/Commands.

## Anlagenunabhängige Status

### Server-Online-Status (nur MQTT)

Das Topic _topicPrefix_/server/online liefert den Online-Zustand des Servers. Ist er _true_, ist der Server online.

### Smarthome-System-Online-Status (nur MQTT)

Über das Topic _topicPrefix_/_smartHomeId_/online muss das Smarthome-System dem Server mitteilen, ob es Online (true) ist.

### Server-Error (nur MQTT)

Über das Topic _topicPrefix_/_smartHomeId_/error liefert der Server an das SmartHomeSystem eine Fehlermeldung, wenn ein vom Smarthome-System angestoßender Befehl vom Server nicht ausgeführt werden konnte. Das Topic liefert in diesem Fall einen fehlerbeschreibung.

## Anlagenunabhängige Befehle

Über das Topic _topicPrefix_/_smartHomeId_/server/cmnd kan ein Server-Befehl angestoßen werden. Das Server-Client-Interface stellt diese Funktionalität über den _SET/ServerCommand_ zur Verfügung. Folgende Befehle sind aktuell möglich (Stand 15.06.2021):

Befehl       | Beschreibung
------------ | -------------
BACKUP       | Die berechneten Werte und die Gui-Werte werden gesichert.
RESTART      | Der SolvisSmartHomeServer wird neu gestartet
TERMINATE    | Der SolvisSmartHomeServer wird beendet (kein Restart!).
LOG_STANDARD | Der Log des Servers erfolgt ungepuffert in einen Datei
LOG_BUFFERED | Der Log des Servers wird ins RAM geschrieben. Erst nach dem Befehl LOG_STANDARD werden die gepufferten Log-Daten in die Log-datei geschrieben.

## Anlagenabhängige Status

Auf der Server-Client-Schnittstelle sind die anlagenabhängigen Status als Events realisiert . Eine Beschreibung findet man [hier](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/Schnittstelle-Server-%E2%80%93-Client#connection_state) und [hier](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/Schnittstelle-Server-%E2%80%93-Client#solvis_state). Sowohl auf der MQTT-Schnittstelle als auch im FHEM-Modul sind die etwas differenzierter zusammengefasst:

### Solvis-Status

Hier wird der Zustand der Verbindung zur Solvis-Anlage übermittelt. Den Zusatnd sendet der Ser4ver unter dem Topic _topicPrefix_/_unitId_/status. Das FHEM-Miodul nutzt dazu das Reading _state_. Der Status kann fdie folgenden werte annehmen:

Status           | Bedeutung
---------------- | ---------
POWER_OFF        | Fehlt die verbindung zur Solvis-Anlage länger als 3 Minuten, geht der Server von einer abgeschalteten Anlage aus. Der Status wechselt dann zu _POWER_OFF_
REMOTE_CONNECTED |  