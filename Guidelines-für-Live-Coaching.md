*Diese Karte dient als Vorlage für die Abläufpläne/Notizen/Guides für die Coaching-Sitzungen zu den einzelnen Übungsaufgaben*

# Material zur Aufgabe

- [Übungsaufgabe (Starterpaket und Handout)](https://github.com/Android-Regensburg/U13-Soundmachine)
- [Lösungsvorschlag](https://github.com/Android-Regensburg/U13-Soundmachine/tree/solution)

**Geplante Dauer der einzelnen Sitzungen (pro Lerngruppe): `25 Minuten`**

# Ziele

- Vertiefung der Layout-Gestaltung (speziell Linear- und/oder Grid-Layout)
- Umgang mit Medien, konkret Abspielen von Sounds
- Kurzer Einblick in das Erstellen von Styling Themes (xml bereits vorgegeben)

# Vorbereitung und Ablauf

## Vorbereitung

- Eigenen Rechner für Sitzung vorbereiten: *Android Studio* und ggf. auch Emulator starten, ILIAS-Kurs im Browser aufrufen, Foliensatz und Handout öffnen
- Projekt mit eigener Lösung oder Lösungsvorschlag öffnen
- Eigenen Rechner *anonymisieren*: *Notifications* abstellen, andere Browser-Tabs und Programme schließen, Skype, etc. abstellen, Desktop-Wallpaper ändern (?), Desktop aufräumen (?)
- Setup testen: Kamera und Mikrofon ausprobieren

## Ablauf

### Vor Beginn

- min. 10 Minuten vor Beginn der eigenen Übungen in allen Lerngruppen posten: *Hallo. Wir beginnen um 13:37 Uhr mit unserem Video-Chat. Den Anruf starte ich. Startet vorher schon mal Android-Studio und öffnet eure Lösung zur aktuellen Aufgabe. Bis gleich!*
- Video-Anruf (*Jitsi*) ca. 5 Minuten vor Beginn im RocketChat starten

### Intro (~ `5 Minuten`)

- Kurze Begrüßungsrunde (`1 Minute`)
- Ziele der Sitzung vorstellen (`1 Minute`)
- Hintergründe und Ziele der Aufgabe motivieren (ca. `2 Minuten`)

- Auf Lösungsvorschlag verweisen und fragen ob, jemand seine Lösung präsentierten möchte (Screen-Sharing verwenden)

### Eigene oder studentische Lösung besprechen (~ `20 Minuten`) 

**Eigene oder studentische Lösung besprechen und dabei eine klare Reihenfolge einhalten.** Auch wenn Studierende ihre Lösung vorstellen, moderieren wir dieses Vorgehen und bitten sie, der Gruppe bestimmte Bereiche der App vorzustellen. Sollten wir unsere eigene Lösung vorstellen müssen, gehen wir ähnlich vor und weisen stets auf den aktuellen Aufgabenteil hin, dessen Umsetzung aktuell vorgestellt wird. Stellen Studierende Ihren Code vor, passen wir uns dem anderen Modus an und kommentieren unbedingt die präsentierte Lösung.

Die Lösung selbst lässt sich aufgrund der Kürze des Codes wahrscheinlich in deutlich unter 20 Minuten präsentieren. Wichtig ist vor allem, den Studierenden den Umgang mit der MediaPlayer-Klasse zu demonstrieren und Best Practices anzusprechen.

**Layout** (`5 Minuten`)
- Vor allem Gliederung der Komponenten. Enwteder Linear-Layout, Grid-Layout oder beides. Evtl. kurz xml-Selectors und Style Themes ansprechen

**Code** (`15 Minuten`)
- Effizientes Initialisieren und setzen von OnClickListener für Buttons mit gleichen Aufgaben, bei GridLayout mit Children
- Einfaches Abspielen von Sounds mit MediaPlayer.create( )
- Erklärung zum LifeCycle, zugehörigen Interfaces, korrektes Auflösen und Wiederverwenden von Instanzen

### Ende ( `soweit noch Zeit übrig`)

- Nach Problemen fragen und diese besprechen
- Am Ende: Auf nächste Vorlesung und Übung hinweisen, Termin für nächstes Coaching nennen und Anmerken, dass auch außerhalb der Videokonferenzen im Chat Fragen gestellt und über die Inhalte diskutiert werden kann. **Zusammenarbeit in der Lerngruppe anregen.**

