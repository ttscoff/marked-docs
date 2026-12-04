# <%= @title %>

Marked enthält eine macOS-**Share-Erweiterung**, die im systemweiten Teilen-Menü erscheint. Damit senden Sie Dateien oder markierten Text an Marked, ohne die App zu wechseln oder URLs manuell zu kopieren.

Die Share-Erweiterung ist **in Marked 3 enthalten**. Sie müssen sie nicht separat laden oder installieren. Sie gehört zu den Builds Direct, Mac App Store, Marked Pro und Setapp.

## Funktionsweise [how-it-works]

Wenn Sie im Teilen-Menü **Marked** wählen, öffnet sich Marked sofort. Ein Zwischenfenster zum Verfassen gibt es nicht.

### Datei teilen [share-a-file]

Wählen Sie im **Finder** (oder einer anderen App, die Dateien teilt) **Teilen → Marked**.

Marked erhält den Dateipfad und öffnet die Datei über denselben URL-Handler `x-marked-3://open`, den Marked auch sonst verwendet. Die Datei öffnet sich in Marked wie ein Dokument, das Sie auf das Dock-Symbol gezogen oder mit {% appmenu Ablage, Öffnen… ({{cmd}}O) %} geöffnet haben.

Unterstützt werden Datei-URLs, lokale Dateien und Web-URLs, sofern die sendende App sie liefert.

### Markierten Text teilen [share-selected-text]

Markieren Sie Text in einer App wie **TextEdit**, **Safari** oder **Mail** und wählen Sie **Teilen → Marked**.

Marked legt den Text in die Zwischenablage und öffnet eine **temporäre Vorschau** über den Handler `x-marked-3://paste`. Das ist dieselbe ungespeicherte Vorschau, die Sie über {% appmenu Ablage, Neu, Zwischenablage-Vorschau ({{shift}}{{cmd}}V) %} erhalten. Sie können sie später mit {% appmenu Ablage, Zwischenablage-Vorschau speichern %} speichern.

Klartext, HTML, RTF und Markdown werden unterstützt, sofern die Quell-App sie liefert.

Details zu den zugrunde liegenden Befehlen finden Sie unter [URL-Handler](URL_Handler.html).

## Teilen-Menü verwenden [using-the-share-menu]

### Aus dem Finder [from-finder]

1. Klicken Sie mit der rechten Maustaste auf eine Markdown- oder Textdatei (oder wählen Sie sie aus und klicken Sie in der Finder-Symbolleiste auf **Teilen**).
2. Wählen Sie im Teilen-Menü **Marked**.

Wird **Marked** nicht angezeigt, lesen Sie weiter unten unter [Share-Erweiterung aktivieren](#enable-the-share-extension).

### Aus einer Textauswahl [from-a-text-selection]

1. Markieren Sie den Text, den Sie in der Vorschau sehen möchten.
2. Öffnen Sie das **Teilen**-Menü der App (Menüleiste, Symbolleiste oder Kontextmenü).
3. Wählen Sie **Marked**.

Marked startet (oder kommt in den Vordergrund) mit einer Vorschau des geteilten Inhalts.

## Share-Erweiterung aktivieren [enable-the-share-extension]

Marked muss in `/Applications` (oder Ihrem üblichen Programme-Ordner) installiert und mindestens einmal gestartet worden sein, bevor macOS die Share-Erweiterung anzeigt.

### Marked in den Systemeinstellungen aktivieren [turn-on-marked-in-system-settings]

1. Öffnen Sie die **Systemeinstellungen**.
2. Gehen Sie zu **Allgemein → Anmeldeobjekte & Erweiterungen** (auf manchen macOS-Versionen heißt es **Datenschutz & Sicherheit → Erweiterungen**).
3. Klicken Sie auf **Erweiterungen** (oder auf **ⓘ** neben Erweiterungen).
4. Wählen Sie **Teilen**.
5. Aktivieren Sie **Marked**.

### Marked zum Teilen-Menü einer App hinzufügen [add-marked-to-an-apps-share-menu]

Auch wenn die Erweiterung systemweit aktiv ist, legt jede App fest, welche Ziele im Teilen-Menü erscheinen:

1. Öffnen Sie eine App mit Teilen-Unterstützung (Finder und TextEdit eignen sich zum Testen).
2. Öffnen Sie das **Teilen**-Menü.
3. Wählen Sie **Erweiterungen bearbeiten…** (auf älteren macOS-Versionen heißt der Eintrag **Mehr…** oder führt zu den Einstellungen für Erweiterungen).
4. Setzen Sie unter **Teilen** das Häkchen bei **Marked**.
5. Ziehen Sie **Marked** optional weiter nach oben, damit es leichter erreichbar ist.

In den meisten Apps wirkt die Änderung sofort im Teilen-Menü.

## Wenn Marked nicht unter Teilen erscheint [if-marked-does-not-appear-in-share]

W> Die Share-Erweiterung ist ab Marked 3.1.9 verfügbar. Stellen Sie sicher, dass Sie mindestens diese Version verwenden.

Gehen Sie diese Schritte der Reihe nach durch:

1. **Marked einmal starten**, nachdem Sie es installiert oder aktualisiert haben. Haben Sie gerade ein Upgrade gemacht, beenden Sie Marked und öffnen Sie es erneut.
2. **Erweiterung prüfen:** Sie muss in den Systemeinstellungen aktiviert sein, wie oben beschrieben.
3. **Teilen-Menü anpassen** in der App, aus der Sie teilen. macOS blendet selten genutzte Ziele aus, bis Sie sie aktivieren.
4. **Auf mehrere Marked-Kopien prüfen.** Sind ein Direct- und ein Mac-App-Store-Build installiert, registriert nur die laufende Kopie ihre Erweiterung. Entfernen oder benennen Sie die andere Kopie um und starten Sie die gewünschte.
5. **Mac neu starten**, wenn die Erweiterung nach einem Update weiter fehlt. macOS speichert die Registrierung von Share-Erweiterungen zwischen und braucht gelegentlich einen Neustart, um sie zu aktualisieren.
6. **Marked neu installieren** nach `/Applications`, wenn Sie einen manuell aus Xcode oder einem Disk-Image kopierten Build testen. Die Share-Erweiterung muss im App-Bundle unter `Marked.app/Contents/PlugIns/` liegen.

## Tipps [tips]

- [nvALT](nvALT.html) hat oben rechts im Editor ein Teilen-Menü. Wählen Sie dort **Marked**, um die aktuelle Notiz aus der Datei zu öffnen.
- Die Share-Erweiterung eignet sich für schnelle Vorschauen von Web-Ausschnitten, E-Mail-Absätzen oder Notizen, ohne vorher eine Datei anzulegen.
- Für ganze Seiten oder komplexe Browser-Auswahlen können die [Browsererweiterungen](Using_the_Browser_Extensions.html) mehr Kontrolle bieten (Abschnittsauswahl, Markdownify URL usw.).
- Geteilte Dateien öffnen sich wie normale Marked-Dokumente mit aktiver Dateiüberwachung. Geteilter Text bleibt eine temporäre Vorschau, bis Sie ihn speichern.
