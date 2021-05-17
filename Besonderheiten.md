## Aktualisierung der über das Gui der SolvisControl gelesene Kanäle

Die Kanäle, welche nur über die SolvisControl mittels OCR gelesen werden können, werden in diesem Kapitel Gui-Kanäle genannt

Da der Aufwand der Aktualisierung dieser Kanäle recht hoch ist (es muss durch verschiedene Menüs der SolvisControl gegangen werden), erfolgen Aktualisierungen nur in folgenden Fällen:

### Bei einem Schreiben eines Gui-Kanals

Wird über das Smarthome-System ein Gui-Kanal modifiziert, werden automatisch auch die Gui-Kanäle aktualisiert, welche im Bildschirm des zu schreibenden Kanals sich mit befinden. Dies erfolgt im Anschluss an den Schreibvorgang. Hat also der Schreibvorgang Einfluss auf einen nur zu lesenden Gui-Kanals (z.B. Raumeinfluss/Sollwert Vorlauftemperatur), so erkennt man gleich dessen Einfluss im aktualisierten Kanal.

### Nach einem Anwenderzugriff auf die SolvisControl

Der Server bzw. das Smarthome-System muss mitbekommen, wenn der Anwender einen Wert direkt über die SolvisControl (oder per SolvisRemote per Browser) modifiziert. Dazu wird ständig der Bildschirm der SolvisControl überwacht, erfolgt dabei einen Änderung, welche nicht vom Server veranlasst wurde, liegt ein Anwender-Zugriff vor.

Erfolgt keine Änderung des Bildschirms mehr, wird davon ausgegangen, dass der Anwender seinen Zugriff beendet hat. Der Server liest dann die Kanäle aus, welche der Anwender verändert haben könnte. Es werden dabei nur ein Teil der Bildschirme angefahren, Bildschirme, welche nur lesbare Kanäle enthalten, werden nicht angefahren und die Daten dieser Kanäle werden nicht aktualisiert.

### Gezielter Update einzelner Gui-Kanäle

