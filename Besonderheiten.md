# Aktualisierung der über das Gui der SolvisControl gelesenen Kanäle

Die Kanäle, welche nur über die SolvisControl mittels OCR gelesen werden können, werden in diesem Kapitel Gui-Kanäle genannt

Da der Aufwand der Aktualisierung dieser Kanäle recht hoch ist (es muss durch verschiedene Menüs der SolvisControl gegangen werden), erfolgen Aktualisierungen nur in folgenden Fällen:

### Bei einem Schreiben eines Gui-Kanals

Wird über das Smarthome-System ein Gui-Kanal modifiziert, werden automatisch auch die Gui-Kanäle aktualisiert, welche im Bildschirm des zu schreibenden Kanals sich mit befinden. Dies erfolgt im Anschluss an den Schreibvorgang. Hat also der Schreibvorgang Einfluss auf einen nur zu lesenden Gui-Kanals (z.B. Raumeinfluss/Sollwert Vorlauftemperatur), so erkennt man gleich dessen Einfluss im aktualisierten Kanal.

### Nach einem Anwenderzugriff auf die SolvisControl

Der Server bzw. das Smarthome-System muss mitbekommen, wenn der Anwender einen Wert direkt über die SolvisControl (oder per SolvisRemote per Browser) modifiziert. Dazu wird ständig der Bildschirm der SolvisControl überwacht, erfolgt dabei einen Änderung, welche nicht vom Server veranlasst wurde, liegt ein Anwender-Zugriff vor.

Erfolgt keine Änderung des Bildschirms mehr, wird davon ausgegangen, dass der Anwender seinen Zugriff beendet hat. Der Server liest dann die Kanäle aus, welche der Anwender verändert haben könnte. Es werden dabei nur ein Teil der Bildschirme angefahren, Bildschirme, welche nur lesbare Kanäle enthalten, werden nicht angefahren und die Daten dieser Kanäle werden nicht aktualisiert.

### Update bestimmter Kanäle bei dem Feature _EquipmentTimeSynchronisation_

Ist das Feature _EquipmentTimeSynchronisation_ in der _base.xml_ aktiviert, so werden die Gui-Kanäle mit den Laufzeiten der Zeitfunktion immer aktuell gehalten. Das sind die Kanäle  C02.LaufzeitBrenner, C03.LaufzeitAnforderung2, C24.LaufzeitSolarpumpe und C25.LaufzeitSolarpumpe2.

### Gezielter Update aller nur lesbaren Gui-Kanäle 

Neben den obigen Automatismen kann der Anwender vom Smarthome-System auch gezielt alle nur lesbaren Kanäle aktualisieren lassen.

Dies erfolgt über die Server-Client-Schnittstelle mittels des Server-Commands _UPDATE_CHANNELS_, wie [hier](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/Schnittstelle-Server-%E2%80%93-Client#server_command) beschrieben.

Unter FHEM verwendet man dazu den Befehl `SET deviceName ServerCommand UPDATE_CHANNELS`

Das gleiche erreicht man über die MQTT-Schnittstelle, indem man den Wert "UPDATE_CHANNELS" an den Topic "_prefix_/_client_/_unit_/server/cmnd" sendet (publish). Das wird bei der Beschreibung der MQTT-Schnittstelle genauer beschrieben. Sie ist [hier](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/MQTT-Schnittstelle) zu finden.


### Gezielter Update einzelner Gui-Kanäle

Sind nur wenige Gui-Kanäle von Interesse, können einzelne Kanäle gezielt ausgelesen werden. Dabei werden auch die Kanäle aktualisiert, die sich auf der anzufahrenden Seite befinden.

Dies erfolgt über die Server-Client-Schnittstelle mittels des GET-Commands, wie [hier](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/Schnittstelle-Server-%E2%80%93-Client#get) beschrieben.

Unter FHEM verwendet man dazu den Befehl `GET deviceName Kanalname`

Das gleiche erreicht man über die MQTT-Schnittstelle, indem man einen beliebigen Wert (auch null) an den Topic "_prefix_/_client_/_unit_/_channel_/update" sendet (publish). Das wird bei der Beschreibung der MQTT-Schnittstelle etwas genauer beschrieben. Sie ist [hier](https://github.com/GollmerSt/SolvisSmartHomeServer/wiki/MQTT-Schnittstelle#unit-spezifische-topics]) zu finden.

