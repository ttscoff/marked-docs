<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Teleprompter is een voorbeeldmodus om een document hardop te lezen. Hij laadt een ingebouwd thema met grote letters, houdt de huidige regel in een lichtere band in het midden en zet de afspeelknoppen op het voorbeeld. Het thema hoort bij de modus. Het staat niet in het stijlmenu, en een eigen stijl die je onder dezelfde naam hebt geïnstalleerd blijft onaangeroerd.

## Teleprompter openen [entering-teleprompter]

Kies {% appmenu Voorbeeld, Teleprompter %}, of klik met de rechtermuisknop op het voorbeeld en kies **Teleprompter**. Marked schakelt naar het teleprompterthema en toont de balk, gepauzeerd op de plek waar je al las. Afspelen of Stem volgen zet de beweging in gang. De modus openen springt niet naar het begin en gaat niet naar volledig scherm.

Kies Teleprompter opnieuw, klik op de **X** op de balk of druk op {% kbd esc %} om te sluiten. Als je in een tekstveld typt, blijft {% kbd esc %} bij dat veld. Bij het sluiten herstelt Marked de stijl die je gebruikte. Marked onthoudt Teleprompter niet nadat je de app afsluit.

Teleprompter heeft een voorbeeld nodig dat verticaal scrolt. Hij is niet beschikbaar voor HTML-documenten of horizontale indelingen.

## Bediening [controls]

De balk blijft op het voorbeeld, ook als de knoppenbalk van het venster verborgen is.

- **Afspelen / Pauze** start of houdt alles tegen wat loopt: het scrollen, Stem volgen en een opname. {% kbd space %} doet hetzelfde. De toets ingedrukt houden blijft niet omschakelen. Afspelen haalt terug wat voor de pauze liep. Als er niets liep, start Afspelen het scrollen.
- **Terugspoelen** pauzeert het scrollen, Stem volgen en een opname, en springt daarna naar het begin. De opname blijft gepauzeerd zodat je de take opnieuw vanaf het begin kunt starten. Je blijft in Teleprompter.
- **Opnemen** neemt je stem op als M4A. Zie [Opname](#recording).
- **Stem volgen** scrollt terwijl je leest. Zie [Stem volgen](#follow-voice).
- **−** en **+** vertragen of versnellen het scrollen. De balk toont de snelheid in woorden per minuut en een stopwatch. Zolang een take open is, volgt de klok de opname. Anders volgt hij het scrollen en Stem volgen. Terugspoelen zet de klok op nul als je niet opneemt. De toetsen van [Autoscroll](Autoscroll.html) wijzigen dezelfde snelheid.
- **X** sluit Teleprompter.

## Stem volgen [follow-voice]

Stem volgen scrollt het voorbeeld terwijl je leest. De knop staat op de teleprompterbalk. Klik op de microfoon en hij wordt rood zolang Marked luistert. Lees je sneller, dan houdt het voorbeeld bij. Ga je langzamer, haper je of stop je, dan wacht het.

Afspelen en Stem volgen lopen niet tegelijk. De ene starten stopt de andere. Klik nogmaals op de microfoon om te stoppen met luisteren. Dat stopt een opname niet. {% kbd space %} pauzeert het scrollen, Stem volgen en een opname samen.

De eerste keer vraagt macOS om spraakherkenning en de microfoon. De herkenning blijft op deze Mac. Als herkenning op het apparaat niet beschikbaar is voor de huidige taal, of er is geen microfoon aangesloten, zegt Marked dat en laat Stem volgen uit.

Getimede pauzes in de Markdown-bron zijn voor het gelijkmatige scrollen. Stem volgen gebruikt ze niet.

## Opname [recording]

De cirkel naast terugspoelen neemt je stem op terwijl je leest. Het bestand is alleen audio, bewaard als M4A.

Opnemen opent de instellingen voordat de take begint:

- **Microfoon** is de systeemstandaard, of een die je kiest.
- **Starten met** is Autoscroll, Stem volgen of niets anders. Niets anders wacht tot je op Afspelen drukt of Stem volgen aanzet.
- **Aftellen** is geen, 3, 5 of 10 seconden. De telling verschijnt op het voorbeeld, daarna start de take.
- **Opname bewaren** vraagt aan het eind waar het bestand heen moet, of bewaart in een map die je kiest.
- **Opname stoppen aan het einde van het script** sluit de take wanneer het scrollen of Stem volgen het einde bereikt. Die optie staat aan tot je hem uitzet.

Terwijl er audio wordt geschreven, is de knop een rood vierkant. Bij pauze wordt het een doffe rode cirkel. Afspelen, of {% kbd space %}, houdt het scrollen, Stem volgen en de opname samen tegen en haalt ze daarna terug. Stem volgen zelf uitzetten laat de opname doorlopen. Terugspoelen pauzeert de take en springt naar het begin, zodat je opnieuw kunt lezen zonder de audio weg te gooien.

Klik nogmaals op de opnameknop om te stoppen. Als je wilde dat er gevraagd werd, kies dan waar de M4A wordt bewaard. Annuleer je dat, dan houdt Marked het bestand en toont het in de Finder. Een take zonder audio wordt verwijderd, en Marked zegt dat er niets is opgenomen.

De stopwatch volgt de opname zolang een take open is. Hij loopt alleen terwijl er audio wordt geschreven, en terugspoelen zet hem niet op nul. Als je niet opneemt, volgt de klok het scrollen en Stem volgen, en terugspoelen zet hem op nul.

De eerste keer dat je opneemt, vraagt macOS om de microfoon. Opnemen heeft geen spraakherkenning nodig. Dat heeft Stem volgen nodig.

## Stijl en andere modi [style-and-other-modes]

Het stijlmenu is gedimd zolang Teleprompter aan staat, en stijlwijzigingen worden genegeerd. De bewaarde stijl van het document verandert niet, dus export gebruikt die stijl weer nadat je sluit. Afdrukken terwijl Teleprompter aan staat gebruikt het teleprompterthema, omdat dat het voorbeeld op het scherm is. Sluit de modus eerst als je de gewone stijl wilt afdrukken.

Teleprompter starten zet Boekmodus, Leesmodus en Snel lezen uit. Een van die modi aanzetten sluit Teleprompter.

Als [CriticMarkup](CriticMarkup.html) aan staat, toont Teleprompter de bewerkte weergave en verbergt de balk Markering, Origineel en Bewerkt. Bij het sluiten herstelt Marked de weergave die je gebruikte. Die tijdelijke keuze wordt niet bewaard als CriticMarkup-instelling.

## Pauzes in het script [pauses-in-the-script]

Je kunt nog steeds getimede pauzes in de Markdown-bron zetten. Wanneer dat punt het midden van het scherm bereikt, wacht het scrollen het aantal seconden dat je hebt ingesteld. Zie [Autoscroll-pauzes](Special_Syntax.html#pauses).
