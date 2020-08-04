Hier ist einen Sammlung von häufig auftauchenden Fragen und Fehlermeldungen und deren Antworten/Behebung

## 1. Fehler beim Learning des _Anlagenstatus Solar_

Bei Learning-Vorgang erscheint folgende Fehlermeldung:

```log
21:47:03,265|LEARN|Warning: Goto screen <Anlagenstatus Solar> not successfull, home screen is forced
21:47:32,422|LEARN|Warning: Goto with an unlearned Screen, algorithm or control.xml fail?
```
Diese Fehlermeldung kann beim Anlernvorgang bis zur Programmversion 1.2 auftreten.

Dieser Fehler tritt auf, wenn **vor** dem Start des Learning der Anlagenstatus (erreichbar über Sonstig/Anlagenstatus) nicht auf dem Bild "Warmwasserkreislauf" stand. Bei Anlagen mit einem Solarkreislauf steht der Anlagenmodus meist auf dem Bild mit dem Solarkreislauf, vor dem Learning muss der Anwender diesen manuell auf das des Warmwasserkreislaufes stellen.

Von der Version 1.3 an sollte dieser Fehler nicht mehr auftreten, da in dieser Version der Learning-Algorithmus umfangreich verbessert wurde und der Anlagenstatus auf einem beliebiken Kreis stehen kann.
