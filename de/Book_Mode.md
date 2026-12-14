# <%= @title %>

Der Buchmodus macht aus der Vorschau Seiten, die Sie wie in einem Buch umblättern. Marked setzt das Dokument mit derselben Paginierung, die es für den paginierten PDF-Export verwendet, sodass lange Listen, Tabellen und Codeblöcke sauber über die Seiten umbrechen.

## Buchmodus starten [entering-book-mode]

Wählen Sie {% appmenu Vorschau, Buchmodus %}. Wählen Sie den Befehl erneut oder drücken Sie {% kbd esc %}, um zur normalen Vorschau zurückzukehren. Ist das Inhaltsverzeichnis geöffnet, schließt {% kbd esc %} es zuerst; ein erneuter Druck verlässt den Buchmodus. Der Buchmodus öffnet sich an der Stelle, die Sie gerade angesehen haben, und beim Verlassen springt die Vorschau zu der Seite, die Sie gelesen haben.

Marked merkt sich für jedes Dokument, ob der Buchmodus aktiv war, und öffnet es wieder an derselben Stelle.

## Seitenlayout [page-layout]

Die Seiten füllen die Höhe des Fensters. Ist das Fenster breit genug für zwei Seiten, zeigt Marked eine Doppelseite, sonst eine einzelne Seite. Wenn Sie die Fenstergröße ändern, setzt Marked das Buch neu und bleibt beim selben Inhalt. Auch ein Wechsel des Vorschaustils oder eine Änderung an der Datei setzt das Buch neu.

## Seiten umblättern [turning-pages]

- Ziehen Sie an einer Seitenecke, um die Seite umzuschlagen, oder klicken Sie in die Nähe einer Ecke, um umzublättern.
- Wischen Sie mit zwei Fingern auf dem Trackpad nach links oder rechts.
- {% kbd right %}, {% kbd j %}, {% kbd space %}, {% kbd pgdn %} oder {% kbd down %}: nächste Seite.
- {% kbd left %}, {% kbd k %}, {% kbd shift space %}, {% kbd pgup %} oder {% kbd up %}: vorherige Seite.
- {% kbd shift right %} oder {% kbd shift left %}: fünf Seiten vor oder zurück.
- {% kbd cmd right %}, {% kbd end %}, {% kbd cmd left %} oder {% kbd home %}: letzte oder erste Seite.

Ein Klick auf einen Link zu einer anderen Stelle im Dokument, etwa eine Fußnote, eine Überschrift oder einen Querverweis, blättert zu der Seite, die das Ziel enthält.

## Blätterleiste und Inhaltsverzeichnis [page-bar]

Die Leiste am unteren Fensterrand hat Schaltflächen für die erste, die vorherige, die nächste und die letzte Seite, eine Reihe von Seitenmarkierungen, über die Sie direkt zu einer Seite springen, und die aktuelle Seitenzahl. **Inhaltsverzeichnis** öffnet eine Liste der Überschriften mit ihren Seitenzahlen; ein Klick auf eine Überschrift springt zu ihrer Seite.

## Text auswählen [selecting-text]

Wenn Sie auf einer Seite ziehen, blättern Sie um, es sei denn, Sie beginnen auf einem Link. Um stattdessen Text auszuwählen, halten Sie beim Ziehen {% kbd cmd %} gedrückt. Kopieren Sie den Text dann wie gewohnt.

## Einschränkungen [limitations]

- Wenn Sie den Lesemodus, das Schnelllesen, den Teleprompter, Deck oder die Suche starten, verlässt Marked den Buchmodus. Umgekehrt beendet das Einschalten des Buchmodus Lesemodus, Schnelllesen, Teleprompter und Deck und schließt die Suchleiste.
- Der Buchmodus steht für Fountain-Drehbücher und HTML-Dokumente nicht zur Verfügung.
- Bei sehr langen Dokumenten dauert das Setzen der Seiten einen Moment. Marked zeigt währenddessen „Laying out pages“.
