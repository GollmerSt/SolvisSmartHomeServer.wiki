Das Programm durchläuft nach dem Start vier verschiedene Phasen. Erst in der dritten Phase sind sämtliche Messwerte eingelesen und das Modul ist zur Steuerung der Solvis-Anlage bereit.

#### Anwerkung:
> Die Phasen 1 und 2 werden im Learning-Mode ausgeführt. Dazu ist der Server mit den Parameter `--server-learn` aufzurufen. Ist der Lernvorgang (Phase 1 und 2) beendet, wird das Programm beendet.
> Die Phase 3 und 4 werden dann ausgeführt, wenn der Server normal gestartet wird. Das kann auch im Hintergrund erfolgen.

## Phase 1:	Learning der Bildschirme (nur beim ersten Start oder späteren Updates)

Beim ersten Start des Programmes und nach Änderung des _control.xml_-Files müssen die Grafiken angelernt werden, die zur Identifikation der Screens benötigt werden. Das erfolgt vom Server Großteils vollautomatisch, in dem es durch die verschiedenen Bildschirme der SolvisControl geht und sich dabei die zur Identifikation notwendigen Bildschirmbereiche merkt. Diese werden in die Datei „graficData.xml“ gespeichert, so dass die Learning-Phase nur beim ersten Starten des Moduls durchlaufen wird.

Dieser Teil erzeugt auf der Console folgende Einträge (Stand 03.08.2020, bei einem Heizkreis):

> 14:16:08,982|LEARN|Learning started.
> 14:16:30,874|LEARN|Screen grafic <Home> learned.
> 14:16:34,495|LEARN|Screen grafic <Solar> learned.
> 14:16:38,708|LEARN|Configuration mask: 0x1000001
> 14:16:46,988|LEARN|Screen grafic <Nachttemperatur> learned.
> 14:16:46,991|LEARN|Screen grafic <NachttemperaturNotSelected> learned.
> 14:16:50,566|LEARN|Screen grafic <NachttemperaturSelected> learned.
> 14:16:57,301|LEARN|Screen grafic <Warmwasser> learned.
> 14:17:08,524|LEARN|Screen grafic <Tagestemperatur> learned.
> 14:17:08,527|LEARN|Screen grafic <TagestemperaturNotSelected> learned.
> 14:17:12,100|LEARN|Screen grafic <TagestemperaturSelected> learned.
> 14:17:25,919|LEARN|Screen grafic <Zirkulation> learned.
> 14:17:32,644|LEARN|Screen grafic <Sonstiges> learned.
> 14:17:32,645|LEARN|Screen grafic <Sonstiges 1> learned.
> 14:17:36,259|LEARN|Screen grafic <Heizkreise> learned.
> 14:17:39,844|LEARN|Screen grafic <Heizkreis> learned.
> 14:17:49,754|LEARN|Screen grafic <Schornsteinfeger> learned.
> 14:17:56,490|LEARN|Screen grafic <Anlagenstatus HK> learned.
> 14:18:00,090|LEARN|Screen grafic <Anlagenstatus WW> learned.
> 14:18:30,734|LEARN|Screen grafic <Sonstiges 2> learned.
> 14:19:04,612|LEARN|Screen grafic <Sonstiges_Nutzerauswahl> learned.
> 14:19:08,310|LEARN|Screen grafic <Nutzerauswahl> learned.
> 14:19:18,366|LEARN|Screen grafic <Zaehlfunktion> learned.
> 14:19:25,077|LEARN|Screen grafic <Sonstiges 3> learned.
> 14:19:28,782|LEARN|Screen grafic <Uhrzeit / Datum> learned.
> 14:19:32,379|LEARN|Screen grafic <Zeiteinstellung> learned.
> 14:19:35,905|LEARN|Screen grafic <Zeiteinstellung_YYYY> learned.
> 14:19:42,901|LEARN|Screen grafic <Zeiteinstellung_MM> learned.
> 14:19:49,976|LEARN|Screen grafic <Zeiteinstellung_DD> learned.
> 14:19:57,036|LEARN|Screen grafic <Zeiteinstellung_hh> learned.
> 14:20:04,014|LEARN|Screen grafic <Zeiteinstellung_mm> learned.
> 14:20:55,458|LEARN|Screen grafic <ModeTag> learned.
> 14:20:58,182|LEARN|Screen grafic <ModeNacht> learned.
> 14:21:00,744|LEARN|Screen grafic <ModeStandby> learned.
> 14:21:03,551|LEARN|Screen grafic <ModeTimer> learned.
> 14:21:12,403|LEARN|Screen grafic <WWPumpeAus> learned.
> 14:21:14,920|LEARN|Screen grafic <WWPumpeAn> learned.
> 14:21:17,436|LEARN|Screen grafic <WWPumpeAuto> learned.
> 14:21:23,341|LEARN|Learning finished.

