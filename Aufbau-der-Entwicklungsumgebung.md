## Eclipse

Der SolvisSmartHomeServer wurde mittels dem IDE Eclipse unter Windows entwickelt. Nachfolgende Ausführungen basieren auf Eclipse unter Windows.

## Notwendige Zusatztools

Neben dem IDE Eclipse werden noch folgende Tools benötigt:

<table>
<tr><td>Java Development Kit (JDK)</td><td>Zur Erzeugung des Windows-Setup-File. Ich verwende aus Lizenzgründen die Version 8.</td></tr>
<tr><td>Inno-Setup 6</td><td>Zur Erstellung der Windows-Installations-Datei</td></tr></table>

## Notwendige Environment-Variablen
Das Ant-File, das die Pakete erstellt, benötigt folgende Umgebungsvariablen:

Name                              | Bedeutung
--------------------------------- | ---------
INNO_SETUP                        | Pfad des Verzeichnisses, in das Inno-Setup installiert wurde.
JAVA_HOME                         | Pfad zum JDK-Verzeichnis, das zur Erstellung der Pakete verwendet werden soll. Z.B. `C:\Program Files\Java\jdk1.8.0_261`
SOLVIS_SMART_HOME_SERVER_BASE_XML | Umgebungsvariable mit dem Pfad der eigenen _base.xml_.

#### Zu beachten:
Da die _base.xml_ persönliche Daten enthält (u.a. Mailadresse mit Passwort) muss man unbedingt darauf achten, dass man nicht versehentlich die private _base.xml_ in GitHub eincheckt oder es nicht in den erstellten Installations-Packages enthalten ist. Das wird normalerweise bei Verwendung der obigen Environment-Variablen und der Generierung der Packages mittels des Ant-Files _build-user.xml_ verhindert, das zum Paket gehört.


## Einrichten von Eclipse
Folgendes ist in Eclipse einzurichten, um ein Paket bauen zu können:

1.  Working-Tree importieren
1.  Als Build-File rechts oben unter Ant “build-user.xml” hinzufügen

## Ant file
Im Ant-File gibt es folgende Targets zur Paket-Erstellung:

Target | Bedeutung
------ | ---------
clean  | Löscht die durch Ant erstellten Verzeichnisse einschl. den Dateien
Build for me | Erstellt das Verzeichnis _private_ mit dem Paket für eine Linux-Umgebung und mit dem persönlichen _base.xml_. Dieses Paket darf daher nicht veröffenlicht werden, da es eigene Kennungen, Passwörter etc. enthält.
Build users  | Erstellt neben dem Verzeichniss _private_ noch die Verzeichnisse _publish Linux_ und _publish Windows_, in dem die Einzeldateien der zu veröffentlichten Pakete liegen. Zusätzlich wird das Verzeichnis _zip files_ generiert, in dem die zu veröffentlichenden Zip-Dateien liegen.

Beim Debuggern muss man beachten, dass man immer als Aufruf-Parameter den folgenden mitgibt, damit die persönöliche _base.xml_ verwendet wird:

    --base-xml=%SOLVIS_SMART_HOME_SERVER_BASE_XML%

Folgende Debugging-Argumente sind sinnvoll:
<table>
<tr><td>Zum Debuggen des learnings</td><td>--server-learn --base-xml=%SOLVIS_SMART_HOME_SERVER_BASE_XML%</td></tr>
<tr><td>Standard</td><td>--base-xml=%SOLVIS_SMART_HOME_SERVER_BASE_XML%</td></tr>
</table>
