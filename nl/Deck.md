<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Deck maakt van een Markdown-document dia's in de preview. Onderbrekingen, sprekersnotities en opbouwstappen gebruiken dezelfde syntaxis als Deckset en Pandoc. Marked gebruikt nog steeds de huidige processor van het document, ook als dat een Custom Processor is. Het deckthema hoort bij de modus. Het staat niet in het stijlmenu en de stijl van het document komt terug zodra je Deck verlaat.

## Deck openen [entering-deck]

Kies {% appmenu Voorbeeld, Deck %}. Als een bestand begint met `deck: true` en voor dat document nog geen keuze is opgeslagen, opent het in Deck. Een keuze die je al voor het document hebt gemaakt, gaat voor op het bestand. `deck: false` houdt Deck alleen uit als er geen opgeslagen keuze is.

Marked onthoudt per document of Deck aan stond, op welke dia je zat en of je [Scroll naar Bewerken](#deck-scroll-to-edit) voor het deck hebt aangezet. De dia wordt onthouden aan de hand van de regel waar hij begint. Als je tijdens Present stopt met Marked, opent het programma bij de volgende start in de repetitiemodus en niet in Present.

Deck is niet beschikbaar voor een HTML-preview. Als het deckthema niet kan worden geladen, blijft Deck uit en meldt de statusbalk dat het deckthema niet kon worden geladen.

Kies nogmaals **Deck**, of klik op **Exit** in de balk, om Deck te verlaten. Als Present actief is, stopt die eerst. Bij het verlaten komt de documentstijl terug en wordt het stijlmenu weer ingeschakeld.

## Repetitie [rehearsal]

De preview toont één dia in een 16:9-kader, of 4:3 als het bestand `ratio: 4:3` bevat. Het kader wordt op een donker podium met zwarte randen getoond en schaalt mee. Onderaan toont een balk **Deck**, het aantal dia's (`3 / 12`), chevrons voor vorige en volgende, een overzichtsknop, de menu's voor thema en weergave, een afspeelknop voor **Present** en **Exit**. Houd de aanwijzer boven een knop om de naam te zien. De sprekersnotities van de huidige dia staan in die balk en kun je scrollen. Als de dia hoger is dan het kader, toont de balk **Overflow**. De weergave voor het publiek doet dat niet.

Het stijlmenu is gedimd zolang Deck aan staat en stijlwijzigingen worden genegeerd. De opgeslagen stijl van je document blijft ongewijzigd.

Wanneer de preview de first responder is:

- {% kbd right %}, {% kbd down %}, {% kbd space %} of {% kbd pgdn %}: volgende stap, daarna de volgende dia.
- {% kbd left %}, {% kbd up %} of {% kbd pgup %}: vorige stap. Vanaf de eerste stap van een dia toont dit de vorige dia volledig opgebouwd.
- {% kbd cmd left %} of {% kbd home %}: eerste dia.
- {% kbd cmd right %} of {% kbd end %}: laatste dia, volledig opgebouwd.
- {% kbd o %}: open het [diaoverzicht](#overview). {% kbd o %} of {% kbd esc %} sluit het weer.
- {% kbd e %} en {% kbd shift E %}: volgende en vorige dia met een wijziging, als [Scroll naar Bewerken](#deck-scroll-to-edit) voor het deck aan staat.
- {% kbd esc %} verlaat Deck niet.

Die toetsen behouden hun gebruikelijke betekenis terwijl je typt in de broneditor of een ander tekstveld.

Als [CriticMarkup](CriticMarkup.html) aan staat, toont Deck de geaccepteerde tekst zolang de modus aan staat. Bij het verlaten komt de weergave terug die je gebruikte. Die tijdelijke keuze wordt niet opgeslagen als je CriticMarkup-instelling.

Een bewaring tijdens de repetitie bouwt het deck opnieuw op en blijft op de dia die de opgeslagen regel bevat.

### Diaoverzicht [overview]

Druk op {% kbd o %} of klik op de overzichtsknop in de balk om alle dia's als tegels te zien, in het huidige thema en de huidige weergave. Bij de dia waarop je zit, is het nummer gemarkeerd. Met de pijltjestoetsen verplaats je de omlijning, met {% kbd home %} en {% kbd end %} spring je naar de eerste en de laatste tegel en met {% kbd return %} of {% kbd space %} ga je naar de omlijnde dia. Je kunt ook op een tegel klikken. Druk op {% kbd o %} of {% kbd esc %}, of klik buiten de tegels, om het overzicht te sluiten zonder te verplaatsen.

Als minstens twee dia's beginnen met een kop van niveau 1 (`# Title`), groepeert het overzicht de tegels in secties. Elke sectie heeft een kop met de koptekst en het aantal dia's en begint op een nieuwe rij. Dia's vóór de eerste `# `-dia staan bovenaan in een groep zonder label. Klik op een kop om naar de eerste dia van die sectie te gaan. Druk op {% kbd [ %} of {% kbd ] %} om de omlijning naar de vorige of volgende sectie te verplaatsen. De pijltjestoetsen omhoog en omlaag gaan door in de aangrenzende sectie. Gebruik voor bruikbare secties een `#`-kop op de dia waarmee elk deel van je presentatie opent, en `##` of kleiner op de dia's daarbinnen. Een deck dat op elke dia `#` gebruikt, krijgt een kop voor elke dia.

Het overzicht werkt in de repetitiemodus en in de presentatorweergave, die een eigen overzichtsknop heeft. In de presentatorweergave verplaatst het kiezen van een dia ook het publiekscherm. Het publiekscherm toont het overzicht nooit.

### Scroll naar Bewerken in een deck [deck-scroll-to-edit]

Kies **Scroll naar Bewerken** in het contextmenu van de preview of in de menubalk terwijl Deck aan staat, om het voor het deck in te schakelen. Na elke bewaring springt het deck dan naar de dia met de eerste wijziging, of de laatste wijziging als de instellingen de volgorde van de diff omkeren. Druk op {% kbd e %} om naar de volgende dia met een wijziging te gaan en op {% kbd shift E %} om terug te gaan. Beide gaan aan de uiteinden rond. De dia waarop je terechtkomt, wordt volledig opgebouwd getoond.

Het deck gebruikt dezelfde wijzigingsmarkeringen als de normale preview. Zet **Toon alle diff-markeringen** aan in {% prefspane Preview %} om op elke gewijzigde dia een markering te krijgen, en dus een stop voor {% kbd e %}. Deze keuze staat los van Scroll naar Bewerken voor de normale preview en staat standaard uit. Ze wordt met het document opgeslagen en staat dus nog aan wanneer je het bestand opnieuw opent. Wijzigingsmarkeringen worden nooit op een dia getekend. In Present springt het deck niet en doet {% kbd e %} niets.

## Present [present]

**Present** is de afspeelknop in de balk en staat in het menu Preview als **Present Deck**. Het menu-item is alleen beschikbaar zolang Deck aan staat.

Met twee of meer schermen ziet het publiek het kader op het andere scherm, zonder notities en zonder balk. Je documentvenster blijft waar het is en toont de notities, de volgende dia, een timer en het aantal dia's. Op de laatste dia staat in het gebied voor de volgende dia **End**. De timer start wanneer Present begint. Klik op de timer om hem te resetten. Klik op het publiekskader of op de miniatuur van de volgende dia om verder te gaan. Klikken op de notities gaat niet verder.

Met één scherm vult het documentvenster het scherm met het publiekskader. Notities, de balk en de timer zijn verborgen. {% kbd esc %} verlaat Present en gaat terug naar de repetitiemodus. Het verlaat Deck niet. {% kbd esc %} doet niets zolang een tekstveld de focus heeft.

Als het publiekscherm de verbinding verliest, sluit het publiek­venster en gaat de presentatie verder op het ene scherm dat je nog hebt.

Een bewaring tijdens Present verandert niets aan wat het publiek ziet. De presentator ziet **Updated** wanneer een nieuwe versie klaarstaat. Accepteer die om beide weergaven opnieuw op te bouwen en op de dia te blijven die de opgeslagen regel bevat. Bij het verlaten van Present wordt een wachtende herbouw toegepast terwijl je terugkeert naar de repetitiemodus.

## Thema's en weergave [themes]

Deck heeft zes thema's: **Standard**, **League**, **Night**, **Solarized**, **Paper** en **Dracula**. Elk heeft een lichte en een donkere weergave, die je apart kiest. **Automatic** volgt je Mac en verandert mee, zelfs tijdens een presentatie.

Je kunt ze op vier plaatsen instellen. Van sterkste naar zwakste:

1. {% appmenu Voorbeeld, Deck Theme %} en {% appmenu Voorbeeld, Deck Appearance %}, of de twee pop-upmenu's in de balk tijdens het repeteren. Marked onthoudt de keuze voor dat document. Kies **Document Default** om haar te wissen.
2. `theme:` en `appearance:` in het bestand.
3. **Default deck theme** en **Default deck appearance** in {% prefspane Preview %}.
4. Standard, met de weergave die je Mac volgt.

Het thema en de weergave worden los van elkaar bepaald, dus een donkere weergave kiezen laat het thema uit het bestand ongemoeid. De oude `theme: light` en `theme: dark` werken nog steeds en betekenen Standard in die weergave. Een `appearance:`-regel in hetzelfde bestand gaat daarvoor. Een wijziging is meteen van kracht op de preview en op het publiekscherm en laat je op dezelfde dia.

## Dia's schrijven [writing-slides]

Een diascheiding is een regel die alleen `---` bevat, met een lege regel erboven en eronder, buiten een fenced codeblok. Een `---` zonder die lege regels blijft een horizontale lijn. Fenced code is nooit een scheiding, een notitie of een commando. Een document zonder scheidingen is één dia. Een lege dia wordt weggelaten.

Commando's staan bovenaan het bestand, één per regel, zonder lege regel ertussen. Een lege regel beëindigt het blok. Dezelfde sleutels worden gelezen uit YAML-front matter wanneer Marked dat blok al heeft verwijderd.

| Commando | Waarden |
|---|---|
| `deck` | `true` of `false` |
| `build-lists` | `true`, `false`, `all` (hetzelfde als `true`) of `notFirst` |
| `ratio` | `16:9` of `4:3` |
| `theme` | `standard`, `league`, `night`, `solarized`, `paper` of `dracula` |
| `appearance` | `light`, `dark` of `auto` |
| `transition` | `none`, `fade`, `push`, `cover`, `zoom`, `star` of `cube` |

Waarden worden hoofdletterongevoelig vergeleken. Een onbekende waarde wordt genegeerd. De standaardwaarden zijn: deck uit tenzij het menu het heeft aangezet, lijsten zonder opbouw, 16:9, het thema Standard, een weergave die het systeem volgt en geen overgang. Een regel met een andere sleutel beëindigt het commandoblok en blijft in de dia staan.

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

Een alinea die begint met `^` is een sprekersnotitie. Het dakje en één spatie erna worden verwijderd. Notities mogen overal in de dia staan en verschijnen in die volgorde. Ze maken geen deel uit van de dia.

Een regel die alleen `. . .` bevat, pauzeert vóór het volgende blok. Een regel die alleen `[.build-lists: notFirst]` bevat (of `true`, `false` of `all`) stelt de lijstopbouw voor die dia in. De laatste zulke regel op de dia wint en de regel wordt niet getoond. Een regel die begint met `[fit]` gevolgd door een spatie, schaalt die regel naar de breedte van de inhoudskolom.

## Diakleuren [slide-colors]

Een dia kan eigen kleuren instellen met regels die alleen een commando tussen vierkante haken bevatten. De regels worden niet getoond en per sleutel wint de laatste regel.

| Regel | Effect |
| --- | --- |
| `[.alt]` | Gebruikt het alternatieve palet van het huidige thema, zodat de dia opvalt tussen de rest van het deck. Elk thema heeft een eigen palet, in licht en donker. |
| `[.background: #102030]` | Stelt de achtergrond van de dia in. |
| `[.color: #ffffff]` | Stelt de tekstkleur in. |
| `[.accent: #ff8800]` | Stelt het accent in dat wordt gebruikt voor de lijn onder een titel, opsommingstekens, links en de citaatbalk. |

Kleuren zijn `#rgb` of `#rrggbb`. Een waarde die geen kleur is, wordt genegeerd. Als je een achtergrond instelt zonder tekstkleur, wordt de tekst wit of bijna zwart, afhankelijk van wat beter leesbaar is. Het accent wordt nooit geraden, dus een dia met alleen een eigen achtergrond houdt het accent van het thema, dat daarop misschien slecht leesbaar is. Expliciete regels overschrijven het alt-palet, dus `[.alt]` met `[.accent: #00ff00]` geeft de alt-kleuren met een groen accent.

De kleuren gelden alleen voor die dia, ook voor de tegel in het overzicht en de voorvertoning in het presentatorvenster. Regels binnen een fenced codeblok blijven ongewijzigd.

## Overgangen [transitions]

Een overgang animeert de stap van de ene dia naar de volgende. Stel er een in voor het hele deck met `transition:` in het commandoblok of de front matter, en overschrijf die voor één dia met een regel die alleen `[.transition: push]` bevat. De regel wordt niet getoond en de laatste op de dia wint. `[.transition: none]` schakelt overgangen uit voor die dia.

| Naam | Beweging |
|---|---|
| `fade` | De oude dia vervaagt en onthult de nieuwe. |
| `push` | De nieuwe dia duwt de oude naar links weg. |
| `cover` | De nieuwe dia schuift over de oude heen. |
| `zoom` | De oude dia wordt groter en vervaagt terwijl de nieuwe op zijn plaats komt. |
| `star` | Een sterwisseling. De nieuwe dia opent zich door een groeiende vijfpuntige ster. Bij teruggaan sluit de ster zich over de dia die je verlaat. Een grapje, maar het werkt. |
| `cube` | De dia draait naar de volgende als een zijde van een kubus. Het kader zoomt iets uit zodat de draai past, en daarna weer in. |

De overgang van een dia is de overgang die wordt gebruikt wanneer je erop aankomt. Teruggaan speelt de beweging omgekeerd af, met de overgang van de dia die je verlaat. Elke overgang duurt ongeveer 0,4 seconde. Lijstopbouw en pauzes worden niet geanimeerd, en ook het openen van Deck, een herbouw na een bewaring of het springen naar een regel niet. Beide schermen animeren tijdens Present. Als Beweging verminderen is ingeschakeld in Systeeminstellingen, wisselen dia's direct.

## Opmaak [layout]

Titelachtige dia's worden gecentreerd: één kop, of één kop plus één alinea van maximaal 240 tekens, één blockquote of één afbeelding. Elke andere dia is naar boven uitgelijnd, met lijsten, code en tabellen links uitgelijnd.

Afbeeldingen en video blijven binnen de dia. Een afbeelding of clip die alleen op de dia staat, vult het beeld zonder bij te snijden. Staat die onder een kop of naast een regel tekst, dan krijgt hij de ruimte die overblijft. Gebruik voor een afbeelding een Markdown-afbeeldingstag. Een video werkt op dezelfde manier: als het bestand een bekend videotype is (`mp4`, `m4v`, `mov`, `webm` of `ogv`), wordt `![](clip.mp4)` in Deck een videospeler en blijft je Markdown ongewijzigd. Een HTML-tag `<video>` werkt ook. Een video is een opbouwstap. Ga één keer vooruit om hem af te spelen. Met de volgende stap vooruit stopt hij en ga je door, dus je hoeft nooit op de speler te klikken. Teruggaan spoelt de clip terug, en een clip stopt ook zodra je de dia verlaat. In de presentatorweergave wordt de clip zonder geluid afgespeeld en staat in het gebied voor de volgende dia "Video afspelen" voordat hij begint. Bewaar de bestanden in een map naast het document en koppel ze met relatieve paden.

Wanneer lijstopbouw aan staat, verschijnen items in de volgorde van de bron. `notFirst` laat het eerste item zichtbaar en bouwt de rest op. Een `. . .`-pauze is een eigen stap, en een lijst na die pauze wordt nog steeds item voor item opgebouwd.

## Andere modi [other-modes]

Deck starten schakelt Book Mode, Teleprompter, Reading Mode en Speed Read uit. Als je een van die modi inschakelt, verlaat je eerst Deck.
