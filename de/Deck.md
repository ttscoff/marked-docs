# <%= @title %>

Deck macht aus einem Markdown-Dokument in der Vorschau einen Foliensatz. Folienumbrüche, Sprechernotizen und Aufbauschritte schreiben Sie in derselben Syntax wie bei Deckset und Pandoc. Marked verarbeitet das Dokument weiterhin mit dessen aktuellem Prozessor, auch mit einem benutzerdefinierten. Das Deck-Theme gehört zum Modus und steht nicht im Stil-Menü. Verlassen Sie Deck, gilt wieder der Stil des Dokuments.

## Deck aufrufen [entering-deck]

Wählen Sie {% appmenu Vorschau, Deck %}. Beginnt eine Datei mit `deck: true` und haben Sie für dieses Dokument noch nichts gewählt, öffnet es sich in Deck. Haben Sie für das Dokument bereits eine Wahl getroffen, gilt diese und nicht die Angabe in der Datei. `deck: false` hält Deck nur dann aus, wenn für das Dokument noch keine Wahl gespeichert ist.

Marked merkt sich für jedes Dokument, ob Deck eingeschaltet war, auf welcher Folie Sie standen und ob Sie [Zur Bearbeitung scrollen](#deck-scroll-to-edit) für das Deck eingeschaltet haben. Die Folie merkt sich Marked anhand der Zeile, mit der sie beginnt. Beenden Sie Marked während einer Präsentation, öffnet sich das Dokument beim nächsten Start in der Probeansicht.

Für eine HTML-Vorschau steht Deck nicht zur Verfügung. Lässt sich das Deck-Theme nicht laden, bleibt Deck aus, und die Statusleiste meldet, dass das Deck-Theme nicht geladen werden konnte.

Zum Verlassen wählen Sie erneut **Deck** oder klicken in der Leiste auf **Beenden**. Läuft gerade eine Präsentation, endet sie zuerst. Danach gilt wieder der Stil des Dokuments, und das Stil-Menü ist wieder verfügbar.

## Probeansicht [rehearsal]

Die Vorschau zeigt jeweils eine Folie in einem Rahmen im Format 16:9 oder, wenn die Datei `ratio: 4:3` angibt, im Format 4:3. Der Rahmen sitzt mit schwarzen Rändern auf einer dunklen Bühne und wird passend skaliert. Am unteren Rand liegt eine Leiste mit **Deck**, der Foliennummer (`3 / 12`), den Pfeilen **Zurück** und **Weiter**, der Taste [**Übersicht**](#overview), den Menüs **Deck-Theme** und **Deck-Erscheinungsbild**, der Wiedergabetaste **Präsentieren** und **Beenden**. Zeigen Sie mit der Maus auf eine Taste, erscheint ihr Name. In der Leiste stehen auch die Sprechernotizen der aktuellen Folie, die Sie dort scrollen können. Ist eine Folie höher als der Rahmen, zeigt die Leiste **Überlauf** an. Das Publikum sieht diesen Hinweis nicht.

Solange Deck eingeschaltet ist, ist das Stil-Menü abgeblendet, und Stiländerungen haben keine Wirkung. Der für das Dokument gespeicherte Stil bleibt erhalten.

Wenn die Vorschau den Fokus hat:

- {% kbd right %}, {% kbd down %}, {% kbd space %} oder {% kbd pgdn %}: nächster Aufbauschritt, danach die nächste Folie.
- {% kbd left %}, {% kbd up %} oder {% kbd pgup %}: vorheriger Aufbauschritt. Vom ersten Schritt einer Folie aus erscheint die vorherige Folie vollständig aufgebaut.
- {% kbd cmd left %} oder {% kbd home %}: erste Folie.
- {% kbd cmd right %} oder {% kbd end %}: letzte Folie, vollständig aufgebaut.
- {% kbd o %}: [Folienübersicht](#overview) öffnen. Mit {% kbd o %} oder {% kbd esc %} schließen Sie sie wieder.
- {% kbd e %} und {% kbd shift E %}: nächste bzw. vorherige Folie mit einer Änderung, wenn [Zur Bearbeitung scrollen](#deck-scroll-to-edit) für das Deck eingeschaltet ist.
- {% kbd esc %} verlässt Deck nicht.

Tippen Sie gerade im Quelltext-Editor oder in einem anderen Textfeld, haben diese Tasten dort ihre gewohnte Funktion.

Ist [CriticMarkup](CriticMarkup.html) eingeschaltet, zeigt Deck die ganze Zeit über den Text mit allen Änderungen übernommen. Verlassen Sie Deck, kehrt die vorherige Ansicht zurück. Ihre CriticMarkup-Einstellung ändert sich dadurch nicht.

Sichern Sie während der Probeansicht, baut Marked das Deck neu auf und bleibt auf der Folie, die die gemerkte Zeile enthält.

### Folienübersicht [overview]

Drücken Sie {% kbd o %} oder klicken Sie in der Leiste auf [**Übersicht**](#overview). Dann sehen Sie alle Folien als Kacheln, im aktuellen Theme und Erscheinungsbild. Bei der aktuellen Folie ist die Nummer hervorgehoben. Mit den Pfeiltasten bewegen Sie die Umrandung, mit {% kbd home %} und {% kbd end %} springen Sie zur ersten bzw. letzten Kachel, und {% kbd return %} oder {% kbd space %} öffnet die umrandete Folie. Sie können auch auf eine Kachel klicken. Mit {% kbd o %}, {% kbd esc %} oder einem Klick neben die Kacheln schließen Sie die [Übersicht](#overview), ohne die Folie zu wechseln.

Beginnen mindestens zwei Folien mit einer Überschrift der ersten Ebene (`# Title`), gliedert die [Übersicht](#overview) die Kacheln in Abschnitte. Jeder Abschnitt beginnt in einer neuen Reihe und hat eine Kopfzeile mit dem Text der Überschrift und der Zahl seiner Folien. Folien vor der ersten `# `-Folie stehen oben in einer Gruppe ohne Kopfzeile. Ein Klick auf eine Kopfzeile öffnet die erste Folie des Abschnitts. Mit {% kbd [ %} und {% kbd ] %} springt die Umrandung zum vorherigen bzw. nächsten Abschnitt, und die Pfeiltasten nach oben und unten führen über die Abschnittsgrenze hinweg. Damit die Abschnitte etwas taugen, geben Sie der ersten Folie jedes Teils Ihres Vortrags eine `#`-Überschrift und den Folien darin `##` oder kleiner. Steht auf jeder Folie eine `#`-Überschrift, bekommt jede Folie eine eigene Kopfzeile.

Die [Übersicht](#overview) gibt es in der Probeansicht und in der Moderatoransicht, die eine eigene Taste [**Übersicht**](#overview) hat. Wählen Sie dort eine Folie, wechselt auch der Publikumsbildschirm zu ihr. Das Publikum sieht die Übersicht selbst nie.

### Zur Bearbeitung scrollen in einem Deck [deck-scroll-to-edit]

Wählen Sie bei eingeschaltetem Deck **Zur Bearbeitung scrollen** im Kontextmenü der Vorschau oder in der Menüleiste, um die Funktion für das Deck einzuschalten. Nach jedem Sichern springt das Deck dann zur Folie mit der ersten Änderung, oder zur letzten, wenn in den Einstellungen die Diff-Reihenfolge umgekehrt ist. Mit {% kbd e %} gehen Sie zur nächsten Folie mit einer Änderung, mit {% kbd shift E %} zur vorherigen. Am Ende geht es jeweils am anderen Ende weiter. Die Folie, auf der Sie landen, erscheint vollständig aufgebaut.

Das Deck findet Änderungen über dieselben Markierungen wie die normale Vorschau. Schalten Sie unter {% prefspane Preview %} **Alle Diff-Marker anzeigen** ein, bekommt jede geänderte Folie eine Markierung und damit einen Halt für {% kbd e %}. Zur Bearbeitung scrollen im Deck ist unabhängig von derselben Funktion in der normalen Vorschau und zunächst ausgeschaltet. Die Wahl wird mit dem Dokument gespeichert und gilt auch, wenn Sie die Datei später wieder öffnen. Auf den Folien selbst erscheinen keine Änderungsmarkierungen. Während einer Präsentation springt das Deck nicht, und {% kbd e %} hat keine Wirkung.

## Präsentieren [present]

Zum Präsentieren klicken Sie in der Leiste auf die Wiedergabetaste **Präsentieren** oder wählen im Menü „Vorschau“ den Eintrag **Present Deck**. Der Menüeintrag ist nur verfügbar, solange Deck eingeschaltet ist.

Mit zwei oder mehr Bildschirmen sieht das Publikum den Folienrahmen auf dem anderen Bildschirm, ohne Notizen und ohne Leiste. Ihr Dokumentfenster bleibt, wo es ist, und wird zur Moderatoransicht mit den Notizen, der nächsten Folie, einem Timer und der Foliennummer. Auf der letzten Folie steht an der Stelle der nächsten Folie **Ende**. Der Timer läuft ab dem Beginn der Präsentation. Ein Klick auf den Timer setzt ihn zurück. Ein Klick auf den Folienrahmen oder auf die Miniatur der nächsten Folie schaltet weiter, ein Klick auf die Notizen nicht.

Mit nur einem Bildschirm füllt das Dokumentfenster den Bildschirm mit dem Folienrahmen. Notizen, Leiste und Timer sind dann ausgeblendet. {% kbd esc %} beendet die Präsentation und kehrt zur Probeansicht zurück, Deck bleibt eingeschaltet. Hat ein Textfeld den Fokus, wirkt {% kbd esc %} nicht.

Wird der Bildschirm für das Publikum getrennt, schließt sich dessen Fenster, und die Präsentation läuft auf dem verbliebenen Bildschirm weiter.

Sichern Sie während einer Präsentation, ändert sich für das Publikum nichts. Die Moderatoransicht zeigt **Aktualisiert**, sobald eine neue Fassung bereitsteht. Übernehmen Sie sie, baut Marked beide Ansichten neu auf und bleibt auf der Folie, die die gemerkte Zeile enthält. Beenden Sie die Präsentation, wird ein noch ausstehender Neuaufbau beim Wechsel zur Probeansicht nachgeholt.

## Themes und Erscheinungsbild [themes]

Deck bringt sechs Themes mit: **Standard**, **League**, **Nacht**, **Solarized**, **Papier** und **Dracula**. Jedes gibt es hell und dunkel, und Theme und Erscheinungsbild wählen Sie getrennt. **Automatisch** folgt der Einstellung Ihres Mac und wechselt mit ihr, auch während einer Präsentation.

Festlegen können Sie beides an vier Stellen, hier nach Vorrang geordnet:

1. {% appmenu Vorschau, Deck Theme %} und {% appmenu Vorschau, Deck Appearance %} oder die Menüs **Deck-Theme** und **Deck-Erscheinungsbild** in der Leiste der Probeansicht. Marked merkt sich die Wahl für das Dokument. Mit **Dokumentstandard** heben Sie sie wieder auf.
2. `theme:` und `appearance:` in der Datei.
3. **Standard-Deck-Theme** und **Standard-Erscheinungsbild für Deck** unter {% prefspane Preview %}.
4. Das Theme Standard mit dem Erscheinungsbild Ihres Mac.

Theme und Erscheinungsbild werden unabhängig voneinander bestimmt. Wählen Sie ein dunkles Erscheinungsbild, bleibt das Theme aus der Datei also erhalten. Die älteren Angaben `theme: light` und `theme: dark` funktionieren weiterhin und bedeuten das Theme Standard in hell bzw. dunkel. Eine `appearance:`-Zeile in derselben Datei hat Vorrang vor ihnen. Eine Änderung wirkt sofort in der Vorschau und auf dem Publikumsbildschirm, und Sie bleiben auf derselben Folie.

## Folien schreiben [writing-slides]

Ein Folienumbruch ist eine Zeile, die nur `---` enthält und über und unter der eine Leerzeile steht, außerhalb eines abgegrenzten Codeblocks. Ein `---` ohne diese Leerzeilen bleibt eine horizontale Linie. In einem abgegrenzten Codeblock gibt es keine Umbrüche, Notizen oder Befehle. Ein Dokument ohne Umbrüche ist eine einzige Folie. Leere Folien fallen weg.

Befehle stehen am Anfang der Datei, einer pro Zeile und ohne Leerzeilen dazwischen. Eine Leerzeile beendet den Befehlsblock. Hat Marked einen YAML-Frontmatter-Block bereits entfernt, liest Deck dieselben Schlüssel aus diesem Block.

| Befehl | Werte |
|---|---|
| `deck` | `true` oder `false` |
| `build-lists` | `true`, `false`, `all` (gleichbedeutend mit `true`) oder `notFirst` |
| `ratio` | `16:9` oder `4:3` |
| `theme` | `standard`, `league`, `night`, `solarized`, `paper` oder `dracula` |
| `appearance` | `light`, `dark` oder `auto` |
| `transition` | `none`, `fade`, `push`, `cover`, `zoom`, `star` oder `cube` |

Groß- und Kleinschreibung spielt bei den Werten keine Rolle. Unbekannte Werte werden ignoriert. Ohne Angabe gilt: Deck aus, sofern Sie es nicht über das Menü eingeschaltet haben, Listen ohne schrittweisen Aufbau, 16:9, das Theme Standard, ein Erscheinungsbild nach Systemeinstellung und kein Übergang. Eine Zeile mit einem anderen Schlüssel beendet den Befehlsblock und bleibt als Text auf der Folie.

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

Ein Absatz, der mit `^` beginnt, ist eine Sprechernotiz. Das `^` und ein Leerzeichen danach werden entfernt. Notizen können überall auf der Folie stehen und erscheinen in dieser Reihenfolge. Auf der Folie selbst sind sie nicht zu sehen.

Eine Zeile, die nur `. . .` enthält, fügt vor dem nächsten Block eine Pause ein. Eine Zeile, die nur `[.build-lists: notFirst]` enthält (oder `true`, `false` bzw. `all`), legt den Listenaufbau für diese Folie fest. Stehen mehrere solche Zeilen auf einer Folie, gilt die letzte. Die Zeile selbst wird nicht angezeigt. Beginnt eine Zeile mit `[fit]` und einem Leerzeichen, wird sie auf die Breite der Inhaltsspalte skaliert.

## Folienfarben [slide-colors]

Eine Folie kann eigene Farben bekommen, und zwar über Zeilen, die nur einen Befehl in eckigen Klammern enthalten. Diese Zeilen werden nicht angezeigt. Steht derselbe Schlüssel mehrmals da, gilt die letzte Zeile.

| Zeile | Wirkung |
| --- | --- |
| `[.alt]` | Verwendet die alternative Farbpalette des aktuellen Themes, damit sich die Folie vom Rest des Decks abhebt. Jedes Theme hat eine eigene, in hell und dunkel. |
| `[.background: #102030]` | Legt den Hintergrund der Folie fest. |
| `[.color: #ffffff]` | Legt die Textfarbe fest. |
| `[.accent: #ff8800]` | Legt die Akzentfarbe fest. Sie gilt für die Linie unter einem Titel, Aufzählungszeichen, Links und den Balken neben Zitaten. |

Farben geben Sie als `#rgb` oder `#rrggbb` an. Ein Wert, der keine Farbe ist, wird ignoriert. Setzen Sie einen Hintergrund ohne Textfarbe, wird der Text weiß oder fast schwarz, je nachdem, was besser lesbar ist. Die Akzentfarbe errät Marked nie. Eine Folie, die nur einen eigenen Hintergrund hat, behält also die Akzentfarbe des Themes, und die ist darauf unter Umständen schlecht zu lesen. Ausdrücklich gesetzte Farben haben Vorrang vor der alternativen Palette: `[.alt]` zusammen mit `[.accent: #00ff00]` ergibt die alternativen Farben mit grünem Akzent.

Die Farben gelten nur für diese Folie, auch für ihre Kachel in der Übersicht und ihre Vorschau in der Moderatoransicht. Zeilen in einem abgegrenzten Codeblock bleiben unberührt.

## Übergänge [transitions]

Ein Übergang animiert den Wechsel von einer Folie zur nächsten. Für das ganze Deck legen Sie ihn mit `transition:` im Befehlsblock oder im Frontmatter fest. Für eine einzelne Folie überschreiben Sie ihn mit einer Zeile, die nur `[.transition: push]` enthält. Die Zeile wird nicht angezeigt, und stehen mehrere auf einer Folie, gilt die letzte. `[.transition: none]` schaltet den Übergang für diese Folie aus.

| Name | Bewegung |
|---|---|
| `fade` | Die alte Folie wird ausgeblendet und gibt die neue frei. |
| `push` | Die neue Folie schiebt die alte nach links hinaus. |
| `cover` | Die neue Folie schiebt sich über die alte. |
| `zoom` | Die alte Folie wird größer und blendet aus, während die neue an ihren Platz rückt. |
| `star` | Eine Sternblende: Die neue Folie erscheint in einem wachsenden fünfzackigen Stern. Beim Zurückgehen schließt sich der Stern über der Folie, die Sie verlassen. Ein Scherz, aber er funktioniert. |
| `cube` | Die Folie dreht sich wie die Seite eines Würfels zur nächsten. Der Rahmen zoomt dafür kurz heraus, damit die Drehung Platz hat, und danach wieder heran. |

Jede Folie bestimmt den Übergang, mit dem sie erscheint. Gehen Sie zurück, läuft die Bewegung rückwärts ab, und zwar mit dem Übergang der Folie, die Sie verlassen. Ein Übergang dauert etwa 0,4 Sekunden, `cube` etwas länger, weil er heraus- und wieder heranzoomt. Aufbauschritte in Listen und Pausen sind nicht animiert, ebenso wenig das Aufrufen von Deck, ein Neuaufbau nach dem Sichern oder der Sprung zu einer Zeile. Während einer Präsentation laufen die Übergänge auf beiden Bildschirmen. Ist in den Systemeinstellungen „Bewegung reduzieren“ eingeschaltet, wechseln die Folien ohne Animation.

## Layout [layout]

Titelfolien werden zentriert. Als Titelfolie gilt eine Folie mit nur einer Überschrift, mit einer Überschrift und einem Absatz von höchstens 240 Zeichen, mit nur einem Blockzitat oder mit nur einem Bild. Alle anderen Folien sind oben ausgerichtet, Listen, Code und Tabellen linksbündig.

Bilder und Videos bleiben innerhalb der Folie. Steht ein Bild oder ein Clip allein auf der Folie, füllt es den Rahmen, ohne beschnitten zu werden. Unter einer Überschrift oder neben einer Textzeile nimmt es den restlichen Platz ein. Ein Bild binden Sie mit einem Markdown-Bild-Tag ein. Bei Videos geht das genauso: Ist die Datei ein bekannter Videotyp (`mp4`, `m4v`, `mov`, `webm` oder `ogv`), wird `![](clip.mp4)` in Deck zu einem Videoplayer, und Ihr Markdown bleibt unverändert. Ein HTML-Tag `<video>` funktioniert ebenfalls. Ein Video zählt als Aufbauschritt: Ein Schritt vorwärts startet es, der nächste stoppt es und geht weiter. Auf den Player müssen Sie also nie klicken. Gehen Sie zurück, wird der Clip zurückgespult, und er stoppt auch, wenn Sie die Folie verlassen. In der Moderatoransicht läuft der Clip stumm, und an der Stelle der nächsten Folie steht vor dem Start „Video abspielen“. Legen Sie die Dateien in einen Ordner neben dem Dokument und verlinken Sie sie mit relativen Pfaden.

Ist der Listenaufbau eingeschaltet, erscheinen die Einträge in der Reihenfolge des Quelltexts. Mit `notFirst` ist der erste Eintrag sofort sichtbar, die übrigen erscheinen nacheinander. Eine Pause mit `. . .` ist ein eigener Schritt, und eine Liste nach dieser Pause erscheint weiterhin Eintrag für Eintrag.

## Andere Modi [other-modes]

Wenn Sie Deck starten, schaltet Marked Buchmodus, Teleprompter, Lesemodus und Schnelllesen aus. Schalten Sie einen dieser Modi ein, verlässt Marked zuerst Deck.
