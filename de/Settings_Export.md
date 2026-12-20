# <%= @title %>

Optionen unter {% prefspane Export %}:

(Siehe [Exportieren](Exporting.html) für weitere Informationen)

![Einstellungen: Export][1]

[1]: images/screenshots/preferences-Export.jpg @2x width=920px height=1031px class=preferencepane-scroll

### Exportprofile [export-profile]

Profil exportieren
: Wählen Sie ein gespeichertes Profil aus dem Popup-Menü. Profile speichern einen vollständigen Satz an Exporteinstellungen für schnelles Wechseln zwischen Arbeitsabläufen (zum Beispiel Druck-PDF vs. Web-HTML). Das aktuelle Profil wird aktualisiert, wenn sich Einstellungen ändern. Siehe [Exportprofile](Exporting.html#export-profiles).

Neu
: Erstellt ein neues Profil aus den aktuellen Einstellungen.

Verwalten
: Öffnet den Profilmanager zum Umbenennen, Duplizieren oder Löschen von Profilen.

### Drucken und PDF [printpdf]

Links/Hervorhebungen für PDF/Print deaktivieren
: Entfernt beim Drucken die Formatierung (Unterstreichung und Farbe) von Links.

URL als Textanmerkung einfügen
: Beim Drucken oder PDF-Export erscheint die URL eines Links hinter dem verlinkten Text.

Bilder beim Kopieren von HTML einbetten
: Ist dies aktiviert, wird beim Kopieren von HTML in die Zwischenablage nach lokalen Bildern gesucht; sie werden Base64-codiert und als Data-URLs in den Quelltext eingebettet.

Hintergrundfarben und Bilder drucken
: Standardmäßig druckt bzw. exportiert Marked mit weißem Hintergrund. Wenn Sie Hintergrundfarben und Bilder aus eigenen Stilen einbinden möchten, aktivieren Sie diese Option.

Lesemodus-Hervorhebungen einschließen
: Gespeicherte Lesehervorhebungen standardmäßig beim Drucken oder Speichern als PDF einschließen.

Kommentare in Druck/PDF anzeigen
: CriticMarkup-, Scrivener-, Word- und Fountain-Kommentare beim Drucken oder PDF-Export als hervorgehobenen Inline-Text einbinden. Fußnoten stehen bereits im Dokument und bleiben unverändert.

Verwaiste Überschriften vermeiden
: Diese Option verhindert, dass Überschriften des nächsten Abschnitts am Seitenende ohne nachfolgenden Inhalt stehen.

Erste H1 als Ersatztitel verwenden
: Bei Apps wie Bear oder der Streaming-Vorschau können Sie mit dieser Option den Dateinamen durch den Inhalt des ersten H1 im Dokument ersetzen. Sind Metadaten für „title“ angegeben, haben diese immer Vorrang.

Titel zum Literaturverzeichnis hinzufügen
: Diese Überschrift vor das Literaturverzeichnis setzen, wenn das Dokument noch keine hat.

Titel
: Überschrift für das Literaturverzeichnis. Die Vorgabe ist Literaturverzeichnis. Dieses Feld ist verfügbar, wenn **Titel zum Literaturverzeichnis hinzufügen** aktiviert ist.

Fußnoten vor dem Literaturverzeichnis
: Fußnoten über dem Literaturverzeichnis lassen. Ausgeschaltet steht das Literaturverzeichnis zuerst und die Fußnoten danach. Das gilt, wenn Apex die Liste automatisch setzt. Die Option ist nicht verfügbar, solange **Fußnoten am Seitenende** aktiviert ist.

Fußnoten am Seitenende
: Fußnoten am Ende der Seite platzieren, auf der sie erscheinen, und nicht am Ende des Dokuments. Paginiertes PDF und der Buchmodus verwenden diese Platzierung. Solange die Option aktiv ist, sind **Fußnoten vor dem Literaturverzeichnis** und **Vor Fußnoten** nicht verfügbar.

Benutzerdefinierte Schriftgröße für Export/Druck
: Ist dies gesetzt, wird der gesamte Text anhand der gewählten Punktgröße skaliert (Standard ist eine Basis von 10 Punkt).

Benutzerdefinierte Schriftgröße für Export/Druck
: Punktgröße, die verwendet wird, wenn **Benutzerdefinierte Schriftgröße für Export/Druck** aktiviert ist. Der Bereich ist 8 bis 24.

### Inhaltsverzeichnis [table-of-contents]

Inhaltsverzeichnis ausdrucken
: Bindet ein automatisches Inhaltsverzeichnis in Druck/PDF ein.

Seitenumbruch danach
: Bricht nach einem eingefügten Inhaltsverzeichnis automatisch auf eine neue Seite um. Verfügbar, wenn **Inhaltsverzeichnis ausdrucken** aktiviert ist.

Inhaltsverzeichnis-Zeichen H1
: Wählt die Listenmarkierung für H1-Einträge im Inhaltsverzeichnis. **Inhaltsverzeichnis-Zeichen H2** bis **Inhaltsverzeichnis-Zeichen H6** setzen die Markierung für jede tiefere Ebene. Ebenen nach H6 verwenden die H6-Markierung.

### Druckränder definieren (Angabe in Punkten) [margins]

Oberer Rand
: Oberer Druckrand in Punkt. **Unterer Rand**, **Linker Rand** und **Rechter Rand** setzen die anderen drei Seiten.

### Kopf- und Fußzeilen: [headers-and-footers]

Konfigurieren Sie Schrift, Logo, Kopf- und Fußzeilenfelder, Datums- und Zeitformate, das Einschließen auf der ersten Seite, den Versatz der Seitennummerierung und Trennlinien. Feld-Platzhalter sind unter anderem `%title`, `%logo`, `%page`, `%total`, `%date`, `%time`, `%h1` und `%h2`.

Siehe [Kopf- und Fußzeilen](Exporting.html#headers-and-footers) in [Exportieren](Exporting.html) für die Platzhalter-Referenz und Beispiele. Siehe [Datums- und Zeitformate](Exporting.html#dateandtimeformats) für die Formatcodes von `%date` und `%time`.

Schriftart:
: Schrift für Kopf- und Fußzeilen.

Schriftgröße für Kopf- und Fußzeilen
: Punktgröße für Kopf- und Fußzeilentext.

Kopfzeile links
: Text oder Platzhalter für die linke Seite der Kopfzeile. **Kopfzeile Mitte** und **Kopfzeile rechts** setzen die anderen Kopfzeilenfelder. **Fußzeile links**, **Fußzeile Mitte** und **Fußzeile rechts** setzen die Fußzeilenfelder.

Datumsformat
: strftime-artige Formatzeichenkette für `%date` in Kopf- und Fußzeilen. Der Standard ist `%m-%d-%Y`. Siehe [Datums- und Zeitformate](Exporting.html#dateandtimeformats).

Zeitformat
: strftime-artige Formatzeichenkette für `%time` in Kopf- und Fußzeilen. Der Standard ist `%I:%M %p`. Siehe [Datums- und Zeitformate](Exporting.html#dateandtimeformats).

Kopfzeile auf der ersten Seite
: Ist die Option deaktiviert, wird auf der ersten Seite keine Kopfzeile gedruckt.

Fußzeile auf der ersten Seite
: Ist die Option deaktiviert, wird auf der ersten Seite keine Fußzeile gedruckt.

Versatz der Seitennummerierung:
: Passt an, mit welcher Nummer die Seitennummerierung beginnt. Haben Sie zum Beispiel auf der ersten Seite ein Inhaltsverzeichnis und möchten, dass die Nummerierung auf der zweiten Seite beginnt, setzen Sie den Versatz auf -1. Seite 2 wird dann zu Seite 1, und die Gesamtseitenzahl wird entsprechend angepasst.

Linie unter der Kopfzeile
: Druckt eine horizontale Linie unter der Kopfzeile.

Linie über der Fußzeile
: Druckt eine horizontale Linie über der Fußzeile.

Logo:
: Pfad zum Bild für `%logo` in einer Kopf- oder Fußzeile.

**Standardformate wiederherstellen** liegt im PDF-Exportfenster unter Kopf- und Fußzeilen. Die Schaltfläche setzt die Datums- und Zeitformat-Zeichenketten auf `%m-%d-%Y` und `%I:%M %p` zurück.

### Seitenumbrüche: [page-breaks]

Horizontale Linien durch Seitenumbrüche ersetzen
: Wandelt horizontale Linien im Dokument in Seitenumbrüche um. Das erzwingt zusätzlich Fußnoten auf einer neuen Seite.

Vor Fußnoten
: Fußnoten, falls vorhanden, auf einer eigenen Seite am Ende des gedruckten Dokuments einfügen. Nicht verfügbar, solange **Fußnoten am Seitenende** aktiviert ist.

Vor Literaturverzeichnis
: Das Literaturverzeichnis auf einer neuen Seite beginnen. Eine Überschrift direkt darüber bleibt beim Verzeichnis.

Vor H1s
: Überschriften der Ebene 1 als Abschnittstrenner verwenden, die immer auf einer neuen Seite beginnen.

Vor H2s
: Überschriften der Ebene 2 als Abschnittstrenner verwenden, die immer auf einer neuen Seite beginnen.

Erstes H1 ausschließen
: Die erste Überschrift der Ebene 1 im Dokument ignorieren, wenn H1 als Seitenumbrüche verwendet werden. Dieses Kontrollkästchen erscheint, wenn **Vor H1s** aktiviert ist.

Seitenumbrüche in der Vorschau anzeigen
: Zeigt eine helle gestrichelte Linie, wo Umbrüche mit der Syntax &lt;!\--BREAK\--&gt; oder durch Aktivieren der Auto-Umbruch-Optionen in den Export-Einstellungen eingefügt werden.
