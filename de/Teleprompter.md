# <%= @title %>

Teleprompter ist ein Vorschaumodus, in dem Sie ein Dokument laut vorlesen. Er lädt einen eingebauten Stil mit großer Schrift, hebt die aktuelle Zeile mit einem helleren Band in der Bildschirmmitte hervor und blendet Bedienelemente für die Wiedergabe über der Vorschau ein. Der Stil gehört zum Modus. Er erscheint nicht im Stil-Menü, und ein eigener Stil, den Sie unter demselben Namen installiert haben, bleibt unberührt.

## Teleprompter starten [entering-teleprompter]

Wählen Sie {% appmenu Vorschau, Teleprompter %}, oder klicken Sie mit der rechten Maustaste in die Vorschau und wählen Sie **Teleprompter**. Marked wechselt zum Teleprompter-Stil und blendet die Steuerleiste ein. Die Vorschau bleibt angehalten an der Stelle, an der Sie gerade lesen. Erst Wiedergabe oder Stimme folgen setzt den Text in Bewegung. Beim Starten springt die Vorschau nicht an den Anfang, und Marked wechselt nicht in den Vollbildmodus.

Zum Beenden wählen Sie Teleprompter erneut, klicken in der Steuerleiste auf das **X** oder drücken {% kbd esc %}. Tippen Sie gerade in einem Textfeld, wirkt {% kbd esc %} nur auf dieses Feld. Nach dem Beenden stellt Marked den Stil wieder her, den Sie vorher verwendet haben. Wenn Sie Marked beenden, startet es beim nächsten Mal nicht im Teleprompter.

Teleprompter braucht eine Vorschau, die vertikal scrollt. Für HTML-Dokumente und horizontale Layouts steht er nicht zur Verfügung.

## Steuerung [controls]

Die Steuerleiste bleibt über der Vorschau sichtbar, auch wenn die Symbolleiste des Fensters ausgeblendet ist.

