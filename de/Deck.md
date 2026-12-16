<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Deck verwandelt ein Markdown-Dokument in der Vorschau in Folien. Umbrüche, Sprechernotizen und Aufbauschritte verwenden dieselbe Syntax wie Deckset und Pandoc. Marked führt weiterhin den aktuellen Prozessor des Dokuments aus, auch einen benutzerdefinierten Prozessor. Das Deck-Thema gehört zum Modus. Es steht nicht im Stilmenü, und der Stil des Dokuments kehrt zurück, sobald Sie den Modus verlassen.

## Deck aufrufen [entering-deck]

Wählen Sie {% appmenu Vorschau, Deck %}. Beginnt eine Datei mit `deck: true` und hat das Dokument keine gespeicherte Auswahl, wird es in Deck geöffnet. Eine Auswahl, die Sie bereits für das Dokument getroffen haben, hat Vorrang vor der Datei. `deck: false` hält Deck nur dann ausgeschaltet, wenn keine gespeicherte Auswahl vorhanden ist.

Marked merkt sich für jedes Dokument, ob Deck eingeschaltet war, auf welcher Folie Sie waren und ob Sie [Zur Bearbeitung scrollen](#deck-scroll-to-edit) für das Deck aktiviert haben. Die Folie wird anhand der Zeile gespeichert, in der sie beginnt. Wenn Sie Marked während Present beenden, öffnet sich beim nächsten Start die Probeansicht, nicht Present.

Deck ist für eine HTML-Vorschau nicht verfügbar. Kann das Deck-Thema nicht geladen werden, bleibt Deck ausgeschaltet, und die Statusleiste meldet, dass das Deck-Thema nicht geladen werden konnte.

Wählen Sie erneut **Deck** oder klicken Sie in der Leiste auf **Exit**, um den Modus zu verlassen. Läuft gerade Present, wird es zuerst beendet. Beim Verlassen wird der Stil des Dokuments wiederhergestellt und das Stilmenü wieder aktiviert.

## Probeansicht [rehearsal]

Die Vorschau zeigt eine Folie in einem 16:9-Rahmen oder in 4:3, wenn die Datei `ratio: 4:3` angibt. Der Rahmen wird mit Letterbox-Rändern auf einer dunklen Bühne dargestellt und passend skaliert. Eine Leiste am unteren Rand zeigt **Deck**, die Folienanzahl (`3 / 12`), Pfeile für vorherige und nächste Folie, eine Übersichtsschaltfläche, die Menüs für Thema und Erscheinungsbild, eine Wiedergabetaste für **Present** und **Exit**. Bewegen Sie den Mauszeiger über eine Schaltfläche, um ihren Namen zu sehen. Die Sprechernotizen der aktuellen Folie stehen in dieser Leiste und lassen sich scrollen. Ist die Folie höher als der Rahmen, zeigt die Leiste **Overflow** an. Die Publikumsansicht zeigt das nicht.

Das Stilmenü ist abgeblendet, solange Deck eingeschaltet ist, und Stiländerungen werden ignoriert. Der gespeicherte Stil Ihres Dokuments bleibt unverändert.

Wenn die Vorschau den Fokus hat:

- {% kbd right %}, {% kbd down %}, {% kbd space %} oder {% kbd pgdn %}: nächster Schritt, danach die nächste Folie.
- {% kbd left %}, {% kbd up %} oder {% kbd pgup %}: vorheriger Schritt. Vom ersten Schritt einer Folie aus zeigt das die vorherige Folie vollständig aufgebaut.
- {% kbd cmd left %} oder {% kbd home %}: erste Folie.
- {% kbd cmd right %} oder {% kbd end %}: letzte Folie, vollständig aufgebaut.
- {% kbd o %}: die [Folienübersicht](#overview) öffnen. {% kbd o %} oder {% kbd esc %} schließt sie wieder.
- {% kbd e %} und {% kbd shift E %}: nächste und vorherige Folie mit einer Änderung, wenn [Zur Bearbeitung scrollen](#deck-scroll-to-edit) für das Deck aktiviert ist.
- {% kbd esc %} verlässt Deck nicht.

Diese Tasten behalten ihre übliche Bedeutung, während Sie im Quelltext-Editor oder in einem anderen Textfeld tippen.

Ist [CriticMarkup](CriticMarkup.html) aktiviert, zeigt Deck die gesamte Zeit über, in der der Modus aktiv ist, den akzeptierten Text. Beim Verlassen wird die zuvor verwendete Ansicht wiederhergestellt. Diese vorübergehende Auswahl wird nicht als Ihre CriticMarkup-Einstellung gespeichert.

Ein Sichern während der Probeansicht baut das Deck neu auf und bleibt auf der Folie, die die gespeicherte Zeile enthält.

### Folienübersicht [overview]

Drücken Sie {% kbd o %} oder klicken Sie in der Leiste auf die Übersichtsschaltfläche, um alle Folien als Kacheln zu sehen, im aktuellen Thema und Erscheinungsbild. Bei der aktuellen Folie ist die Nummer hervorgehoben. Mit den Pfeiltasten bewegen Sie die Umrandung, {% kbd home %} und {% kbd end %} springen zur ersten und letzten Kachel, und {% kbd return %} oder {% kbd space %} wechselt zur umrandeten Folie. Sie können auch auf eine Kachel klicken. Drücken Sie {% kbd o %} oder {% kbd esc %} oder klicken Sie außerhalb der Kacheln, um die Übersicht zu schließen, ohne die Folie zu wechseln.

Beginnen mindestens zwei Folien mit einer Überschrift der Ebene 1 (`# Title`), gruppiert die Übersicht die Kacheln in Abschnitte. Jeder Abschnitt hat eine Kopfzeile mit dem Überschriftentext und der Folienanzahl und beginnt in einer neuen Zeile. Folien vor der ersten `# `-Folie stehen oben in einer unbeschrifteten Gruppe. Klicken Sie auf eine Kopfzeile, um zur ersten Folie dieses Abschnitts zu springen. Mit {% kbd [ %} oder {% kbd ] %} bewegen Sie die Umrandung zum vorherigen oder nächsten Abschnitt, und die Pfeiltasten nach oben und unten laufen im benachbarten Abschnitt weiter. Für sinnvolle Abschnitte verwenden Sie eine `#`-Überschrift auf der Folie, die jeden Teil Ihres Vortrags einleitet, und `##` oder kleiner auf den Folien darin. Ein Deck, das `#` auf jeder Folie verwendet, erhält für jede Folie eine Kopfzeile.

Die Übersicht funktioniert in der Probeansicht und in der Referentenansicht, die eine eigene Übersichtsschaltfläche hat. In der Referentenansicht bewegt die Wahl einer Folie auch den Publikumsbildschirm. Der Publikumsbildschirm zeigt die Übersicht nie an.

### Zur Bearbeitung scrollen in einem Deck [deck-scroll-to-edit]

Wählen Sie bei eingeschaltetem Deck **Zur Bearbeitung scrollen** im Kontextmenü der Vorschau oder in der Menüleiste, um es für das Deck zu aktivieren. Nach jedem Sichern springt das Deck dann zur Folie mit der ersten Änderung, oder mit der letzten Änderung, wenn die Einstellungen die Reihenfolge der Differenzen umkehren. Drücken Sie {% kbd e %}, um zur nächsten Folie mit einer Änderung zu gehen, und {% kbd shift E %}, um zurückzugehen. Beide Tasten springen an den Enden an die gegenüberliegende Seite. Die Folie, auf der Sie landen, wird vollständig aufgebaut gezeigt.

Das Deck verwendet dieselben Änderungsmarkierungen wie die normale Vorschau. Aktivieren Sie **Alle Diff-Marker anzeigen** unter {% prefspane Preview %}, damit jede geänderte Folie eine Markierung und damit einen Halt für {% kbd e %} erhält. Diese Auswahl ist unabhängig von Zur Bearbeitung scrollen für die normale Vorschau und standardmäßig ausgeschaltet. Sie wird mit dem Dokument gespeichert und ist daher beim erneuten Öffnen der Datei weiterhin aktiv. Änderungsmarkierungen werden nie auf einer Folie gezeichnet. In Present springt das Deck nicht, und {% kbd e %} bewirkt nichts.

## Present [present]

**Present** ist die Wiedergabetaste in der Leiste und steht im Menü „Vorschau“ als **Present Deck**. Der Menüeintrag ist nur verfügbar, solange Deck eingeschaltet ist.

Bei zwei oder mehr Bildschirmen sieht das Publikum den Rahmen auf dem anderen Bildschirm, ohne Notizen und ohne Leiste. Ihr Dokumentfenster bleibt, wo es ist, und zeigt die Notizen, die nächste Folie, einen Timer und die Folienanzahl. Auf der letzten Folie steht im Bereich der nächsten Folie **End**. Der Timer startet, wenn Present beginnt. Klicken Sie auf den Timer, um ihn zurückzusetzen. Klicken Sie auf den Publikumsrahmen oder auf die Miniatur der nächsten Folie, um weiterzuschalten. Ein Klick auf die Notizen schaltet nicht weiter.

Bei einem Bildschirm füllt das Dokumentfenster den Bildschirm mit dem Publikumsrahmen. Notizen, Leiste und Timer werden ausgeblendet. {% kbd esc %} beendet Present und kehrt zur Probeansicht zurück. Deck wird dabei nicht verlassen. {% kbd esc %} bewirkt nichts, solange ein Textfeld den Fokus hat.

Wird der Publikumsbildschirm getrennt, schließt sich das Publikumsfenster, und die Präsentation läuft auf dem verbleibenden Bildschirm weiter.

Ein Sichern während Present ändert nichts an dem, was das Publikum sieht. Die Referentenansicht zeigt **Updated**, sobald eine neue Version bereitsteht. Übernehmen Sie sie, um beide Ansichten neu aufzubauen und auf der Folie zu bleiben, die die gespeicherte Zeile enthält. Beim Verlassen von Present wird ein ausstehender Neuaufbau angewendet, während Sie zur Probeansicht zurückkehren.

## Themen und Erscheinungsbild [themes]

Deck hat sechs Themen: **Standard**, **League**, **Night**, **Solarized**, **Paper** und **Dracula**. Jedes hat ein helles und ein dunkles Erscheinungsbild, die Sie getrennt wählen. **Automatic** folgt Ihrem Mac und wechselt mit ihm, auch während einer Präsentation.

Sie können beides an vier Stellen festlegen, hier von der stärksten zur schwächsten:

1. {% appmenu Vorschau, Deck Theme %} und {% appmenu Vorschau, Deck Appearance %} oder die beiden Einblendmenüs in der Leiste während der Probeansicht. Marked merkt sich die Auswahl für dieses Dokument. Wählen Sie **Document Default**, um sie zu löschen.
2. `theme:` und `appearance:` in der Datei.
3. **Default deck theme** und **Default deck appearance** unter {% prefspane Preview %}.
4. Standard, mit dem Erscheinungsbild, das Ihrem Mac folgt.

Thema und Erscheinungsbild werden jeweils für sich ermittelt. Wenn Sie also ein dunkles Erscheinungsbild wählen, bleibt das Thema aus der Datei unberührt. Die älteren Angaben `theme: light` und `theme: dark` funktionieren weiterhin und bedeuten Standard in diesem Erscheinungsbild. Eine `appearance:`-Zeile in derselben Datei hat Vorrang vor ihnen. Eine Änderung wirkt sofort auf die Vorschau und auf den Publikumsbildschirm und lässt Sie auf derselben Folie.

## Folien schreiben [writing-slides]

Ein Folienumbruch ist eine Zeile, die nur aus `---` besteht, mit einer Leerzeile davor und danach, außerhalb eines abgegrenzten Codeblocks. Ein `---` ohne diese Leerzeilen bleibt eine horizontale Trennlinie. Abgegrenzter Code ist nie ein Umbruch, eine Notiz oder ein Befehl. Ein Dokument ohne Umbrüche ist eine einzige Folie. Eine leere Folie wird verworfen.

Befehle stehen am Anfang der Datei, einer pro Zeile und ohne Leerzeile dazwischen. Eine Leerzeile beendet den Block. Dieselben Schlüssel werden aus dem YAML-Frontmatter gelesen, wenn Marked diesen Block bereits entfernt hat.

| Befehl | Werte |
|---|---|
| `deck` | `true` oder `false` |
| `build-lists` | `true`, `false`, `all` (gleichbedeutend mit `true`) oder `notFirst` |
| `ratio` | `16:9` oder `4:3` |
| `theme` | `standard`, `league`, `night`, `solarized`, `paper` oder `dracula` |
| `appearance` | `light`, `dark` oder `auto` |
| `transition` | `none`, `fade`, `push`, `cover`, `zoom`, `star` oder `cube` |

Werte werden ohne Beachtung der Groß- und Kleinschreibung verglichen. Ein unbekannter Wert wird ignoriert. Die Standardwerte sind: Deck aus, sofern es nicht über das Menü eingeschaltet wurde, Listen ohne schrittweisen Aufbau, 16:9, das Thema Standard, ein Erscheinungsbild, das dem System folgt, und kein Übergang. Eine Zeile mit einem anderen Schlüssel beendet den Befehlsblock und bleibt Teil der Folie.

```markdown
deck: true
build-lists: true
ratio: 16:9
theme: league
appearance: dark
transition: fade

# Quarterly review

Ship status, then the ask.

^ Open by thanking the support crew.

---

## Where we are

- Preview is solid
- Export profiles need a pass

^ Pause after the first bullet.
```

Ein Absatz, der mit `^` beginnt, ist eine Sprechernotiz. Das Caret und ein folgendes Leerzeichen werden entfernt. Notizen dürfen an beliebiger Stelle der Folie stehen und erscheinen in dieser Reihenfolge. Sie sind nicht Teil der Folie.

Eine Zeile, die nur aus `. . .` besteht, legt vor dem nächsten Block eine Pause ein. Eine Zeile, die nur aus `[.build-lists: notFirst]` (oder `true`, `false` oder `all`) besteht, legt den Listenaufbau für diese Folie fest. Die letzte solche Zeile auf der Folie gilt, und die Zeile wird nicht angezeigt. Eine Zeile, die mit `[fit]` gefolgt von einem Leerzeichen beginnt, wird auf die Breite der Inhaltsspalte skaliert.

## Folienfarben [slide-colors]

Eine Folie kann eigene Farben festlegen, mit Zeilen, die nur aus einem Befehl in eckigen Klammern bestehen. Die Zeilen werden nicht angezeigt, und die letzte Zeile für einen Schlüssel gilt.

| Zeile | Wirkung |
| --- | --- |
| `[.alt]` | Verwendet die alternative Palette des aktuellen Themas, damit sich die Folie vom Rest des Decks abhebt. Jedes Thema hat eine eigene, jeweils für hell und dunkel. |
| `[.background: #102030]` | Legt den Hintergrund der Folie fest. |
| `[.color: #ffffff]` | Legt die Textfarbe fest. |
| `[.accent: #ff8800]` | Legt die Akzentfarbe fest, die für die Linie unter einem Titel, Aufzählungszeichen, Links und den Zitatbalken verwendet wird. |

Farben sind `#rgb` oder `#rrggbb`. Ein Wert, der keine Farbe ist, wird ignoriert. Legen Sie einen Hintergrund ohne Textfarbe fest, wird der Text weiß oder fast schwarz, je nachdem, was sich besser lesen lässt. Der Akzent wird nie erraten. Eine Folie mit nur einem eigenen Hintergrund behält deshalb den Akzent des Themas, der darauf möglicherweise schlecht lesbar ist. Ausdrückliche Zeilen überschreiben die Alt-Palette: `[.alt]` zusammen mit `[.accent: #00ff00]` ergibt die Alt-Farben mit grünem Akzent.

Die Farben gelten nur für diese Folie, auch für ihre Kachel in der Übersicht und ihre Vorschau im Referentenfenster. Zeilen in einem umzäunten Codeblock bleiben unverändert.

## Übergänge [transitions]

Ein Übergang animiert den Wechsel von einer Folie zur nächsten. Legen Sie mit `transition:` im Befehlsblock oder im Frontmatter einen Übergang für das gesamte Deck fest und überschreiben Sie ihn für eine einzelne Folie mit einer Zeile, die nur aus `[.transition: push]` besteht. Die Zeile wird nicht angezeigt, und die letzte auf der Folie gilt. `[.transition: none]` schaltet Übergänge für diese Folie aus.

| Name | Bewegung |
|---|---|
| `fade` | Die alte Folie blendet aus und gibt die neue frei. |
| `push` | Die neue Folie schiebt die alte nach links hinaus. |
| `cover` | Die neue Folie schiebt sich über die alte. |
| `zoom` | Die alte Folie wächst und blendet aus, während sich die neue einfindet. |
| `star` | Eine Sternblende. Die neue Folie öffnet sich durch einen wachsenden fünfzackigen Stern. Beim Zurückgehen schließt sich der Stern über der Folie, die Sie verlassen. Ein Scherz, aber er funktioniert. |
| `cube` | Die Folie dreht sich zur nächsten wie eine Würfelseite. Der Rahmen zoomt etwas heraus, damit die Drehung Platz hat, und dann wieder heran. |

Der Übergang einer Folie ist der, der beim Erreichen dieser Folie verwendet wird. Beim Zurückgehen wird die Bewegung rückwärts abgespielt, mit dem Übergang der Folie, die Sie verlassen. Jeder dauert etwa 0,4 Sekunden. Listenaufbau und Pausen werden nicht animiert, ebenso wenig das Aufrufen von Deck, ein Neuaufbau nach dem Sichern oder der Sprung zu einer Zeile. Während Present animieren beide Bildschirme. Ist in den Systemeinstellungen „Bewegung reduzieren“ eingeschaltet, wechseln die Folien sofort.

## Layout [layout]

Titelähnliche Folien werden zentriert: eine Überschrift oder eine Überschrift mit einem Absatz von höchstens 240 Zeichen, ein einzelnes Blockzitat oder ein einzelnes Bild. Jede andere Folie ist oben ausgerichtet, mit linksbündigen Listen, Code und Tabellen.

Bilder und Videos bleiben innerhalb der Folie. Ein einzelnes Bild oder ein einzelner Clip füllt den Bildausschnitt ohne Beschnitt, und ein Medium unter einer Überschrift oder neben einer Textzeile nimmt den verbleibenden Platz ein. Verwenden Sie für ein Bild ein Markdown-Bildtag. Ein Video funktioniert genauso: Handelt es sich bei der Datei um einen bekannten Videotyp (`mp4`, `m4v`, `mov`, `webm` oder `ogv`), wird `![](clip.mp4)` in Deck zu einem Videoplayer, und Ihr Markdown bleibt unverändert. Auch ein HTML-`<video>`-Tag funktioniert. Ein Video ist ein Aufbauschritt. Mit dem ersten Vorwärtsschritt starten Sie die Wiedergabe, und der nächste Vorwärtsschritt hält das Video an und geht weiter, sodass Sie nie auf den Player klicken müssen. Wenn Sie zurückgehen, wird der Clip zurückgespult, und ein Clip stoppt auch, wenn Sie die Folie verlassen. In der Moderatoransicht wird der Clip stummgeschaltet abgespielt, und im Bereich für die nächste Folie steht „Video abspielen“, bevor die Wiedergabe beginnt. Legen Sie die Dateien in einem Ordner neben dem Dokument ab, und verlinken Sie sie mit relativen Pfaden.

Ist der Listenaufbau eingeschaltet, erscheinen die Einträge in der Reihenfolge der Quelle. `notFirst` lässt den ersten Eintrag sichtbar und baut die übrigen auf. Eine `. . .`-Pause ist ein eigener Schritt, und eine Liste nach dieser Pause wird weiterhin Eintrag für Eintrag aufgebaut.

## Andere Modi [other-modes]

Beim Starten von Deck werden Buchmodus, Teleprompter, Lesemodus und Speed Read ausgeschaltet. Wenn Sie einen dieser Modi einschalten, wird zuvor Deck verlassen.
