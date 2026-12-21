# <%= @title %>

Marked 3 ist ein anderes Programm als Marked 2. Geschrieben wird weiterhin in einem anderen Programm, und Marked zeigt das Dokument weiterhin bei jedem Speichern an. Neu ist, wie viel Sie mit dieser Vorschau anfangen können: einen langen Text lesen, ein Buch durchblättern, ein Skript vorlesen oder eine Word-Datei weitergeben.

Hier stehen nur die wichtigsten Neuerungen. Das [vollständige Änderungsprotokoll](changelog.html) führt jede Version seit 3.0 auf.

## Lesen [read-it]

Der [Buchmodus](Book_Mode.html) setzt die Vorschau als Buch, in dem Sie umblättern, mit Cover, Inhaltsverzeichnis und Lesezeichen an der zuletzt gelesenen Stelle. Er paginiert genauso wie der Export als paginiertes PDF, sodass Vorschau und Export übereinstimmen.

Der [Lesemodus](Reading_Mode.html) ist für lange Dokumente gedacht. Er merkt sich, wo Sie stehen, hebt den aktuellen Block hervor und speichert Hervorhebungen, die Sie kommentieren und exportieren können.

Der [Teleprompter](Teleprompter.html) ist zum Vorlesen gedacht. Er wechselt zu einem Stil mit großer Schrift und blendet eine Steuerleiste mit Wiedergabe, Pause und Zurückspulen ein. Mit [Stimme folgen](Teleprompter.html#follow-voice) scrollt die Vorschau, während Sie sprechen, und die [Aufnahme](Teleprompter.html#recording) sichert das Gelesene als M4A-Datei.

[Deck](Deck.html) zeigt die Vorschau als Foliensatz, mit Sprechernotizen, schrittweise aufgebauten Listen, Übergängen, sechs Themes und einer Präsentation auf einem zweiten Bildschirm. Über die [Folienübersicht](Deck.html#overview), gegliedert nach Ihren `#`-Überschriften, springen Sie zu jeder beliebigen Folie. „Zur Bearbeitung scrollen“ kann Ihren Änderungen durch den Foliensatz folgen.

## Weitergeben [hand-it-off]

Die Unterstützung für [Word](Working_With_DOCX.html) ist neu geschrieben. Öffnen Sie eine DOCX-Datei, wandelt Marked sie in sauberes Markdown um und übernimmt nachverfolgte Änderungen als CriticMarkup. Beim Export entsteht eine DOCX-Datei mit echten Word-Formatvorlagen, Kopf- und Fußzeilen.

Projekte aus [Scrivener 3](Scrivener_Support.html) kompiliert Marked jetzt selbst und aktualisiert die Vorschau bei jedem Speichern. Die externen Skripte, die Marked 2 dafür brauchte, sind nicht mehr nötig.

Auch die Verarbeitung von [CriticMarkup](CriticMarkup.html) ist neu geschrieben. Die Vorschau zeigt wahlweise das Markup, den ursprünglichen oder den bearbeiteten Text, und externe Skripte braucht es auch hier nicht mehr.

## Nutzen [put-it-to-work]

[Eigene Regeln](Custom_Processor.html) führen einen Prozessor, einen Shell-Befehl oder eine Textumwandlung aus, wenn eine Datei zu einem Namen, einem Pfad oder einem Textinhalt passt.

Mit [Einen Ordner durchsehen](Folder_Watching.html#review-a-folder) gehen Sie die Dateien eines Ordners der Reihe nach durch. Eine Seitenleiste listet sie auf, der Fenstertitel zeigt den Fortschritt, und jede gelesene Datei wird abgehakt.

[Dokument befragen](AI_Ask_About_Document.html) fasst ein Dokument zusammen und beantwortet Fragen dazu, mit Apple Intelligence direkt auf Ihrem Mac.

Beim [EPUB-Export](EPUB_Export.html#designing-a-cover) gestalten Sie das Coverbild aus einer Farbe, einem Farbverlauf, einem Logo oder einem einzelnen Bild, in jeder Schrift, die auf Ihrem Mac installiert ist.
