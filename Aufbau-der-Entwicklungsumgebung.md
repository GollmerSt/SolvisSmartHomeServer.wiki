## Eclipse
Der SolvisSmartHomeServer wurde mittels dem IDE Eclipse unter Windows entwickelt. Nachfolgende Ausführungen basieren auf Eclipse unter Windows.
## Notwendige Zusatztools
Neben dem IDE Eclipse werden noch folgende Tools benötigt:
<table>
<tr><td>Java Development Kit (JDK)</td><td>Zur Erzeugung des Windows-Setup-File</td></tr>
<tr><td>Inno-Setup 6</td><td>Ich verwende wegen aus Lizenzgründen die Version 8.</td></tr></table>

## Notwendige Environment-Variablen
Das Ant-File, das die Pakete erstellt, benötigt folgende Umgebungsvariablen:

Name                              | Bedeutung
--------------------------------- | ---------
INNO_SETUP                        | Pfad des Verzeichnisses, in das Inno-Setup installiert wurde.
JAVA_HOME                         | Pfad zum JDK-Verzeichnis, das zur Erstellung der Pakete verwendet werden soll.
SOLVIS_SMART_HOME_SERVER_BASE_XML | Umgebungsvariable mit dem Pfad der eigenen base.xml.

#### Zu beachten:
Da die base.xml private Daten enthält (u.a. Mailadresse mit Passwort) muss man unbedingt darauf achten, dass man nicht versehentlich die private base.xml in GitHub eincheckt.

Daher ist es notwendig, einen eigene base.xml in einem Pfad anzulegen, der nicht Bestandteil des Projektes ist. Den Bezug zu dieser base.xml stellt dann die Environment-Variable SOLVIS_SMART_HOME_SERVER_BASE_XML her.

## Einrichten von Eclipse
Folgendes ist in Eclipse einzurichten, um ein Paket bauen zu können:

1.  Working-Tree importieren
1.  Als Build-File rechts oben unter Ant “build-user.xml” hinzufügen

## Ant file
Im Ant-File gibt es folgende Targets zur Paket-Erstellung:

Target | Bedeutung
------ | ---------
clean  | Löscht die durch Ant erstellten Verzeichnisse einschl. den Dateien
Build for me | Erstellt ein private-Verzeichnis mit dem Paket für eine Linux-Umgebung und mit dem privaten base.xml. Dieses Paket darf nicht veröffenlicht werden, da es eigene Kennungen, Passwörter etc. enthält.
Build users  | Erstellt neben dem private noch die Verzeichnisse publish Linux und publish Windows, in dem die Einzeldateien der zu veröffentlichten Pakete liegen. Weiter wird das Verzeichnis zip generiert, in dem die zu veröffentlichenden Zip-Dateien liegen.

Beim Debuggern muss man beachten, dass man immer als Aufruf-Parameter den folgenden mitgibt, damit die private base.xml verwendet wird:
--base-xml=%SOLVIS_SMART_HOME_SERVER_BASE_XML%

Folgende Debugging-Argumente sind sinnvoll:
<table>
<tr><td>Zum Debuggen des learnings</td><td>--server-learn --base-xml=%SOLVIS_SMART_HOME_SERVER_BASE_XML%</td></tr>
<tr><td>Standard</td><td>--base-xml=%SOLVIS_SMART_HOME_SERVER_BASE_XML%</td></tr>
</table>
