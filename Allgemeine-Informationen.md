## Allgemeine Informationen
![start](https://user-images.githubusercontent.com/15856741/227493842-50ccaddc-2e27-42e5-9a41-730dd854d62e.png)

1. Diese Schaltfläche löscht den Inhalt des USERSCRIPTS Ordners im tso_portable Ordner Pfad: %localappdata%\tso_portable\Userscripts
2. Diese Schaltfläche öffnet den Client Ordner (%localappdata%\tso_portable).
3. Version Information
4. Email zum einloggen (Ubisoft Account)
5. Passwort
6. Aktuell nur für französische Server von Bedeutung
7. Auswahlliste - die Liste der verfügbaren Spielwelten. Ab Version 1.5.4.4 können Sie auch den Testserver auswählen. Er befindet sich am Ende der Liste. **Warnung! ** Wenn Sie den Client mit dem Testserver starten, wird die Datei client.cwf im Ordner tso_portable überschrieben. Wenn Sie dies vermeiden möchten, verwenden Sie den Parameter --tsofolder <ordner_name> (siehe detaillierte Beschreibung unten).
8. Die Schaltfläche zum Starten der Verbindung.
9. Die Infozeile mit dem aktuellen Status des Clients.
10. Client beenden
11. Drücken Sie '?', um alle Startparameter anzuzeigen.

#### Startparameter

<img width="306" alt="parameter" src="https://user-images.githubusercontent.com/15856741/227494064-654a7a2b-e36a-499c-a522-91d7d97897e9.png">

Sie können einige der unten aufgeführten Parameter für Client-Verknüpfungen verwenden.

`client.exe --x64` - Startet die 64bit Runntime von AdobeAir

`client.exe --debug` - erstellt im Falle eines Fehlers eine Datei debug.txt mit einem Fehlerbericht

`client.exe --lang [de|us|en|fr|ru|pl|es2|es|nl|cz|pt|it|el|ro]` - ändert die Sprache der Spieloberfläche. Zum Beispiel, `client.exe --lang de` erlaubt es, mit Deutsch auf dem EU-Server zu spielen.

`client.exe --login blabla@gmail.com --password password` - set login _blabla@gmail.com _and password _password_ zum starten des Clients

`client.exe --skip` - erlaubt es, die Überprüfung der client.swf auf Aktualität zu überspringen (dieser Parameter wird bei Problemen mit sirris.tsomaps.com nützlich sein). Achtung! Um client.swf zu aktualisieren, müssen Sie es nach der Wartung entfernen.

`client.exe --autologin` - ermöglicht den Start des Clients mit Login/Passwort aus setting.dat

`client.exe --autologin --collect` - wie die vorhergehende, aber mit den Highlights der Sammlerstücke. Achtung! UbiCollect sollte ausgeführt werden!

`client.exe --window [fullscreen|maximized]` - Spiel im Vollbildmodus oder in einem maximierten Fenster starten

`client.exe --config file.dat` - ermöglicht den Start des Clients mit Login/Passwort aus der benutzerdefinierten Datei.dat. Sie können verschiedene Konfigurationsdateien für verschiedene Konten in einem Ordner verwenden. Wenn die Datei settings.dat nicht existiert, wird sie erstellt. Sie sollten sie in file.dat oder einen anderen Namen umbenennen, den Sie bevorzugen.

`client.exe --clientconfig your_nickname.json`. Beim ersten Start erstellt der Client im Ordner tso_portable eine Datei mit Einstellungen mit dem Namen your_nickname.json anstelle von settings.json. Hier speichert der Client Einstellungen wie Vorlagenordner, Benutzerskripte und Standardfilter. Dies könnte für diejenigen nützlich sein, die mehrere Konten auf demselben Computer haben.

`client.exe --fastlogin`. **Nicht empfohlen, wenn Sie mögliche Probleme nicht verstehen. Lesen Sie diesen Abschnitt sorgfältig durch. **.  Der Parameter erlaubt es Ihnen, alle Ubisoft-Autorisierungsschritte zu überspringen und den Client sofort zu starten. Der erste Durchlauf sollte ohne diesen Parameter erfolgen, er schreibt das Autorisierungs-Token in die Datei settings.dat und verwendet es dann für weitere Autorisierungen. **Jede Anmeldung von einem anderen Ort aus (von einem anderen Computer, von einem Browser auf der Siedler-Hauptseite usw.) macht dieses Token ungültig und Sie erhalten beim nächsten Client-Start eine Fehlermeldung (Mann mit einem Hammer).** 

Zusätzlich speichert settings.dat Informationen über Sprache, Fenster, collect, clientconfig und so weiter, wenn diese beim Start angegeben wurden. Das bedeutet, wenn Sie zuerst "client.exe --lang de --window maximized --collect" ausführen, wird der zweite Lauf "client.exe --fastlogin" mit deutscher Sprache, maximiertem Fenster und aktiviertem UbiCollect gestartet.

`client.exe --tsofolder some_folder_name` - ermöglicht es, einen alternativen Ordner für Arbeitsdateien anstelle von tso_portable festzulegen. Nützlich für mehrere Konten auf demselben Computer oder zum Spielen auf einem Testserver.
Komplettes Beispiel:
"G:\Games\Siedler Online Grinch\client.exe" --autologin --clientconfig settingsGrinch.json --x64 --tsofolder tso_portable2 
--autologin für überspringen des login Buttons
--clientconfig settingsGrinch.json für separate settings.json
--x64 für 64 bit runtimes
--tsofolder tso_portable2 für einen separaten tso_portable ordner

`client.exe --http_timeout 60000` - setzt den Timeout für die Serververbindung in Millisekunden. Der Standardwert ist 20000 Millisekunden. Dies kann nützlich sein, wenn Ihre Internetverbindung langsam oder instabil ist. Typischer Grund für eine Erhöhung - Autorisierungsfehler durch Timeout. 

Beispiel:

`client.exe --autologin --config julius.dat --clientconfig julius.json --login "xxx@gmail.com" --password mypassword --lang ru --collect --http_timeout 60000`
### Kopfleiste des Client

![Kopfleiste](https://user-images.githubusercontent.com/117899493/227769498-c18b4e8a-3b38-46ec-9b5b-59b482363fe0.jpg)
In der Kopfzeile des Clients können Sie den Namen des TSO-Servers und den Spitznamen eines Spielers sehen. Außerdem sind Menüelemente (Tabs) zu sehen, in Klammern sind Hotkeys dargestellt. Bezieht sich auf die Version 1.5.6.1 des TSO-Clients.



### Allgemeine Einstellungen
#### 1. Allgemeine Optionen:
In der Kopfleiste des Client sind verschiedene Fenster zum Aufrufen. Hier werden die verschiedene Punkte kurz erklärt.
##### Anleitung als PDF von Audi
[Hilfe im Reiter "Allgemein"](https://docs.google.com/viewer?url=https://github.com/fedorovvl/tso_client/files/11062531/Hilfe_Optionen.pdf)

### Feedback und Anregungen

### Häufige Fehler

### Zwielichtige Geschaefte
Neue Funktion. Zwielichtige Geschäfte (Auktion mit klassischem Bieterverfahren) wird jede Woche von Freitag bis Sonntag durchgeführt. Das Los selbst wird automatisch vom BB-Server bestimmt, ebenso wie die Ressource, für die es verkauft wird. Die Spieler können sich nicht in die Auswahl der Lose einmischen, sie können nur ein Gebot abgeben, um es nach dem klassischen Auktionsverfahren zu kaufen. Die Waren, die zum Verkauf angeboten werden, sind für alle Spielerzonen gleich. Gleichzeitig werden die Waren für jede einzelne Zone separat verkauft. Alle UNGEBRAUCHTEN/ÜBERZOGENEN Gebote werden an ihre Käufer zurückgegeben, aber im Moment gibt es einen Fehler in diesem Spiel, den BB versprochen hat, in naher Zukunft zu beheben. Bis zum Ende der Auktion kann Ihr Gebot von jedem Spieler überboten werden. Der Gewinner ist der Spieler, der zum Zeitpunkt des Auktionsendes das höchste Gebot abgegeben hat. Die Auktion endet um 21:00 GMT für EU-Sandycove-Spieler. Bitte beachten Sie, dass die Zeit für die Auktion nicht zwischen den verschiedenen Spielern und deren Zeitzonen synchronisiert ist, daher wird das Ende der Auktion für einige Spieler später/früher sein als für andere und umgekehrt.

Bevor Sie Gebote abgeben können, müssen Sie eine einmalige Zahlung für die Mitgliedschaft leisten, die derzeit bei 10.000 Goldmünzen liegt.

### Werkzeuge

### Spezialisten
#### Spezialisten Geos und Entdecker
##### Anleitung als PDF von Anja2103
[Anleitung Spezialisten](https://github.com/fedorovvl/tso_client/files/11060548/Anleitung_spezialisten.pdf)

#### Spezialisten Einsatzzeiten
##### Anleitung als PDF von Anja2103
[Anleitung Spezialisten Zeiten Einsatzzeit](https://github.com/fedorovvl/tso_client/files/11060552/Anleitung_Spezialisten_Zeiten_Einsatzzeit.pdf)

#### Spezialisten verwalten (z.B. Geos/Entdecker/Genes im Stern ausblenden)
##### Anleitung als PDF von Anja2103
[Anleitung Spezialisten Verwalten](https://github.com/fedorovvl/tso_client/files/11060556/Anleitung_spezialisten_verwalten.pdf)

### Truppen
#### Truppen befüllen und ins AT schicken
##### Anleitung als PDF von 7thDragon
[Beispiel für ein AT](https://github.com/fedorovvl/tso_client/files/11060558/Beispiel_fur_ein_AT.pdf)

### Einfache Kriegsfuehrung
##### Vorlagen Erstellung und Nutzung als Video von PiTi
https://youtu.be/ANUle09_oOE
##### Vorlagen Erstellung und Nutzung als PDF von Audi
[Vorlagen Erstellung und Nutzung](https://docs.google.com/viewer?url=https://github.com/fedorovvl/tso_client/files/11060563/Anleitung.pdf)

### Verknuepfungen
##### Verknüpfungen Erstellung und Nutzung als Video ca. ab Minute 30
https://youtu.be/ANUle09_oOE

##### Importieren & Exportieren von fertigen Vorlagen

##### Importieren & Exportieren als PDF von Audi
[Vorlagen Erstellung und Nutzung](https://docs.google.com/viewer?url=https://github.com/fedorovvl/tso_client/files/11092612/Anleitung_Vorlagen.pdf)


## Gebaeude

### Foerderungen
Auch abrufbar über F5

![Förderung](https://user-images.githubusercontent.com/117899493/227883673-adc0c0ae-a149-4336-953d-b151d13f2850.jpg)

![grafik](https://user-images.githubusercontent.com/117899493/227884289-11741779-8bbf-48db-8cc4-55d37de7f9af.png)

Der Buffs-Manager hat die Möglichkeit, Vorlagen für die Gebäude zu speichern, die Sie später buffen müssen. Diese Gebäude werden gebufft, die mit BEREIT-Meldungen gebufft werden können:

![grafik](https://user-images.githubusercontent.com/117899493/228198855-0ff9f483-b354-4fb2-a0e4-b94eeabe92c8.png)

Wichtiger Hinweis! Ihre Vorlage funktioniert nur in der Zone, in der sie aufgezeichnet wurde, d. h. wenn Sie die Vorlage auf der Insel Ihres Freundes aufgezeichnet haben, müssen Sie sie darauf öffnen, andernfalls erhalten Sie den Fehler FALSCHE ZONE.

![grafik](https://user-images.githubusercontent.com/117899493/228199389-5e2db4d2-0e99-4683-8ca3-33d3c84b7f50.png)

Am unteren Rand dieses Informationsfensters für Buffs wird die Gesamtmenge an Buffs angezeigt, die für die Aufgabe (Vorlage) benötigt werden. Um Buffs anzuwenden, drücke einfach SENDEN. Diese Liste von Buffs kann bearbeitet werden, indem Sie entfernen (klicken Sie auf das Kreuz neben der Nachricht) oder weitere Buffs hinzufügen, indem Sie auf die Schaltfläche MEHR AUFNEHMEN drücken.

![grafik](https://user-images.githubusercontent.com/117899493/228199843-797b523a-0dd2-4c33-b57b-ab8687934803.png)

Standardmäßig werden alle diese Vorlagen im Ordner MEINE DOKUMENTE in Form von *.txt-Dateien gespeichert. Sie können den Speicherort für Ihre Vorlagen ändern, dazu müssen Sie nur eine beliebige neue Vorlage aufnehmen und in Ihrem gewünschten Ordner speichern. Beim nächsten Mal bietet Ihnen der Client an, Ihre Vorlage in diesem neuen Ordner zu speichern.

### Produktionen

### Produktionsstaetten Uebersicht

### Events
##### Osterevent 2023

https://www.hagenbusch.de/forum/viewtopic.php?f=111&t=925