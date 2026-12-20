# <%= @title %>

Optionen unter {% prefspane Style %}:

![Einstellungen: Stil][1]

[1]: images/screenshots/preferences-Style.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Stile [styles]

Standardstil
: Der hier ausgewählte Stil wird für alle neuen Fenster geladen, sofern nicht in den Metadaten ein [dokumentspezifischer Stil angegeben ist](Per-Document_Settings.html) (z. B. „Marked Style: Grump“).

Standard-Schriftgröße der Vorschau (px)
: Leer verwendet die Größe des Stils. Eine positive Zahl legt die Basisschriftgröße der Vorschau in CSS-Pixeln fest. Bilder behalten ihre Größe. Export und Druck verwenden diese Größe nicht.

Stile verwalten
: Öffnet das Fenster [Stil-Manager](Style_Manager.html). Fügen Sie CSS-Dateien von Ihrem Laufwerk hinzu, damit sie in den Stilauswahl-Menüs erscheinen. Verwenden Sie die Schaltfläche „Neuen Stil hinzufügen“ oder ziehen Sie CSS-Dateien in dieses Fenster. Ziehen Sie zum Umsortieren, und aktivieren oder deaktivieren Sie Stile über die Kontrollkästchen.

Weitere Stile
: Öffnet die Online-Stil-Galerie, um weitere Stile zu durchsuchen und zu installieren.

CSS-Änderungen verfolgen
: Ist dies aktiviert, überwacht Marked den aktuellen Stil auf Änderungen auf der Festplatte, was beim Bearbeiten eigener Stile und in der Webentwicklung hilft.

Zusätzliches CSS
: Hier hinzugefügtes CSS wird bei jedem Design nach dem normalen Stylesheet angehängt. Es ist eine bewusst partielle Ergänzung, kein vollwertiger Ersatz für ein Design.
: Marked schreibt die Selektoren in diesem Feld um – Druckregeln sollten deshalb `body.mkprinting #wrapper …` verwenden. Es gibt weder eine Größenbeschränkung noch eine Gültigkeitsprüfung; siehe [Eigenes CSS schreiben](Writing_Custom_CSS.html#additional-css-settings).
: Das gilt für alle Dokumente und alle Stile, auch für den HTML-Export, sofern die Stile eingebettet werden. Wollen Sie eigenes CSS je nach Bedingung auf Dokumente anwenden, verwenden Sie Eigene Regeln unter {% prefspane Processor %}.

### Mathe und Code [math-and-code]

Syntaxhervorhebung
: Aktiviert die highlight.js-[Syntaxhervorhebung](Syntax_Highlighting.html) für Codeblöcke.

Syntax-Design
: Das Design, das für syntaxhervorgehobene Codeblöcke verwendet wird. Verfügbar, wenn **Syntaxhervorhebung** aktiviert ist.

Nur wenn Sprache angegeben ist
: Die Syntaxhervorhebung wird nur auf abgegrenzte Codeblöcke mit angegebener Sprache angewendet.

Zeilennummern in Codeblöcken anzeigen
: Ist die Syntaxhervorhebung aktiviert, erhalten hervorgehobene Blöcke Zeilennummern (mit Überschreibungen `linenums` / `nolinenums` je Block).

MathJax
: Lädt [MathJax](MathJax.html) zur Darstellung von MathML-Gleichungen.

MathJax-Quelle
: Wählen Sie **Lokal** (mitgeliefert) oder **CDN**. Verfügbar, wenn **MathJax** aktiviert ist.

KaTeX
: Lädt [KaTeX](MathJax.html#katex) als Alternative zu MathJax. Es kann nur eines von beiden ausgewählt werden.

Gleichungen nummerieren
: Sofern zutreffend, ergänzt Marked gerenderte Gleichungen um Formelnummern.

Zahlengleichungen auf
: Wählen Sie **Links** oder **Rechts** für die Nummerierung. Verfügbar, wenn **Gleichungen nummerieren** aktiviert ist.

Nur AMS
: Bei Verwendung von MathJax nur AMS-Gleichungen nummerieren. Verfügbar, wenn **Gleichungen nummerieren** aktiviert ist.

Erweiterte MathJax-Konfiguration (JSON)
: Klicken Sie auf **Erweiterte Konfiguration**, um ein Blatt für eine eigene MathJax-Konfiguration zu öffnen. Siehe [MathJax](MathJax.html).

Schwenk- und Zoom-Diagramme
: Sind Mermaid-Diagramme vorhanden, aktiviert dies das Zoomen mit {% kbd cmd %}-Scrollen und das Verschieben durch Klicken und Ziehen.

Eingebettetes SVG rendern
: Zeichnet ```svg-Codeblöcke als Grafiken. Schalten Sie dies aus, um den SVG-Quelltext anzuzeigen.

### Layout und Typografie [layout-and-typography]

Wörtliche (Code-)Blöcke als Poesie stilisieren
: Ist dies aktiviert, wird per Tab eingerückter, abgegrenzter oder eingebundener Code als Poesie statt als Codeblock dargestellt (ohne Syntaxhervorhebung und mit je nach Stil besonderer Formatierung).

Stilen erlauben, Text innerhalb von Codeblöcken einzuschließen
: Ist dies aktiviert, dürfen Stile innerhalb von `pre>code`-Blöcken Umbrüche erzeugen. Ist es deaktiviert, wird bei horizontalem Überlauf immer gescrollt.

Code immer umbrechen
: Erzwingt den Umbruch von Codeblöcken unabhängig von den Stileinstellungen (überschreibt das Umbruchverhalten des Stils).

Erkennen und formatieren Sie RTL-Text
: Erkennt die Sprache jedes Elements und stellt die Textrichtung bei Bedarf auf rechts nach links (RTL).

Gliederung für Erweiterungen aktivieren
: Aktiviert den Gliederungsmodus automatisch für Dateien mit den aufgeführten Erweiterungen.

APA-Stil verwenden
: Verwendet APA-Gliederungen statt des standardmäßigen Dezimalformats.

Fußnotenmarkierungen mit eckigen Klammern umgeben
: Ist dies aktiviert, wird die Standard-MultiMarkdown-Formatierung für Fußnotenmarkierungen ([1]) verwendet. Deaktivieren, um die eckigen Klammern zu entfernen.

Typografisch korrekte Anführungszeichen und Zeichensetzung generieren
: Verwendet SmartyPants für typografische Anführungszeichen, die Umwandlung von Auslassungspunkten und weitere Typografie-Funktionen (MultiMarkdown).

Verhindern Sie Hurenkinder in Überschriften und Absätzen
: Erzwingt ein geschütztes Leerzeichen zwischen den letzten beiden Wörtern von Überschriften und Absätzen, damit einzelne Wörter nicht in eine neue Zeile umbrechen.

Automatische Silbentrennung in Absätzen
: Erlaubt die automatische Silbentrennung von Wörtern.

Textbreite in der Vorschau begrenzen auf
: Legt eine maximale Breite für den Textbereich der Vorschau fest.

Maximale Textbreite (Pixel)
: Die Breite des Vorschautextes in Pixeln, wenn **Textbreite in der Vorschau begrenzen auf** aktiviert ist.
