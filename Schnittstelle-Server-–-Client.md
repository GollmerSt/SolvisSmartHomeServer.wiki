Die Kommunikation zwischen Server und Client basiert auf JSON.

## Die Schnittstelle basiert aktuell auf folgende Strukturen, welche im JSON-Format übertragen werden:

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

## Ablauf Verbindungsaufbau

1. Client -> Server: CONNECT mit Namen der Solvis-Anlage
1. Server -> Client: CONNECTED mit Client-ID
1. Server -> Client: CHANNEL_DESCRIPTIONS
1. Server -> Client: MEASUREMENTS
1. Server -> Client: SOLVIS_STATE

Anschließend treffen beim Client dann neue Datenpakete ein, wenn sich die entsprechenden Messwerte geändert haben (MEASUREMENTS ) oder der Status der Solvis-Anlage geändert hat (SOLVIS_STATE).

Der Client kann SET- und GET-Befehle senden.
Ist der Name der Solvis-Anlage unbekannt, liefert der Server ein CONNECTION_STATE-Paket  mit dem ConnectionStatus „CONNECTION_NOT_POSSIBLE“.

Nach einer Unterbrechung der Verbindung kann der Client die Verbindung wiederaufbauen oder einen  ganz neue Verbindung initiieren. Letzteres entspricht dem obigen Ablauf, bei dem Client-spezifische Server-Einstellungen verloren gehen. Es empfiehlt sich daher die Verbindung wie folgt wieder herzustellen:

## Ablauf des Wiederaufbaus einer unterbrochenen Verbindung

1. Client -> Server: RECONNECT mit Client-ID
1. Server -> Client: MEASUREMENTS
1. Server -> Client: SOLVIS_STATE