7.2	Phase 2:	Learning der Status-Symbole (nur beim ersten Start)
Beim ersten Start des Programmes und nach Änderung des „control.xml“-Files müssen die Grafiken angelernt werden, die zur Identifikation der Status benötigt werden. Das erfolgt durch das Modul Großteils vollautomatisch, in dem es durch die verschiedenen Bildschirme der SolvisControl geht und sich dabei die zur Identifikation des Status notwendigen Symbole merkt. Diese werden in die Datei „graficData.xml“ gespeichert, so dass die Learning-Phase nur beim ersten Starten des Moduls durchlaufen wird.
Bei diesem Vorgang werden temporär die Betriebszustände der Anlage verändert!
Der Server stellt nach dem Anlernen der Symbole des jeweiligen Betriebsmodus wieder auf den ursprünglichen zurück, kurzzeitig befindet sich die Anlage jedoch in einem anderen Zustand, das sollte beachtet werden um entsprechend vorher oder nachher (wenn in dieser einzugreifen.
Dieser Teil erzeugt auf der Console folgende Einträge (Stand 26.02.2020):
14:19:35,905|LEARN|Screen grafic <Zeiteinstellung_YYYY> learned.
14:19:42,901|LEARN|Screen grafic <Zeiteinstellung_MM> learned.
14:19:49,976|LEARN|Screen grafic <Zeiteinstellung_DD> learned.
14:19:57,036|LEARN|Screen grafic <Zeiteinstellung_hh> learned.
14:20:04,014|LEARN|Screen grafic <Zeiteinstellung_mm> learned.
14:20:55,458|LEARN|Screen grafic <ModeTag> learned.
14:20:58,182|LEARN|Screen grafic <ModeNacht> learned.
14:21:00,744|LEARN|Screen grafic <ModeStandby> learned.
14:21:03,551|LEARN|Screen grafic <ModeTimer> learned.
14:21:12,403|LEARN|Screen grafic <WWPumpeAus> learned.
14:21:14,920|LEARN|Screen grafic <WWPumpeAn> learned.
14:21:17,436|LEARN|Screen grafic <WWPumpeAuto> learned.
14:21:23,341|LEARN|Learning finished.
Anmerkung: Die Bildschirm-Ausschnitte der Uhreinstellung werden auch in dieser Phase erkannt. Das hat Programm-interne Gründe.

7.3	Phase 3:	Auslesen der aktuellen Anlageparametern
In dieser Phase beginnt das zyklische Auslesen der Messwerte. Der Client erhält entsprechend die Werte.
Gleichzeitig erfolgt das Auslesen der Anlageparameter von der SolvisControl. Dies kann je nach Konfiguration einige Minuten in Anspruch nehmen.
7.4	Phase 4
In dieser Phase sind alle Anlagenparameter ausgelesen und die Messauswertung erfolgt zyklisch. Anlageparameter werden immer erst auf Anforderung gelesen/verändert. In dieser Phase wird auch analysiert, ob der Screen-Saver aktiv ist, ob ein Zugriff durch den Anwender selber erfolgt ist oder der Fehlerbildschirm angezeigt wird. Diese können entsprechende Events dann im SmartHome-System auslösen (außer Screen-Saver).
Wurde ein Eingriff durch ein Anwender direkt an der SolvisControl (oder über SolvisRemote) erkannt, werden alle Anlagenparameter erneut gelesen, wenn der Anwenderzugriff beendet ist.
7.5	Besonderheiten
Es gibt einige berechnete Werte, welche genauere Werte liefern, als die auf der SolvisControl angezeigten. Dazu gehören die Brennerlaufzeiten. Diese müssen regelmäßig mit den Werten abgeglichen werden, welche von der SolvisControl angezeigt werden, da diese andernfalls auseinanderlaufen. Dazu erfolgt entsprechenden dem Messwert eine Synchronisation. Diese bewirkt, dass in dieser Phase die SolvisControl innerhalb eines kurzen Zeitintervalls auf der Anzeige mit dem zu synchronisierenden Werte eingestellt bleibt. Werden die Werte das erste Mal synchronisiert, dauert dies solange, bis sich der Wert in der Solvis-Anzeige ändert.
Wird der Server das erste Mal genutzt, dauert diese Synchronisationsphase länger und bewirkt, dass solange der Brenner läuft die Zählfunktion-Anzeige auf dem Display der SolvisControl erscheint.
Da die Uhr der Solvis-Anlage nicht besonders genau ist (meine geht mehr als 1 Minute/Woche vor), wird diese vom Server ständig beobachtet. Weicht sie mehr als 30s von der Uhr des Systems ab, auf dem der Server läuft, wird sie automatisch korrigiert.
Es gibt auch noch die Möglichkeit die Uhr genauer zu trimmen, indem man mehrfach Dummy-Einstellungen der Uhr durchführt. Diese bewirken ein kurzzeitiges Stehenbleiben der Uhr, so dass damit noch genauer die Uhr gestellt werden kann. Wer will kann diesen Modus über die Datei „base.xml“ aktivieren.
Der Bildschirm der SolvisControl
