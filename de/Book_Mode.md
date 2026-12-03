# <%= @title %>

Der Buchmodus macht aus der Vorschau Seiten, die Sie wie in einem Buch umblättern. Marked setzt das Dokument mit derselben Paginierung, die es für den paginierten PDF-Export verwendet, sodass lange Listen, Tabellen und Codeblöcke sauber über die Seiten umbrechen.

## Buchmodus starten [entering-book-mode]

Wählen Sie {% appmenu Vorschau, Buchmodus %}. Wählen Sie den Befehl erneut, oder drücken Sie {% kbd esc %}, um zur normalen Vorschau zurückzukehren. Ist das Inhaltsverzeichnis geöffnet, schließt {% kbd esc %} es zuerst; ein erneuter Druck verlässt den Buchmodus. Der Buchmodus öffnet sich an der Stelle, die Sie gerade angesehen haben, und beim Verlassen springt die Vorschau zu der Seite, die Sie gelesen haben.

Marked merkt sich für jedes Dokument, ob der Buchmodus aktiv war, und öffnet es wieder an derselben Stelle.

## Seitenlayout [page-layout]

Die Seiten füllen die Höhe des Fensters. Ist das Fenster breit genug für zwei Seiten, zeigt Marked eine Doppelseite, sonst eine einzelne Seite. Ändern Sie die Fenstergröße, legt Marked das Buch neu an und bleibt beim selben Inhalt. Auch ein Wechsel des Vorschaustils oder eine Bearbeitung der Datei legt das Buch neu an.

## Seiten umblättern [turning-pages]

- Ziehen Sie an einer Seitenecke, um die Seite zu wölben, oder klicken Sie in die Nähe einer Ecke, um umzublättern.
- Wischen Sie mit zwei Fingern auf dem Trackpad nach links oder rechts.
- {% kbd right %}, {% kbd j %}, {% kbd space %}, {% kbd pgdn %} oder {% kbd down %}: nächste Seite.
- {% kbd left %}, {% kbd k %}, {% kbd shift space %}, {% kbd pgup %} oder {% kbd up %}: vorherige Seite.
- {% kbd shift right %} oder {% kbd shift left %}: fünf Seiten vor oder zurück.
- {% kbd cmd right %}, {% kbd end %}, {% kbd cmd left %} oder {% kbd home %}: letzte oder erste Seite.

Ein Klick auf einen Link zu einer anderen Stelle im Dokument, etwa eine Fußnote, eine Überschrift oder einen Querverweis, blättert zu der Seite, die das Ziel enthält.

## Untere Leiste und Inhalt [page-bar]

Die Leiste am unteren Fensterrand hat Schaltflächen für die erste, die vorherige, die nächste und die letzte Seite, eine Reihe von Seitenmarkierungen zum Springen und die aktuelle Seitenzahl. **Inhaltsverzeichnis** öffnet eine Liste der Überschriften mit ihren Seitenzahlen; ein Klick springt zu dieser Seite.

## Text auswählen [selecting-text]

Ziehen auf einer Seite blättert sie um, außer der Zug beginnt auf einem Link. Halten Sie {% kbd cmd %} gedrückt und ziehen Sie, um stattdessen Text auszuwählen, und kopieren Sie ihn wie gewohnt.

## Einschränkungen [limitations]

- Lesemodus, Schnelllesen oder Suchen starten beendet den Buchmodus. Den Buchmodus einzuschalten beendet Lesemodus und Schnelllesen und schließt die Suchleiste.
- Der Buchmodus steht für Fountain-Drehbücher und HTML-Dokumente nicht zur Verfügung.
- Sehr lange Dokumente brauchen einen Moment für das Layout. Marked zeigt dabei „Laying out pages“.
