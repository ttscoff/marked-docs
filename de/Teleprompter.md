# <%= @title %>

Teleprompter ist ein Vorschaumodus zum lauten Lesen eines Dokuments. Er lädt ein eingebautes Thema mit großer Schrift, hält die aktuelle Zeile in einem helleren Band in der Mitte und legt die Wiedergabe auf die Vorschau. Das Thema gehört zum Modus. Es erscheint nicht im Stilmenü, und ein eigener Stil, den Sie unter demselben Namen installiert haben, bleibt unberührt.

## Teleprompter starten [entering-teleprompter]

Wählen Sie {% appmenu Vorschau, Teleprompter %}, oder klicken Sie mit der rechten Maustaste auf die Vorschau und wählen Sie **Teleprompter**. Marked wechselt zum Teleprompter-Thema und zeigt die Steuerleiste, pausiert an der Stelle, an der Sie bereits gelesen haben. Wiedergabe oder Stimme folgen setzt die Bewegung in Gang. Der Modus springt nicht an den Anfang und geht nicht in den Vollbildmodus.

Wählen Sie Teleprompter erneut, klicken Sie auf das **X** in der Steuerleiste oder drücken Sie {% kbd esc %}, um den Modus zu verlassen. Wenn Sie in einem Textfeld tippen, bleibt {% kbd esc %} bei diesem Feld. Beim Verlassen stellt Marked den Stil wieder her, den Sie verwendet haben. Marked merkt sich Teleprompter nicht, nachdem Sie das Programm beenden.

Teleprompter braucht eine Vorschau, die vertikal scrollt. Für HTML-Dokumente oder horizontale Layouts steht er nicht zur Verfügung.

## Steuerung [controls]

Die Leiste bleibt auf der Vorschau, auch wenn die Fenstersymbolleiste ausgeblendet ist.

