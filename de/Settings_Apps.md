# <%= @title %>

Optionen unter {% prefspane Apps %}:

(Siehe [Zusätzliche App-Unterstützung](Additional_Application_Support.html))

![Einstellungen: Apps][1]

[1]: images/screenshots/preferences-Apps.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Externe Editoren [external-editors]

Texteditor
: Wählen Sie einen Texteditor, der das aktuelle Dokument erhält, wenn Sie {% kbd cmd E %} drücken.

Textdatei-Links öffnen in
: Legt fest, wie sich Marked verhält, wenn ein in einem Vorschaufenster angeklickter Link zu einer lokalen Textdatei führt.

Neue Dateien automatisch bearbeiten
: Beim Befehl „Neue Datei“ öffnet diese Option die erstellte Datei automatisch in Ihrem gewählten externen Editor.

Bildbearbeiter
: Wählen Sie eine Anwendung, die geöffnet wird, wenn Sie mit Rechtsklick auf ein lokales Bild „Bild bearbeiten“ wählen.

Bildanmerkungs-/Markup-Editor
: Wählen Sie eine Anwendung, die geöffnet wird, wenn Sie mit Rechtsklick auf ein lokales Bild „Bild kommentieren“ wählen.

Ist kein Editor gewählt, zeigt Marked beim Bearbeiten oder Kommentieren ein Menü der installierten Anwendungen. Das Menü enthält gängige Markdown-, Bild- und Anmerkungswerkzeuge, die auf Ihrem Mac gefunden werden, eine Option **Andere…**, um eine beliebige App aus `/Applications` zu wählen, und **Diese App immer verwenden** (standardmäßig aktiviert), um Ihre Wahl als Standard zu speichern. Über die Löschen-Schaltfläche (Kreis mit X) neben jedem Auswählen-Steuerelement unter {% prefspane Apps %} entfernen Sie eine Auswahl und kehren zur Übersicht zurück.

### Anwendungsspezifische Einstellungen [application-specific-settings]

Kommentare und Anmerkungen standardmäßig anzeigen
: Ist dies aktiviert, erscheinen in Scrivener-, Fountain-, Word- und CriticMarkup-Dokumenten gemachte Anmerkungen hervorgehoben in der Vorschau. Deaktivieren, um sie ganz auszublenden. Beim Lesen eines Dokuments lassen sie sich auch über das Menü {% appmenu {{gear}}, Korrekturlesen ({{ctrl}}{{cmd}}C) %} umschalten.
: Sind Kommentare aktiviert, erscheinen Kommentare und Fußnoten in einer Seitenleiste. Fahren Sie über einen Kommentar, wird auf seine Stelle im Dokument verwiesen.

#### Hookmark [hookmark]

Hook://-URLs in Bildern/Links auflösen
: Marked kann von Hookmark erzeugte URLs lesen und zu ihrem Pfad auf der Festplatte auflösen.

#### Leanpub/GitBook [leanpubgitbook]

Leanpub-Unterstützung aktivieren
: Interpretiert Dateien namens `Book.txt` als Indexdateien und verarbeitet spezielle Leanpub-Syntax.

GitBook-Unterstützung aktivieren
: Interpretiert Dateien namens `SUMMARY.md` als Indexdateien für GitBook-Dokumentation.

#### DocC [docc]

[(Infos zur DocC-Unterstützung)](DocC_Support.html)

DocC-Bildverweise auflösen
: Löst innerhalb eines `.docc`-Dokumentationskatalogs erweiterungslose `![](ImageName)`-Verweise auf Bilder im `Resources`-Ordner des Katalogs auf, einschließlich `~dark`- und `@2x`-Varianten.

Dunkle und @2x-Bildvarianten auflösen
: Erkennt bei lokalen Bildern mit Dateierweiterung (`images/icon.png`) zugehörige `~dark`- und `@2x`-Dateien im selben Ordner und erzeugt responsives `<picture>`-Markup. Funktioniert in jedem Markdown- oder HTML-Dokument, nicht nur in DocC-Katalogen. Siehe [Bildvarianten](Image_Variants.html).

#### MarsEdit [marsedit]

Titel des Beitrags als H1-Überschrift einfügen
: Verwendet den Titel des ausgewählten Beitrags als Markdown-Überschrift.

Metadaten als Tabelle anzeigen
: Ist dies aktiviert, werden Metadaten wie Kategorien und Titel als Markdown-Tabelle in der Vorschau angezeigt.

#### Ordner [folders]

Nur diese Erweiterungen in der Vorschau anzeigen
: Beim Öffnen eines Ordners sucht Marked das zuletzt geänderte Dokument und greift dabei standardmäßig auf Erweiterungen wie `md`, `mmd` und `html` zurück.

Dateiendungen für die Ordnervorschau
: Die Erweiterungen, nach denen Marked beim Öffnen eines Ordners sucht. Verfügbar, wenn **Nur diese Erweiterungen in der Vorschau anzeigen** aktiviert ist. Die Liste hier überschreibt die Standardeinstellung.

#### Scrivener [scrivener]

[(Infos zur Scrivener-Unterstützung)](Scrivener_Support.html)

