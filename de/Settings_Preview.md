# <%= @title %>

Optionen unter {% prefspane Preview %}:

![Einstellungen: Vorschau][1]

[1]: images/screenshots/preferences-Preview.jpg @2x width=714px height=1031px class=preferencepane-scroll

### Vorschauverhalten [preview-behavior]

Überschriften klappen Abschnitte ein
: Ein Klick auf ein Überschriftenelement klappt den Abschnitt zwischen ihm und der nächsten Überschrift ein.

Erfordert ⌘-Klick
: Ist dies aktiviert, klappen Überschriften nur ein oder aus, wenn Sie bei gedrückter Befehlstaste darauf klicken.

Navigation für die Mini-Übersicht aktivieren
: Erzeugt eine visuelle Übersicht des Dokuments, die beim Drücken von „0“ erscheint. Bei großen Dokumenten kann das Rendern kurz verzögert sein.

Vorschau- und Quelltext-Scrollen synchronisieren
: Sofern Ihr Editor das unterstützt, hält Marked die Vorschau an der entsprechenden Stelle im Quelldokument.

Geschwindigkeitsablesung mit Scrollposition synchronisieren
: Hält das [Speed Reading](Speed_Reading.html)-Overlay an der Scrollposition der Vorschau ausgerichtet. Das lässt sich auch über das Speed-Read-Overlay umschalten.

### Zusätzliche Funktionen [additional-features]

Das Inhaltsverzeichnis verfolgt die Scrollposition
: Das Inhaltsverzeichnis hebt den aktuellen Abschnitt hervor.

Aktuelle Überschrift oben in der Vorschau anzeigen
: Zeigt über der Vorschau einen kleinen Überschriften-Pfad. Er wird beim Scrollen aktualisiert. Ein Klick auf eine Überschrift im Pfad springt dorthin.

Link-Symbole an Überschriften anzeigen
: Zeigt neben Überschriften ein Link-Symbol, wenn der Mauszeiger darauf zeigt. Ein Klick kopiert einen Marked-Link zu dieser Überschrift.

Hervorhebungen anzeigen, wenn der Lesemodus aus ist
: Lässt gespeicherte Lesehervorhebungen auch außerhalb des Lesemodus sichtbar.

Hervorhebungssignatur
: Name zur Zuordnung exportierter Lesehervorhebungen.

Link-Popover aktivieren
: Zeigt ein Popup-Menü, wenn externe Links angeklickt und vor dem Loslassen gehalten werden.

Links immer im Hintergrund öffnen
: Öffnet Weblinks im Standardbrowser, ohne von Marked wegzuschalten. Befehlstaste-Klick öffnet den Link im Hintergrund.

Popup-Statistiken zur Textauswahl
: Zeigt bei jeder Auswahl ein Popup mit der Wortanzahl für den ausgewählten Text an.

URLs bei Aktualisierung automatisch validieren
: Validiert URLs beim Laden und Aktualisieren des Dokuments. Zeigt nur bei Fehlern Ergebnisse an.
: Führt bei jeder Dokumentaktualisierung die [Link-Validierung](Link_Validation.html) aus (bei sehr vielen Links kann das langsam sein und sollte vermieden werden).

### Zur Bearbeitung scrollen [scroll-to-edit]

Zur Bearbeitung scrollen
: Beim Aktualisieren der Vorschau kann Marked die erste Stelle bestimmen, an der sich das Dokument geändert hat, und automatisch dorthin scrollen. So bleibt die Vorschau mit Ihrer aktuellen Position im bearbeiteten Dokument synchron. Die Markierung der letzten Bearbeitung ist der erste Unterschied im Dokument seit der letzten Aktualisierung. Aktivieren Sie „Diff-Reihenfolge umkehren“, gilt stattdessen der letzte Unterschied im Dokument (von oben nach unten) als letzte Bearbeitung.

Alle Diff-Marker anzeigen
: Ist dies aktiviert, werden alle Unterschiede zwischen der letzten Aktualisierung und dem aktuellen Inhalt am Rand hervorgehoben. Sie können mit <kbd>e</kbd> (vorwärts) und {% kbd shift E %} (rückwärts) durch die Änderungen navigieren; sie werden dabei in die Mitte der Ansicht gescrollt.

Markierung für die letzte Bearbeitung anzeigen
: An der Stelle der ersten erkannten Bearbeitung erscheint eine kleine rote Markierung. Schalten Sie sie aus, um sie unsichtbar zu machen. (Erfordert **Alle Diff-Marker anzeigen**.)

Diff-Reihenfolge umkehren
: Ist dies aktiviert, werden Unterschiede in umgekehrter Reihenfolge (von unten nach oben) markiert. Das betrifft die Navigation: <kbd>e</kbd> navigiert nach oben, {% kbd shift E %} nach unten. Die „letzte Bearbeitung“ wird zum letzten Unterschied im Dokument.

Diese Einstellung gilt für die normale Vorschau. Ist [Deck](Deck.html) eingeschaltet, schaltet der Menüpunkt „Zur Bearbeitung scrollen“ die Funktion getrennt für das Deck. Dort ist sie zunächst aus, und Ihre Wahl wird mit dem Dokument gespeichert. Siehe [Zur Bearbeitung scrollen in einem Deck](Deck.html#deck-scroll-to-edit).

### Wiki-Verlinkung [wiki-linking]

[[Wiki-Links]] konvertieren
: Aktiviert Markeds [Wiki-Navigation](Wiki_Navigation.html) für die `[[wiki link]]`-Syntax.

Standarderweiterung
: Die Dateinamenserweiterung, die Marked beim Auflösen von Wiki-Links ohne Erweiterung verwendet (zum Beispiel `md`).

### Deck [deck]

Standard-Deck-Theme
: Das Theme, das [Deck](Deck.html) verwendet, wenn ein Dokument keines festlegt: Standard, League, Nacht, Solarized, Papier oder Dracula.

Standard-Erscheinungsbild für Deck
: Ob Deck standardmäßig hell oder dunkel erscheint oder der Einstellung von macOS folgt (Automatisch). Eine Angabe im Front Matter des Dokuments oder Ihre Wahl im Menü „Vorschau“ hat Vorrang.

### Aussehen [appearance]

Dunkler Modus
: Zeigt alle Fenster im Modus „Hoher Kontrast“ – mit dunkler Oberfläche und, falls vorhanden, der invertierten Version des aktuellen Stils (gilt möglicherweise nicht für Eigene Stile).

Systemeinstellung anpassen
: Schaltet den Dunkelmodus automatisch um, wenn der macOS-Dunkelmodus systemweit ein- oder ausgeschaltet wird.

Vollständigen Pfad im Fenstertitel anzeigen
: Ist dies aktiviert, zeigt Marked den vollständigen Pfad zum aktuellen Dokument im Fenstertitel an.
