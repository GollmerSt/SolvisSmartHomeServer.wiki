Mit Version 1.03.00 sind die Kanalbelgungen teilweise konfigurationsabhängig. Dies wurde erforderlich, da die Anlagen SolvisMax6 und SolvisMax7 stärker unterscheiden und bestimmte Auswertungen so bei der SolvisMax 7 fehlerhaft erfolgten.

Aus diesem Grund wird die Kanalbelegung auch nicht mehr in der Wiki aktualisiert, die der Wiki gilt nur bis zur Version 1.02.xx.

## Erstellung einer Dokumentation

Vor der Erstellung der Dokumentation muss der Server den Learning-Vorgang vollständig abgeschlossen haben, da einige Konfiguartionen aus dem GUI der SolvisControl 2 direkt ermittelt werden.

### unter Linux

Die Dokumentation der Kanalbelegung erfolgt unter Linux mittels des Makefiles. Folgender Befehl ist einzugeben:

> `sudo make channelDocumentation`

Dabei wird die Dokumentation im CSV-Format auf StdOut geschrieben. Will man sie in eine Datei schreiben, muss die Ausgabe umgeleitet werden. Z.B. mittels folgender Befehlzzeile:

> `sudo make channelDocumentation > SolvisChannels.csv`

### unter Windows

Die Dokumentation der Kanalbelegung erfolgt unter Windows über den Startmenüpunkt _CreateCsv_. Die Datei _SolvisChannels.csv_ liegt anschließend im Userverzeichnis (C:\Users\\_UserName_).

## Bedeutung der Spalten der CSV-Dokumentation:

Für jeden Kanal wird in die CSV-Datei eine Zeile mit folgenden Spalten geschrieben:

Spaltenname       | Bedeutung
----------------- | --------------------------
id                | Interne Id des Kanals, z.B. A02, S01 ...
Name              | Name des Kanals (auf SmartHome-Seite), z.B. A02.Pumpe_Warmwasser
Unit              | Einheit des Messwertes, z.B. °C
Write             | "true", wen der Kanal auch beschreibbar ist (z.B. bei C05.WassertemperaturSoll)
MQTT suffix       | Suffix des MQTT-Topics des Kanals. Es habndelt es sich dabei um den Topic für das Lesen. Handelt es sich um einen beschreibbaren Kanal, muss für das Schreiben _data_ durch _cmnd_ erstet werden.
Channel type      | Es gibt 3 unterschiedliche Kanaltype, _Measurement_ wird aus dem XML-String regelmäßig gelesen, _Control_ erfordert einen Zugriff auf das Gui der SolvisControl und _Calculation_ sind berechnete Werte, welche teilweise auch mit den _Control_-Werten synchronisiert werden (z.B. Brenner-Laufzeit).
Buffered          | Bei _false_ werden Werteänderungen des Kanals direkt zum SmartHome-System gesendet, andernfalls gebündelt in einem bestimmten Raster (dur _bufferedInterval_ms_ im _base.xml_ vorgegeben).
Glitch inhibit    | Da berechnete Werte von mehreen Messwerten abhängig sind und eine ungünstige zeitliche Abfrage zu fehlerhafte Events führen können, ist hier eine Zeit definiert, für die das Signal stabil sein muss, ehe ein Event ausgelöst wird.
Divisor           | Die Solvis-Anlage liefert Messergebnisse in Form eines Integer-Wertes. Abhängig des Kanals muss dieser Wert durch den Divisor dividiert werden.
Average           | _true_ es wird ein Mittelwert über die Messwerte gebildet, wobei größere Messwertsprünge höher gewichtet werden. Die Zahl der Werte, über die der Mittelwert gebildet wird, wird durch das Attribut _defaultAverageCount_ in der _base.xml_ bestimmt.
Delay after on    | _true_: nach dem Einschalten der Anlage werden Messwerte des Messsensor erst verzögert erfasst. Dies erfolgt, da bestimmte Sensoren nach dem Einschalten eine größere Zeit benötigen, ehe sie stabile Werte liefern (z.B. Raumthermostat).
Fast              | Bei bestimmten Kanälen ist eine höhere Abtastrate sinnvoll. Bei diesen ist _fast_ auf _true_. Die Abtastrate wird durch as _base.xml_-Attribut _measurementsIntervalFast_s_ bestimmt.
Strategy          | Die verwendetete Startegy zum Auslesen/Beschreiben des Kanals. Sie weiter unten
Optional          | Im Gui der Solvis-Control fehlen - je nach Konfiguration - bestimmte Einträge/Bedienungsmöglichkeiten. Für diese Kanäle ist Optional auf dem Wert _true_.
Increment         | Dieser Wert definiert die Schrittweite in dem Gui der SolvisControl im Schreibfall für den Kanal.
Least             | Dieser Wert definiert den Minimalwert in dem Gui der SolvisControl im Schreibfall für den Kanal.
Most              | Dieser Wert definiert den Maximalwert in dem Gui der SolvisControl im Schreibfall für den Kanal.
Increment change  | Bei bestimmten Kanälen ändert sich die Schrittweite im Gui der SolvisControl von einem bestimmten Wert an. _Increment change_ gibt in diesen Fällen den Wert vor, an dem die Schrittweite gewechselt wird.
Changed increment | Schrittweite oberhalb des durch _Increment change_ vorgegeben Wertes im Gui der SolvisControl.
Modes             | Mögliche Modes des Kanals, jeweils getrennt durch \|.
Alias             | Werte für Berechnungen müssen - je nach Konfiguartion - von unterschiedlichen Kanälen geelsen werden. Die Zuordnung erfolgt dabei über einen Alias-namen.

### Spalte _Strategy_

Die Spalte Startegy gibt an, welche programminterne Strategy zur Auswerung und Beschreiben des Kanals notwendig ist. Folgende Startegien sind aktuell definiert:

Strategie      | Bedeutung
-------------- | -------------------------
Date           | Interpretiert bestimmte Hex-Zeichen im XML-String der Anlage als Datum
Unsigned       | Interpretiert bestimmte Hex-Zeichen im XML-String der Anlage als vorzeichenlosen Wert
Signed         | Interpretiert bestimmte Hex-Zeichen im XML-String der Anlage als vorzeichenbehafteten Wert
Boolean        | Interpretiert bestimmte Hex-Zeichen im XML-String der Anlage als Boolean
               |
RunTime        | Bestimmt die Laufzeit eines Gerätes (z.B. Pumpe, Brenner).
Starts         | Bestimmte die Zeit der Einschaltvorgänge eines Gerätes (z.B. Brenner).
BurnerStatus   | Bestimmt den Status des Brenners Aus, Stufe 1, Stufe 2 (bei ÖlBW).
MixerPosition0 | Ermittelt, ob der Mischwer auf in der Nullstellung ist.
               |
Read           | Wertet einen 