Dokumenttitel als Überschriften einfügen
: Wertet die Titel von Seiten und verschachtelten Seiten aus, um hierarchische Markdown-Überschriften zu erzeugen.

Compile-Metadaten ergänzen, wenn sie fehlen
: Hat ein Scrivener-Projekt kein `metadata`-Dokument und keinen vorhandenen MultiMarkdown-Header, werden Titel und Autor aus den Kompilierungseinstellungen des Projekts (`Settings/compile.xml`) vorangestellt.

.scriv-Dateien in Scrivener öffnen, wenn sie in Marked geöffnet werden
: Wird ein Scrivener-Dokument in Marked geöffnet, wird es automatisch auch in Scrivener geöffnet.

Markdown-Formatierung annehmen
: Behandelt Binder-Dokumente als in Scrivener verfasstes Markdown (getippte Listen, Tabellen, Abgrenzungen, Leerzeilen zwischen Absätzen) statt allein als Rich-Text-Struktur von Scrivener.

Scrivener-Returns behandeln als
: Legt fest, wie Return in Scrivener bei der Umwandlung in Markdown interpretiert wird. **Automatisch** folgt **Markdown-Formatierung annehmen**: weiche Zeilenumbrüche, wenn Markdown angenommen wird, sonst Absatzumbrüche. **Weiche Zeilenumbrüche (Zeilen verbinden)** führt aufeinanderfolgende Returns zu weichen Umbrüchen innerhalb eines Absatzes zusammen (eine Leerzeile beginnt einen neuen Absatz; abhängig von **Zeilenumbrüche in Absätzen beibehalten**). **Absatzumbrüche (getrennt lassen)** behält jedes Return als Markdown-Absatz. Pipe-Tabellen und abgegrenzte Codeblöcke bleiben unberührt.

#### Word [word]

[(Info zu Microsoft Word)](Microsoft_Word.html)

Änderungsverfolgung ↔ CriticMarkup umwandeln
: Ist dies aktiviert, wird die Änderungsverfolgung in Word-Dokumenten beim Import in CriticMarkup umgewandelt, und CriticMarkup wird beim Export von DOCX-Dateien in die Word-Änderungsverfolgung umgewandelt.

Ordner für eigene Word-Stile
: Klicken Sie auf **Ordner für eigene Word-Stile öffnen…**, um den Ordner zu öffnen, in dem Marked nach eigenen DOCX-Exportstilen sucht (`~/Library/Application Support/Marked/Custom Word Styles/` in Direct- und Setapp-Builds). In der Mac-App-Store-Version fragt Marked eventuell zuerst nach Zugriff und merkt sich den Ordner dann. Siehe [Arbeiten mit DOCX](Working_With_DOCX.html#adding-custom-export-styles).

#### Tree Outliner [tree-outliner]

[(Info zu Tree Outliner)](Tree_Outliner.html)

Überschriften bis Ebene
: Der Dokumenttitel ist eine Überschrift der Ebene 1. Gliederungsebenen bleiben bis zu dieser Ebene Überschriften, tiefere Knoten werden zu verschachtelten Listen, Notizen zu Absätzen. Gilt, wenn **Tree-Outliner-Gliederungen** unter **Als Mermaid-Mindmaps einbetten** deaktiviert ist.

#### Mindmaps und Gliederungen [MindMapsOutlines]

Als Mermaid-Mindmaps einbetten
: Jedes Kontrollkästchen steuert ein eingebundenes Format. Ist es **ein**, wird die eingebundene Datei in ein Mermaid-Mindmap-Diagramm (Tidy-Tree-Layout) umgewandelt. Ist es **aus**, verwendet Marked die Alternative für dieses Format.
: **Mindmaps (iThoughts)** – iThoughts X (.itmz), MindManager (.mmap), FreeMind (.mm). Ein: Mermaid-Mindmap. Aus: iThoughts bindet sein Vorschaubild ein; MindManager und FreeMind werden in verschachtelte Markdown-Listen umgewandelt.
: **FerventMind-Dateien** (.fvmd). Ein: Mermaid-Mindmap. Aus: die `preview.png` der Mindmap. Siehe [FerventMind](FerventMind.html).
: **OPML-Dateien** (.opml). Ein: Mermaid-Mindmap. Aus: verschachtelte Markdown-Liste.
: **OmniOutliner-Gliederungen** (.ooutline). Ein: Mermaid-Mindmap. Aus: verschachtelte Markdown-Liste (oder Checkliste, wo zutreffend).
: **Bike-Gliederungen**. Ein: Mermaid-Mindmap. Aus: verschachtelte Markdown-Liste. Siehe [Bike](Bike.html).
: **Tree-Outliner-Gliederungen** (.treeoutline). Ein: Mermaid-Mindmap. Aus: Markdown-Überschriften und -Listen. Siehe [Tree Outliner](Tree_Outliner.html).

#### Markdownifier [markdownifier]

Inline-Links verwenden
: Wandelt nach der Umwandlung einer Webseite in Markdown Links im Referenzstil in das Inline-Format `[text](url)` um.
