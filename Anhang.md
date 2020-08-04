## Kommando-Zeilen-Parameter
Übersicht über die Kommando-Zeilen-Parameter:

<tr><table><th>Parameter</th><th>Bedeutung</th></tr>
<tr><td>--server-learn</td><td>Lernt die Grafiken an (nur wenn notwendig).</td></tr>
<tr>
    <td>--server-terminate</td>
    <td>Beendet den laufenden Server-Prozess so, dass noch ein Backup-File der aktuellen Messwerte geschrieben werden.</td>
</tr>
<tr>
    <td>--server-restart</td>
    <td>Für den Restart des Servers notwendig, damit agentlib-Parameter nach dem Restart möglich sind (Remote-Debug).
        Dient nur der internen Verwendung, sollte man nicht von der Kommandozeile aus nutzen.</td>
</tr>
<tr><td>--string-to-crypt</td><td>Ermittelt aus einem Wort/Phrase einen AES-256 verschlüsselten Wert. Syntax ist folgende:<br/>  --string-to-crypt=Word</td></tr>
<tr><td>--test-mail</td><td>Sendet eine Test-Mail an die im base.xml angegeben Mailadressen</td></tr>
<tr>
    <td>--base-xml</td>
    <td>Hiermit kann eine spezielle base.xml verwendet werden, welche sich nicht im dem Start-Pfad des SolvisSmartHomeServers befindet.
        Der angegeben Pfad kann auch Environment-Variablen enthalten. Diese werden wie bei Windows in %-Zeichen eingeschlossen.
        Beispiel:<br/>
          --base-xml=%SOLVIS_SMART_HOME_SERVER_BASE_XML%</td>
</tr>
<tr>
    <td>--create-task-xml</td>
    <td>Erstellt während der Windows-Installation die notwendige Task.xml. Ist eine Quick-And-Dirty-Lösung, da ich nicht geschafft habe,
        mittels InnoSetup eine entsprechende Datei zu generieren (UTF-16LE mit Byte Order Mark). Andere Formate, welche die
        Aufgabenverwaltung annimmt, habe ich nicht gefunden. Warum Windows dort so restriktiv ist, ist mir ein Rätsel.
        Die Syntax ist folgende:<br/>
        -- create-task-xml =Pfad des base.xml-Files</td>
</tr>
<tr><td>--onBoot</td><td>Im Zusammenhang mit --create-task-xml zu verwenden. Der erstellte Windows-Task startet des SolvisSmartHomeServer nach jedem Boot-Vorgang, andernfalls erst mit der User-Anmeldung.</td></tr>
</table>
