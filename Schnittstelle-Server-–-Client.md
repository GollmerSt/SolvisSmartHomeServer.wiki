Die Kommunikation zwischen Server und Client basiert auf JSON.

## Strukturen und Abläufe der Server-Client-Schnittstelle

### Die Schnittstelle basiert aktuell auf folgende Strukturen, welche im JSON-Format übertragen werden:

Strukturname         | Bedeutung                                         | Richtung
-------------------- | ------------------------------------------------- | --------
CONNECT              | Verbindungsaufbau                                 | Client -> Server
RECONNECT            | Wiederaufbau der Verbindung                       | Client -> Server
CONNECTED            | Quittierung des Wiederaufbaus der Verbindung      | Server -> Client
DISCONNECT           | Verbindungsabbau (aktuell nicht verwendet)        | Client -> Server
CONNECTION_STATE     | Status der Verbindung (ALIVE etc.)                | Server -> Client
SOLVIS_STATE         | Status der Solvis-Anlage (PowerOff etc.           | Server -> Client
CHANNEL_DESCRIPTIONS | Meta-Daten der Kanäle/Server Commands             | Server -> Client
MEASUREMENTS         | Paket mit den Messwerten                          | Server -> Client
SET                  | Ändert einen Anlagenparameter                     | Client -> Server
GET                  | Stößt das Auslesen eines Anlagenparameters an     | Client -> Server
SERVER_COMMAND       | Befehl für den Server (z.B. Backup der Messdaten) | Client -> Server

### Ablauf Verbindungsaufbau

1. Client -> Server: CONNECT mit Namen der Solvis-Anlage
1. Server -> Client: CONNECTED mit Client-ID
1. Server -> Client: CHANNEL_DESCRIPTIONS
1. Server -> Client: MEASUREMENTS
1. Server -> Client: SOLVIS_STATE

Anschließend treffen beim Client dann neue Datenpakete ein, wenn sich die entsprechenden Messwerte geändert haben (MEASUREMENTS ) oder der Status der Solvis-Anlage geändert hat (SOLVIS_STATE).

Der Client kann SET- und GET-Befehle senden.
Ist der Name der Solvis-Anlage unbekannt, liefert der Server ein CONNECTION_STATE-Paket  mit dem ConnectionStatus „CONNECTION_NOT_POSSIBLE“.

Nach einer Unterbrechung der Verbindung kann der Client die Verbindung wiederaufbauen oder einen  ganz neue Verbindung initiieren. Letzteres entspricht dem obigen Ablauf, bei dem Client-spezifische Server-Einstellungen verloren gehen. Es empfiehlt sich daher die Verbindung wie folgt wieder herzustellen:

### Ablauf des Wiederaufbaus einer unterbrochenen Verbindung

1. Client -> Server: RECONNECT mit Client-ID
1. Server -> Client: MEASUREMENTS
1. Server -> Client: SOLVIS_STATE

Ist der Wiederaufbau nicht erfolgreich (z.B. Client-ID unbekannt), wird ein CONNECTION_STATE-Paket vom Server zum Client gesendet mit den ConnectionStatus „CLIENT_UNKNOWN“.

War der Wieraufbau der Verbindung erfolgreich, werden wieder GET/SET/MEASUREMENTS/SOLVIS_STATE-Pakete ausgetauscht.

## JSON-Elemente

Die Schnittstelle zwischen Server und Client basiert auf JSON.

### Frame
Da das JSON-Format hierarchisch aufgebaut ist und nicht jedes SmartHome-System den JSON-Parser mittels eines Streams versorgen kann, so dass der Parser selber das Ende der JSON-Daten erkennt, werden die JSON-Daten in einem Frame versendet.

Dieser Frame sie wie folgt aus:

* 3 Byte mit der Länge des JSON-Files liegt wie in Netzwerken üblich im Big-Endian-Reihenfolge vor (MSB zuerst, LSB zuletzt).
* JSON-Datensatz UTF-8 kodiert.

Folgende JSON-Datensätze sind definiert: 

### CONNECT
Der Connect-Datensatz wird vom Client versendet und  initiiert den Verbindungsaufbau. Er ist wie folgt aufgebaut:
```JSON
{"CONNECT":
     {"Id":"Name der Anlage"}
}
```
Id ist die Id der Unit, welche im base.xml-File definiert ist.

### CONNECTED
Mit dem CONNECTED-Datensatz teilt der Server dem Client den Erfolg der Verbindung mit (Server existiert und Unit-Id ist im base.xml eingetragen). Er ist wie folgt aufgebaut:
```JSON
{"CONNECTED":{"ClientId":427735588,"ServerVersion":"00.01.00","FormatVersion":"01.02" }}
```
Die _Client-Id_ dient der künftigen Identifikation des Clients, falls die Übertragung zwischen Server und Client unterbrochen und wieder neu aufgebaut wird. Neben der Client-Id werden die aktuelle _ServerVersion_ sowie die _FormatVersion_ der JSON-Übertragung mitgeliefert. Wenn das JSON-Übertragungsformat in künftigen Versionen nicht mehr kompatibel ist, wird diese angepasst. Damit kann erkannt werden, dass der Client veraltet ist.

Nach dem der Client CONNECTED empfangen hat, ist der Server für Befehle (GET, SET, SERVER-Commands) des Clients empfangsbereit.
Im Falle einer Verbindungs-Unterbrechung versucht der Client mittels RECONNECT diese wieder aufzubauen:

### RECONNECT
Ist die Verbindung unterbrochen worden, kann der Client die Verbindung zum Server durch senden  des RECONNECT-Datensatzes wieder aufbauen. Er ist wie folgt aufgebaut:
```JSON
{"RECONNECT":{"Id":Client-Id}}
```
Die _Client-Id_ ist eine 32-Bit-Integer-Zahl (vorzeichenbehaftet), welche der Server im Datenpaket „CONNECTED“ geliefert hatte. Eine Unterscheidung zwischen CONNECT und RECONNECT ist notwendig, da der Client bestimmte Einstellungen im Server durchführen kann (z.B. SCREEN_RESTORE_INHIBIT). Diese Einstellungen sind Client-bezogen, bei einem CONNECT würden diese verloren gehen. Ist die Verbindung zu lange unterbrochen,  werden diese Client-abhängige Einstellungen zurück gesetzt und der Client erhält bei einem Verbindungsversuch über RECONNECT eine Abweisung. Er muss sich dann mittels CONNECT erneut verbinden, die vorherigen Einstellungen sind dann zurück gesetzt. Der Timeout ist im control.xml-File definiert und ist aktuell auf 5 Minuten gesetzt (connectionHoldTime_ms).

### DISCONNECT
Der Client kann die Verbindung durch senden des DISCONNECT-Pakets abbrechen. Es ist wie folgt aufgebaut:
```JSON
{"DISCONNECT": null }
```
Mit dieser Anweisung wird die Verbindung zwischen Server und Client endgültig getrennt. Die Client-spezifischen Einstellungen sowie die Client-Id auf der Server-Seite werden gelöscht.

### CONNECTION_STATE
Dieses Paket sendet der Server an den Client. Es ist wie folgt aufgebaut:
```JSON
{"CONNECTION_STATE": {"State": "state"}, {"Message": "message" }
```
_state_ kann folgende Werte annehmen:

Wert                    | Bedeutung
----------------------- | -----------
CLIENT_UNKNOW           | Reconnect mit unbekannterClient-Id wurde versucht.
CONNECTION_NOT_POSSIBLE | Verbindung zur Solvis-Anlage nicht möglich.
COMMAND_ERROR           | Vom Client wurde ein unbekannter Befehl gesendet.
ALIVE                   | Zur Alive-Überwachung, sendet der Server, wenn er 2 min lang keine Daten gesendet hat. 
USER_ACCESS_DETECTED    | Eine Anwender-Bedienung der Solvis-Anlage erkannt
SERVICE_ACCESS_DETECTED | Eine Wartungs-Bedienung der Solvis-Anlage erkannt
HUMAN_ACCESS_FINISHED   | Manuelle Bedienung der Solvis-Anlage beendet

_message_ ist optional und liefert zusätzliche Information für den Log.

### DESCRIPTIONS

Nach dem Aufbau der Verbindung über CONNECT liefert der Server das Descriptions-Paket. Es enthält die Meta-Daten der Kanäle und der möglichen Server-Commands. Dieses Paket besitzt folgenden Aufbau:

```JSON
{"DESCRIPTIONS": {
	"Name 1": {
		"Writeable":	boolean,
		"Type":		"type",
		"Unit":		"unit",
		"Accuracy":	float,
		"IsBoolean":	boolean,
		"Upper":	float,
		"Lower":	float,
		"Step":		float,
		"Modes": 	["mode1","mode2", …, "moden"]
		},
	"Name 2":…………………………
	}
}
```
DESCRIPTIONS enthält für jeden Kanal/Server-Command eine Eigenschaft, wobei der Schlüssel der _Name_ des Kanals bzw. der Server-Befehl ist. Der Wert ist dann ein weiteres JSON-Objekt in dem die Eigenschaften des Kanals bzw. Server-Befehls beschrieben sind.

Es existieren folgende Schlüssel:

Schlüssel | Bedeutung
--------- | -----------
Writeable | true/false, gibt an, ob der Kanal beschreibbar ist
Type      | Typ
Unit      | Einheit des Messwertes
Accuracy  | Genauigkeit des Messwertes, als float
IsBoolean | Wenn Kanal einen boolscher Wert darstellt

Zur Beschreibung einer Wertemenge von Zahlen dienen folgende Schlüssel:

Schlüssel | Bedeutung
--------- | -----------
Upper	  | Höchster Wert
Lower     | Niedrigster Wert
Step      | Differenz zwischen den Einzelwerten

Bei einer Beschreibung eines Modes (z.B. WW-Pumpe, Anlagenmodus) gibt es dann noch folgenden Schlüssel:

Schlüssel | Bedeutung
--------- | -----------
Modes     | Array mit den verschieden Mode-Werten

Die meisten Schlüssel sind optional, nur die Schlüssel „Writeable“ und „Type“ müssen immer vorhanden sein. Nur wenn der Wert beschreibbar ist, existiert die Beschreibung der Wertemenge.

Folgende Typen sind aktuell definiert:

Typ           | Bedeutung
------------- | ------------
MEASUREMENT   | Messwerte werden über die XML-Schnittstelle ausgelesen
CALCULATION   | Werte sind berechnet (z.B. Brennerlaufzeit)
CONTROL       | Werte werden über das GUI bestimmt, meist veränderbar
ServerCommand | Name ist ein Server-Befehl

### SOLVIS_STATE
Dieses Paket sendet der Server an den Client und wird bei jeder Status-Änderung der Anlage versendet. Das Paket hat folgenden Aufbau:
```JSON
{"SOLVIS_STATE": {"SolvisState": "state"}, {"Message": "message" }
```
state kann folgende Werte annehmen:

Wert                | Bedeutung
------------------- | ----------
POWER_OFF           | Die Anlage ist ausgeschaltet (länger als 2 Minuten keine Verbindung möglich)
REMOTE_CONNECTED    | Nur Verbindung zur Solvis-Remote aufgebaut
SOLVIS_CONNECTED    | Verbindung zur Anlage über die Solvis-Remote aufgebaut
SOLVIS_DISCONNECTED | Keine Verbindung zur Solvis-Remote und Anlage
ERROR               | Anlage befindet sich im Fehlerzustand (Fehlermeldung auf dem Bildschirm oder „A14.Entstoerung“ true)

### MEASUREMENTS
Die gemessenen Werte sendet der Server bei Veränderungen an den Client in Form des MEASUREMENTS-Pakets. Es besitzt folgenden Aufbau:
```JSON
{"MEASUREMENTS": { 
	"Kanalname 1“: boolean/float/“String“,
	"Kanalname 2“: boolean/float/“String“,
	……………
	"Kanalname n“: boolean/float/“String“,
	}
}
```
### SET
Zum Verändern der Anlagenwerte (Type CONTROL) sendet der Client an den Server das SET-Package. Es hat folgenden Aufbau:
```JSON
{"SET":{"Kanalname": boolean/float/“String“}}
```
### GET
CONTROL-Werte werden nicht periodisch abgefragt, da immer ein Eingriff auf das GUI der Solvis-Anlage notwendig ist. Um die neuen Werte ermitteln zu können, kann der GUI-Auslesevorgang mit dem GET-Paket veranlasst werden. Dazu sendet der Client an den Server dieses Paket. Es hat folgenden Aufbau:
```JSON
{"GET":{"Kanalname":null}} 
```
