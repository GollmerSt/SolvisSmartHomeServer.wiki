# In Arbeit



Die folgenden Hinweise gelten allgemein für alle SmartHomeSystem, welche entweder mittels der Server-Client- oder der MQTT-Schnittstelle angebunden sind.

Die eigentliche Realisierung ist natürlich sehr System-abhängig, hier können daher nur allgemeine Hinweise gegeben werden.

Bei der folgenden Beschreibung beziehe ich mich mehr auf die MQTT-Schnittstelle, für die Server-Client-Schnittstelle gilt entsprechendes.

## Einstellung der Sollwerte

Zur Einstellung der Sollwerte kann man beispielsweise mittels eines Dreh- oder Schieberegler erfolgen. Der Einstellbereich der Regler und die Stufen können den vom Server gesendeten Meta-Daten entnommen werden.

### Auswertung der Meta-Beschreibung
Unter MQTT existiert dafür folgender Topic, hier für die Warmwasser-Temperatur:

`SolvisSmartHomeServer/mySolvis/C05:WassertemperaturSoll/meta`

Dieses Topic liefert folgende JSON-Struktur:
```JSON
{  
    "Writeable":true,  
    "Type":"CONTROL",  
    "Unit":"°C",  
    "Accuracy":1.0,  
    "IsBoolean":false,  
    "Upper":65.0,  
    "Lower":10.0,  
    "Step":1.0
}
```

Dieser JSON-Ausdruck gibt an, dass die Einheit °C ist, der kleinste Wert somit 10,0°C, der größte 65°C und die Schrittbreite 1°C beträgt.
Entsprechend diesen Angaben kann man dann einen Schieberegler oder Drehknopf definieren.

### Lese- und Schreibwerte

Werte werden über die MQTT-Schnittstelle immer als String übergeben um Big- bzw. Little-Endian-Probleme zu umgehen.

Unter folgendem Topic kann man den aktuell eingestellten Sollwert auslesen (subscripe):

`SolvisSmartHomeServer/mySolvis/C05:WassertemperaturSoll/data`

In der dem Installationspaket beiliegenden ioBroker-Objekt-Liste ist diesem Pfad entsprechendes Objekt angelegt. Eine Veränderung (z.B. Änderung durch den Anwender direkt an der SolvisControl2 bewirkt dann ein Ereignis/Event mit diesem Pfad.

Mit diesem Ereignis/Event muss man dann den aktuellen Wert des Dreh-/Schiebereglers setzen.

Eine Sollwert-Veränderung erfolgt über folgenden Topic (publish):

`SolvisSmartHomeServer/IoBroker/mySolvis/C05:WassertemperaturSoll/cmnd`

Bei der ioBroker-Objektliste ist der publish-Topic als folgendes Objekt abgebildet:

`SolvisSmartHomeServer/IoBroker/mySolvis/C05:WassertemperaturSoll/cmnd`

Mit dem gelesenen Sollwert stellt man dann denn Wert den aktuellen Wert des Dreh-/Schiebereglers ein. 

Verstellt der Anwender den Dreh-/Schieberegler, muss 