- **Wiedergabe / Pause** startet alles, was gerade aktiv ist, oder hält es an: den Bildlauf, Stimme folgen und eine laufende Aufnahme. {% kbd space %} macht dasselbe. Halten Sie die Taste gedrückt, schaltet sie nicht ständig hin und her. Wiedergabe setzt fort, was vor der Pause lief. Lief vorher nichts, startet Wiedergabe den Bildlauf.
- **Zurückspulen** hält Bildlauf, Stimme folgen und eine Aufnahme an und springt an den Anfang. Die Aufnahme bleibt pausiert, sodass Sie den Durchgang von vorn beginnen können. Der Teleprompter bleibt aktiv.
- **Aufnehmen** zeichnet Ihre Stimme als M4A-Datei auf. Siehe [Aufnahme](#recording).
- **Stimme folgen** scrollt mit, während Sie lesen. Siehe [Stimme folgen](#follow-voice).
- **−** und **+** machen den Bildlauf langsamer oder schneller. Die Leiste zeigt die Geschwindigkeit in Wörtern pro Minute und eine Stoppuhr. Solange eine Aufnahme läuft, misst die Uhr die Aufnahme, sonst den Bildlauf und Stimme folgen. Wenn Sie nicht aufnehmen, setzt Zurückspulen die Uhr auf null. Die Tasten für [Autoscroll](Autoscroll.html) ändern dieselbe Geschwindigkeit.
- **X** beendet den Teleprompter.

## Stimme folgen [follow-voice]

Mit Stimme folgen scrollt die Vorschau im Tempo Ihres Vorlesens. Die Funktion sitzt in der Steuerleiste des Teleprompters. Klicken Sie auf das Mikrofon. Es leuchtet rot, solange Marked zuhört. Lesen Sie schneller, zieht die Vorschau mit. Werden Sie langsamer, verhaspeln Sie sich oder hören Sie auf, wartet sie.

Wiedergabe und Stimme folgen laufen nicht gleichzeitig: Wenn Sie das eine starten, endet das andere. Ein zweiter Klick auf das Mikrofon beendet das Zuhören, eine laufende Aufnahme geht dabei weiter. {% kbd space %} hält Bildlauf, Stimme folgen und Aufnahme gemeinsam an.

Beim ersten Mal fragt macOS nach dem Zugriff auf Spracherkennung und Mikrofon. Die Spracherkennung läuft ausschließlich auf diesem Mac. Ist die Erkennung auf dem Gerät für die aktuelle Sprache nicht verfügbar oder ist kein Mikrofon angeschlossen, meldet Marked das und lässt Stimme folgen aus.

Zeitgesteuerte Pausen in der Markdown-Quelle gelten nur für den gleichmäßigen Bildlauf. Stimme folgen beachtet sie nicht.

## Aufnahme [recording]

Mit dem Kreis neben Zurückspulen nehmen Sie Ihre Stimme auf, während Sie lesen. Die Datei enthält nur Ton und wird als M4A gesichert.

Bevor die Aufnahme beginnt, öffnet **Aufnehmen** ein Fenster mit Einstellungen:

- **Mikrofon**: der Systemstandard oder ein Mikrofon Ihrer Wahl.
- **Starten mit**: Automatisch scrollen, Stimme folgen oder **Sonst nichts**. Bei **Sonst nichts** wartet die Aufnahme, bis Sie Wiedergabe drücken oder Stimme folgen einschalten.
- **Countdown**: keiner, 3, 5 oder 10 Sekunden. Der Countdown läuft in der Vorschau ab, danach beginnt die Aufnahme.
- **Aufnahme sichern**: Marked fragt beim Beenden, wo die Datei gespeichert werden soll, oder sichert sie in einem Ordner, den Sie festlegen.
- **Aufnahme am Ende des Skripts beenden** beendet die Aufnahme, sobald Bildlauf oder Stimme folgen das Ende erreichen. Die Option ist eingeschaltet, solange Sie sie nicht ausschalten.

Während Ton aufgezeichnet wird, zeigt die Taste ein rotes Quadrat, in der Pause einen blassroten Kreis. Wiedergabe oder {% kbd space %} hält Bildlauf, Stimme folgen und Aufnahme gemeinsam an und setzt sie gemeinsam fort. Schalten Sie nur Stimme folgen aus, läuft die Aufnahme weiter. Zurückspulen pausiert die Aufnahme und springt an den Anfang. So können Sie die Stelle noch einmal lesen, ohne die bisherige Aufnahme zu verwerfen.

Um die Aufnahme zu beenden, klicken Sie erneut auf die Aufnahmetaste. Haben Sie **Beim Beenden fragen** gewählt, legen Sie jetzt fest, wo die M4A-Datei gespeichert wird. Brechen Sie diesen Dialog ab, behält Marked die Datei trotzdem und zeigt sie im Finder. Eine Aufnahme ohne Ton verwirft Marked und meldet, dass nichts aufgenommen wurde.

Solange eine Aufnahme läuft, misst die Stoppuhr die Aufnahme. Sie zählt nur, während tatsächlich Ton aufgezeichnet wird, und Zurückspulen setzt sie nicht auf null. Ohne Aufnahme misst die Uhr Bildlauf und Stimme folgen, und Zurückspulen setzt sie auf null.

Bei der ersten Aufnahme fragt macOS nach dem Zugriff auf das Mikrofon. Für die Aufnahme braucht Marked keine Spracherkennung, die ist nur für Stimme folgen nötig.

## Stil und andere Modi [style-and-other-modes]

Solange der Teleprompter aktiv ist, ist das Stil-Menü abgeblendet, und Stilwechsel haben keine Wirkung. Der gespeicherte Stil Ihres Dokuments ändert sich nicht, Exporte verwenden ihn nach dem Beenden wieder. Drucken Sie bei aktivem Teleprompter, verwendet der Ausdruck den Teleprompter-Stil, weil das die Vorschau auf dem Bildschirm ist. Soll der Ausdruck den gewohnten Stil haben, beenden Sie den Modus vorher.

Wenn Sie den Teleprompter starten, schaltet Marked Buchmodus, Lesemodus, Schnelllesen und Deck aus. Umgekehrt beendet das Einschalten eines dieser Modi den Teleprompter.

Ist [CriticMarkup](CriticMarkup.html) aktiviert, zeigt der Teleprompter die bearbeitete Fassung und blendet die Leiste mit Markup, Original und Bearbeitet aus. Nach dem Beenden stellt Marked die vorherige Ansicht wieder her. Diese vorübergehende Umstellung speichert Marked nicht als CriticMarkup-Einstellung.

## Pausen im Skript [pauses-in-the-script]

Zeitgesteuerte Pausen in der Markdown-Quelle funktionieren auch im Teleprompter. Erreicht eine solche Stelle die Bildschirmmitte, hält der Bildlauf für die angegebene Anzahl Sekunden an. Siehe [Autoscroll-Pausen](Special_Syntax.html#pauses).
