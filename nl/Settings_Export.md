# <%= @title %>

Opties in de {% prefspane Export %}:

(Zie [Exporting](Exporting.html) voor meer info)

![Settings: Export][1]

[1]: images/screenshots/preferences-Export.jpg @2x width=920px height=1031px class=preferencepane-scroll

### Export Profiles [export-profile]

Profiel exporteren
: Kies een opgeslagen profiel in het menu. Profielen bewaren een volledige set exportvoorkeuren om snel tussen werkwijzen te wisselen (bijvoorbeeld afdruk-PDF of web-HTML). Het huidige profiel wordt bijgewerkt wanneer instellingen veranderen. Zie [Export Profiles](Exporting.html#export-profiles).

Nieuw
: Maakt een nieuw profiel van de huidige instellingen.

Beheren
: Opent het profielbeheer om profielen te hernoemen, te dupliceren of te verwijderen.

### Print and PDF [printpdf]

Schakel links/highlights uit voor PDF/Afdrukken
: Verwijdert de opmaak (onderstreping en kleur) van koppelingen bij het afdrukken.

Neem de URL op als tekstannotatie
: Bij afdrukken of PDF-export verschijnt de URL van een link na de gekoppelde tekst.

Afbeeldingen insluiten bij het kopiëren van HTML
: Als dit aan staat, zoekt het kopiëren van HTML naar het klembord naar lokale afbeeldingen en codeert ze als Base64-data-URL's in de bron.

Achtergrondkleuren en afbeeldingen afdrukken
: Standaard drukt Marked af of exporteert met een witte achtergrond. Zet dit aan om achtergrondkleuren en afbeeldingen van aangepaste stijlen mee te nemen.

Leesmodusmarkeringen opnemen
: Neem opgeslagen leesmarkeringen standaard op bij afdrukken of opslaan als PDF.

Toon opmerkingen in Print/PDF
: Neemt CriticMarkup-, Scrivener-, Word- en Fountain-opmerkingen op als gemarkeerde tekst bij afdrukken of PDF-export. Voetnoten staan al in het document en veranderen niet.

Voorkom verweesde krantenkoppen
: Voorkomt dat de kop van de volgende sectie onderaan een pagina blijft staan zonder de inhoud die erop volgt.

Gebruik eerste H1 als reservetitel
: Bij apps zoals Bear of de streamingvoorvertoning kunt u de bestandsnaam vervangen door de inhoud van de eerste H1. Als er metadata voor "title" is opgegeven, heeft die altijd voorrang.

Titel toevoegen aan literatuurlijst
: Zet deze titel voor de literatuurlijst wanneer het document er nog geen heeft.

Titel
: Titeltekst van de literatuurlijst. De standaard is Literatuurlijst. Dit veld is beschikbaar wanneer **Titel toevoegen aan literatuurlijst** aan staat.

Voetnoten voor literatuurlijst
: Houdt voetnoten boven de literatuurlijst. Uit betekent dat de lijst eerst komt en de voetnoten erna. Dit geldt wanneer Apex de lijst automatisch plaatst. De optie is niet beschikbaar zolang **Voetnoten onderaan de pagina** aan staat.

Voetnoten onderaan de pagina
: Zet voetnoten onderaan de pagina waarop ze voorkomen, in plaats van aan het einde van het document. Gepagineerde PDF en boekmodus gebruiken deze plaatsing. Zolang dit aan staat, zijn **Voetnoten voor literatuurlijst** en **Vóór voetnoten** niet beschikbaar.

Custom lettergrootte voor exporteren/afdrukken
: Als dit aan staat, wordt alle tekst geschaald naar de gekozen puntgrootte (de standaardbasis is 10 punten).

Custom lettergrootte voor exporteren/afdrukken
: Puntgrootte die wordt gebruikt wanneer **Custom lettergrootte voor exporteren/afdrukken** aan staat. Het bereik is 8 tot 24.

### Inhoudsopgave [table-of-contents]

Inhoudsopgave afdrukken
: Neemt een automatische inhoudsopgave op in de afdruk of de PDF.

Pagina-einde na
: Gaat naar een nieuwe pagina na een ingevoegde inhoudsopgave. Beschikbaar wanneer **Inhoudsopgave afdrukken** aan staat.

TOC level H1 marker
: Kiest de lijstmarkering voor H1-items in de inhoudsopgave. **TOC level H2 marker** tot en met **TOC level H6 marker** stellen de markering van elk dieper niveau in. Niveaus na H6 gebruiken de H6-markering.

### Afdrukmarges definiëren (opgegeven in punten) [margins]

Top margin
: Bovenste afdrukmarge, in punten. **Bottom margin**, **Left margin** en **Right margin** stellen de andere drie zijden in.

### Kop- en voetteksten: [headers-and-footers]

Stel lettertype, logo, kop- en voettekstvelden, datum- en tijdnotatie, opname op de eerste pagina, paginanummerverschuiving en randen in. Plaatshouders zijn onder meer `%title`, `%logo`, `%page`, `%total`, `%date`, `%time`, `%h1`, `%h2` en andere.

Zie [Headers and Footers](Exporting.html#headers-and-footers) in [Exporting](Exporting.html) voor de plaatshouders en voorbeelden. Zie [Date and Time Formats](Exporting.html#dateandtimeformats) voor de codes van `%date` en `%time`.

Lettertype:
: Lettertype van kop- en voetteksten.

Header/footer font size
: Puntgrootte van kop- en voettekst.

Koptekst links
: Tekst of plaatshouders voor de linkerkant van de koptekst. **Koptekst midden** en **Koptekst rechts** stellen de andere koptekstvelden in. **Voettekst links**, **Voettekst midden** en **Voettekst rechts** stellen de voettekstvelden in.

Datumformaat
: strftime-achtige notatie voor `%date` in kop- en voetteksten. De standaard is `%m-%d-%Y`. Zie [Date and Time Formats](Exporting.html#dateandtimeformats).

Tijdformaat
: strftime-achtige notatie voor `%time` in kop- en voetteksten. De standaard is `%I:%M %p`. Zie [Date and Time Formats](Exporting.html#dateandtimeformats).

Header on first page
: Als dit uit staat, drukt de eerste pagina geen koptekst af.

Footer on first page
: Als dit uit staat, drukt de eerste pagina geen voettekst af.

Offset paginanummering:
: Past aan bij welk nummer de paginanummering begint. Als de inhoudsopgave bijvoorbeeld op de eerste pagina staat en u de nummering op de tweede pagina wilt laten beginnen, zet u de verschuiving op -1. Pagina 2 wordt dan pagina 1 en het totaal aantal pagina's wordt aangepast.

Border below header
: Drukt een horizontale lijn onder de koptekst.

Border above footer
: Drukt een horizontale lijn boven de voettekst.

Logo:
: Pad naar de afbeelding die wordt gebruikt voor `%logo` in een kop- of voettekst.

**Herstel standaardnotaties** staat in het PDF-exportvenster, bij Kop- en voetteksten. De knop zet de datum- en tijdnotatie terug op `%m-%d-%Y` en `%I:%M %p`.

### Pagina-einden: [page-breaks]

Vervang horizontale regels door pagina-einden
: Zet horizontale regels in het document om in pagina-einden. Dit dwingt voetnoten ook naar een nieuwe pagina.

Vóór voetnoten
: Zet voetnoten, als die er zijn, op een eigen pagina aan het einde van het afgedrukte document. Niet beschikbaar zolang **Voetnoten onderaan de pagina** aan staat.

Vóór literatuurlijst
: Begint de literatuurlijst op een nieuwe pagina. Een kop direct erboven blijft bij de lijst.

Vóór H1's
: Gebruikt koppen van niveau 1 als sectiescheiding en begint ze altijd op een nieuwe pagina.

Vóór H2s
: Gebruikt koppen van niveau 2 als sectiescheiding en begint ze altijd op een nieuwe pagina.

Sluit eerste H1 uit
: Negeert de eerste kop van niveau één in het document wanneer H1's als pagina-einden dienen. Dit selectievakje verschijnt wanneer **Vóór H1's** aan staat.

Show page breaks in preview
: Toont een lichte stippellijn waar einden worden ingevoegd met de syntaxis &lt;!\--BREAK\--&gt; of door de automatische eindopties in de exportinstellingen aan te vinken.
