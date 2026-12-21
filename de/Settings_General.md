# <%= @title %>

Optionen unter {% prefspane General %}:

![Einstellungen: Allgemein][1]

[1]: images/screenshots/preferences-General.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Statusleiste [status-bar]

Stilauswahl anzeigen
: Zeigt die Stilauswahl in der unteren Leiste des Vorschaufensters an.

Wortanzahl anzeigen
: Zeigt die Wortanzahl (und die Statistik-Schaltfläche) in der unteren Leiste des Vorschaufensters an.

Stattdessen Zeichenanzahl anzeigen
: Der Zähler in der Statusleiste zeigt Zeichen statt Wörter an. Diese Option ist verfügbar, wenn **Wortanzahl anzeigen** aktiviert ist.

Die Anzahl der Wörter schließt Folgendes aus
: Bei der Berechnung der Wortanzahl lässt sich jede beliebige Kombination aus Folgendem ignorieren:

- **Fußnoten/Zitate**
- **Blockzitate**
- **Eingerückte Codeblöcke** (mit Backticks abgegrenzte Codeblöcke werden immer ausgeschlossen)
- **Bildunterschriften**

### Verknüpfungen [shortcuts]

Klicken Sie auf das Kurzbefehl-Feld, um eine Tastenkombination aufzuzeichnen, die eine Aktion auslöst:

Marked aktivieren
: Wechselt zu Marked, wenn diese Tastenkombination in einer beliebigen Anwendung gedrückt wird.

Erstes Fenster öffnen
: Holt das vorderste (zuletzt aktive) Marked-Vorschaufenster in den Vordergrund, ohne die aktuelle Anwendung zu verlassen.

Aktionspalette öffnen
: Öffnet die Befehlspalette der [Schnellaktionen](Quick_Actions.html), während Marked aktiv ist. Dieser Kurzbefehl gilt für {% appmenu Ablage, Schnellaktionen… %} und funktioniert nur innerhalb von Marked (nicht aus anderen Anwendungen).

Warnungen zurücksetzen
: Stellt alle Warndialoge wieder her, die Sie zuvor ausgeblendet haben, sodass sie erneut erscheinen können.

### Fenster [window]

Offene Dokumente beim Start von Marked wiederherstellen
: Ist dies aktiviert, öffnet Marked die Dokumente erneut, die beim letzten Beenden geöffnet waren. Deaktivieren Sie die Option, um ohne Fenster zu starten. Diese Einstellung gilt nur für Marked und ist unabhängig von der Dock-Option **Fenster beim Beenden einer App schließen**.

Den Fokus wieder auf die vorherige App richten
: Führt eine Aktion beim Anheben oder Nach-vorne-holen dazu, dass Marked in den Vordergrund tritt, wird der Tastaturfokus bei aktivierter Option an die App zurückgegeben, die vor der Aktualisierung vorne war (etwa Ihr Texteditor). Ist die Option deaktiviert, nimmt Marked diese Fokusübergabe nie vor. Tritt Marked nicht in den Vordergrund, hat die Option keine Wirkung.

Aktualisiertes Dokument nach vorne bringen
: Wird eine Vorschau aktualisiert, wird ihr Tab ausgewählt oder ihr Fenster nach vorne geholt – **aber nur innerhalb von Marked**. Ist eine andere Anwendung im Vordergrund (z. B. Ihr Texteditor), bleibt Marked im Hintergrund; der richtige Tab ist ausgewählt, sodass er bereitsteht, wenn Sie zu Marked zurückwechseln. Um die Vorschau über alle Anwendungen zu heben, ohne Marked zu aktivieren, verwenden Sie stattdessen **Fenster bei Aktualisierung öffnen**.

Fenster bei Aktualisierung öffnen
: Wird in einer überwachten Datei eine Änderung erkannt, hebt sich das Vorschaufenster dieses Dokuments über die anderen Fenster auf Ihrem Schreibtisch, ohne Marked zu aktivieren.

Im Hintergrund durchscheinend
: Blendet das Fenster ab, wenn es nicht fokussiert ist. Stellen Sie die Deckkraft mit dem Schieberegler **Fensterdeckkraft** ein.

Speicherintensive Funktionen bei großen Dokumenten deaktivieren
: Deaktiviert bei Dokumenten über 100 KB einige prozessorintensive Funktionen wie einklappbare Überschriften.

Neue Dokumente öffnen in
: Wählen Sie **Separate Fenster**, **Systemeinstellung folgen** (die macOS-Einstellung für Tabs) oder **Tab im aktuellen Fenster**. Bei Tabs navigieren Sie mit {% kbd cmd shift [/] %} und dem [Schnell-öffnen-Bedienfeld](Quick_Open.html).

⌘1–⌘9 zur Stilauswahl verwenden
: Standardmäßig aktiviert, sodass {% kbd cmd 1 %} bis {% kbd cmd 9 %} Stile auswählen. Deaktivieren Sie die Option, um stattdessen mit {% kbd cmd 1 %} bis {% kbd cmd 8 %} zum jeweiligen Tab (und mit {% kbd cmd 9 %} zum letzten Tab) zu wechseln. Die Stil-Kurzbefehle beginnen dann bei {% kbd opt cmd 1 %}. Siehe [⌘1–⌘9 für Tabs verwenden](Style_Manager.html#cmd-number-tabs).

Aus dem Finder geöffnete Dateien
: Legen Sie fest, was passiert, wenn Sie eine einzelne Markdown-Datei über den Finder, das Dock oder „Öffnen mit“ öffnen. **Wie „Neue Dokumente öffnen in“** (Standard) öffnet sie wie oben beschrieben in einem neuen Fenster oder Tab. **Vorderstes Dokument ersetzen** tauscht die Datei stattdessen in das vorderste Marked-Fenster ein, sodass sich beim Durchsehen vieler Dateien aus dem Finder keine Fenster oder Tabs ansammeln. Die neu geöffnete Datei erscheint trotzdem im Menü „Verlauf“, und Sie können mit {% kbd cmd [ %} zurückgehen. Das gleichzeitige Öffnen mehrerer Dateien, das Öffnen einer bereits geöffneten Datei und das Öffnen von Dateien innerhalb von Marked (z. B. mit [Schnell öffnen](Quick_Open.html)) verhalten sich wie gewohnt. Siehe auch [Dateien eines Ordners durchblättern](Document_Navigation.html#browsing-a-folder-of-files).