- **Wiedergabe / Pause** startet oder hält alles an, was gerade läuft: den Bildlauf, Stimme folgen und eine Aufnahme. {% kbd space %} macht dasselbe. Die Taste gedrückt halten schaltet nicht weiter um. Wiedergabe holt zurück, was vor der Pause lief. Wenn nichts lief, startet Wiedergabe den Bildlauf.
- **Zurückspulen** pausiert Bildlauf, Stimme folgen und eine Aufnahme und springt dann an den Anfang. Die Aufnahme bleibt pausiert, damit Sie von vorn beginnen können. Sie bleiben im Teleprompter.
- **Aufnehmen** nimmt Ihre Stimme als M4A auf. Siehe [Aufnahme](#recording).
- **Stimme folgen** scrollt, während Sie lesen. Siehe [Stimme folgen](#follow-voice).
- **−** und **+** verlangsamen oder beschleunigen den Bildlauf. Die Leiste zeigt die Geschwindigkeit in Wörtern pro Minute und eine Stoppuhr. Solange eine Aufnahme offen ist, folgt die Uhr der Aufnahme. Sonst folgt sie dem Bildlauf und Stimme folgen. Zurückspulen setzt die Uhr auf null, wenn Sie nicht aufnehmen. Die Tasten für [Autoscroll](Autoscroll.html) ändern dieselbe Geschwindigkeit.
- **X** verlässt den Teleprompter.

## Stimme folgen [follow-voice]

Stimme folgen scrollt die Vorschau, während Sie lesen. Die Funktion sitzt in der Teleprompter-Leiste. Klicken Sie auf das Mikrofon, und es wird rot, solange Marked zuhört. Lesen Sie schneller, und die Vorschau hält mit. Werden Sie langsamer, stocken Sie oder hören Sie auf, wartet sie.

Wiedergabe und Stimme folgen laufen nicht gleichzeitig. Das eine starten beendet das andere. Klicken Sie erneut auf das Mikrofon, um das Zuhören zu beenden. Das beendet keine Aufnahme. {% kbd space %} pausiert Bildlauf, Stimme folgen und eine Aufnahme gemeinsam.

Beim ersten Mal fragt macOS nach Spracherkennung und Mikrofon. Die Erkennung bleibt auf diesem Mac. Wenn die Erkennung auf dem Gerät für die aktuelle Sprache nicht verfügbar ist oder kein Mikrofon angeschlossen ist, sagt Marked das und lässt Stimme folgen aus.

Zeitgesteuerte Pausen in der Markdown-Quelle gelten für den gleichmäßigen Bildlauf. Stimme folgen verwendet sie nicht.

## Aufnahme [recording]

Der Kreis neben Zurückspulen nimmt Ihre Stimme auf, während Sie lesen. Die Datei enthält nur Audio und wird als M4A gesichert.

Aufnehmen öffnet die Einstellungen, bevor die Aufnahme beginnt:

- **Mikrofon** ist der Systemstandard oder eines, das Sie wählen.
- **Starten mit** ist Autoscroll, Stimme folgen oder sonst nichts. Sonst nichts wartet, bis Sie Wiedergabe drücken oder Stimme folgen einschalten.
- **Countdown** ist keiner, 3, 5 oder 10 Sekunden. Der Zähler erscheint auf der Vorschau, dann beginnt die Aufnahme.
- **Aufnahme sichern** fragt am Ende, wohin die Datei soll, oder sichert in einen Ordner, den Sie wählen.
- **Aufnahme am Ende des Skripts beenden** schließt die Aufnahme, wenn Bildlauf oder Stimme folgen das Ende erreichen. Die Option ist an, bis Sie sie ausschalten.

Während Audio geschrieben wird, ist die Taste ein rotes Quadrat. Bei Pause wird sie ein matter roter Kreis. Wiedergabe oder {% kbd space %} hält Bildlauf, Stimme folgen und die Aufnahme gemeinsam an und holt sie wieder zurück. Stimme folgen allein auszuschalten lässt die Aufnahme weiterlaufen. Zurückspulen pausiert die Aufnahme und springt an den Anfang, damit Sie erneut lesen können, ohne das Audio zu verwerfen.

Klicken Sie erneut auf die Aufnahmetaste, um zu beenden. Wenn Sie gefragt werden wollten, wählen Sie, wo die M4A gesichert wird. Brechen Sie das ab, behält Marked die Datei und zeigt sie im Finder. Eine Aufnahme ohne Audio wird verworfen, und Marked sagt, dass nichts aufgenommen wurde.

Die Stoppuhr folgt der Aufnahme, solange eine Aufnahme offen ist. Sie läuft nur, während Audio geschrieben wird, und Zurückspulen setzt sie nicht auf null. Wenn Sie nicht aufnehmen, folgt die Uhr dem Bildlauf und Stimme folgen, und Zurückspulen setzt sie auf null.

Beim ersten Aufnehmen fragt macOS nach dem Mikrofon. Die Aufnahme braucht keine Spracherkennung. Die braucht Stimme folgen.

## Stil und andere Modi [style-and-other-modes]

Das Stilmenü ist abgeblendet, solange Teleprompter an ist, und Stilwechsel werden ignoriert. Der gespeicherte Stil Ihres Dokuments bleibt unverändert, sodass der Export nach dem Verlassen wieder diesen Stil verwendet. Drucken bei aktivem Teleprompter verwendet das Teleprompter-Thema, weil das die Vorschau auf dem Bildschirm ist. Verlassen Sie den Modus zuerst, wenn der Ausdruck den gewohnten Stil verwenden soll.

Teleprompter starten schaltet Buchmodus, Lesemodus und Schnelllesen aus. Einen dieser Modi einzuschalten verlässt den Teleprompter.

Wenn [CriticMarkup](CriticMarkup.html) aktiv ist, zeigt Teleprompter die bearbeitete Ansicht und blendet die Leiste für Markup, Original und Bearbeitet aus. Beim Verlassen stellt Marked die Ansicht wieder her, die Sie verwendet haben. Diese vorübergehende Wahl wird nicht als CriticMarkup-Einstellung gesichert.

## Pausen im Skript [pauses-in-the-script]

Sie können weiterhin zeitgesteuerte Pausen in die Markdown-Quelle einfügen. Wenn dieser Punkt die Mitte des Bildschirms erreicht, wartet der Bildlauf die von Ihnen gesetzte Sekundenzahl. Siehe [Autoscroll-Pausen](Special_Syntax.html#pauses).
