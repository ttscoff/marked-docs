Opties in {% prefspane Style %}:

![Settings: Style][1]

[1]: images/screenshots/preferences-Style.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Stijlen [styles]

Standaardstijl
: De hier geselecteerde stijl wordt geladen voor alle nieuwe vensters, tenzij [in de metadata een documentspecifieke stijl is opgegeven](Per-Document_Settings.html) (bijvoorbeeld "Marked Style: Grump").

Default preview font size (px)
: Leeg gebruikt de eigen grootte van de stijl. Een positief getal stelt de hoofdlettergrootte van het voorbeeld in CSS-pixels in. Afbeeldingen blijven even groot. Export en afdrukken gebruiken deze grootte niet.

Beheer stijlen
: Opent het venster [Stijlbeheer](Style_Manager.html). Voeg CSS-bestanden van uw schijf toe om ze te laten verschijnen in de Stijl-keuzemenu's. Gebruik de knop `Add New Style` of sleep CSS-bestanden naar dit venster. Sleep om de volgorde te wijzigen en gebruik de selectievakjes om Stijlen in of uit te schakelen.

Meer thema's
: Open de online themagalerij om extra stijlen te bekijken en te installeren.

Houd CSS-wijzigingen bij
: Wanneer dit is ingeschakeld, houdt Marked de huidige Stijl in de gaten voor wijzigingen op schijf, wat helpt bij het bewerken van aangepaste stijlen en webontwikkeling.

Extra CSS
: CSS die hier wordt toegevoegd, wordt na het normale stijlblad van elk thema toegevoegd. Het is een gedeeltelijke overlay, geen volledige vervanging van een thema.
: Marked herschrijft selectors in dit veld (afdrukregels moeten bijvoorbeeld `body.mkprinting #wrapper …` gebruiken). Er is geen grootte- of geldigheidscontrole --- zie [Aangepaste CSS maken](Writing_Custom_CSS.html#additional-css-settings).
: Dit geldt voor alle documenten en alle stijlen, inclusief HTML-export wanneer stijlen zijn inbegrepen. Als u aangepaste CSS wilt toepassen op documenten op basis van voorwaarden, gebruik dan Aangepaste Regels onder {% prefspane Processor %}.

### Math and Code [math-and-code]

Syntaxisaccentuering
: Schakel highlight.js [syntax highlighting](Syntax_Highlighting.html) voor codeblokken in.

Syntax theme
: Het thema dat wordt gebruikt voor syntaxis gemarkeerde codeblokken. Beschikbaar wanneer **Syntaxisaccentuering** aan staat.

Alleen als de taal is opgegeven
: Syntax highlighting wordt alleen toegepast op omheinde codeblokken waarvoor een taal is opgegeven.

Toon regelnummers in codeblokken
: Wanneer syntaxisaccentuering is ingeschakeld, worden regelnummers op gemarkeerde blokken weergegeven (met per blok `linenums` / `nolinenums` overschrijvingen).

MathJax
: Laadt [MathJax](MathJax.html) voor het weergeven van MathML-vergelijkingen.

MathJax source
: Kies **Lokaal** (meegeleverd) of **CDN**. Beschikbaar wanneer **MathJax** aan staat.

KaTeX
: Laadt [KaTeX](MathJax.html#katex) als alternatief voor MathJax. Er kan slechts één van beide worden geselecteerd.

Number equations
: Indien van toepassing voegt Marked figuurnummers toe aan weergegeven vergelijkingen.

Getalvergelijkingen aan
: Kies **Left** of **Right** voor de nummering. Beschikbaar wanneer **Number equations** aan staat.

Alleen AMS
: Bij gebruik van MathJax alleen AMS-vergelijkingen nummeren. Beschikbaar wanneer **Number equations** aan staat.

Advanced MathJax configuration (JSON)
: Klik op **Geavanceerde configuratie** om een paneel voor aangepaste MathJax-configuratie te openen. Zie [MathJax](MathJax.html).

Pan- en zoomdiagrammen
: Wanneer Mermaid-diagrammen aanwezig zijn, schakelt u zoomen in met {% kbd cmd %}-scroll en pannen door te klikken en te slepen.

SVG in codeblokken weergeven
: Teken ```svg-codeblokken als afbeeldingen. Zet dit uit om de SVG-bron te tonen.

### Lay-out en typografie [layout-and-typography]

Stijl letterlijke (code)blokken als poëzie
: Indien aangevinkt, worden tab-ingesprongen, omheinde of ingesloten code weergegeven als poëzie in plaats van als codeblok (geen syntax highlighting, en speciale opmaak afhankelijk van het thema).

Sta toe dat thema's tekst binnen codeblokken laten lopen
: Indien aangevinkt, mogen thema's tekstomloop binnen `pre>code`-blokken veroorzaken. Indien uitgeschakeld, zal horizontale overloop altijd scrollen.

Wrap-code altijd
: Dwingt codeblokken af om te omslaan, ongeacht de themainstellingen (overschrijft het omloopgedrag van het thema).

RTL-tekst detecteren en stylen
: Detecteert de taal per element in het document en past de opmaak dienovereenkomstig van rechts naar links (RTL) toe.

Overzicht inschakelen voor extensies
: Schakelt de Outline-modus automatisch in voor bestanden met de vermelde extensies.

Gebruik APA-stijl
: Gebruik APA-stijl outlines in plaats van de standaard decimale indeling.

Omring de voetnootmarkeringen met vierkante haakjes
: Indien aangevinkt, wordt de standaard MultiMarkdown-opmaak voor voetnootmarkeringen gebruikt ([1]). Schakel uit om de vierkante haken te verwijderen.

Genereer typografisch correcte aanhalingstekens en interpunctie
: Gebruik SmartyPants voor slimme aanhalingstekens, omzetting van beletseltekens en andere typografische functies (MultiMarkdown).

Voorkom weduwen in koppen en paragrafen
: Dwingt een niet-afbrekende spatie af tussen de laatste twee woorden van kopregels en alinea's, zodat losse woorden niet naar een nieuwe regel afbreken.

Automatisch afbreken in alinea's
: Sta toe dat woorden automatisch worden afgebroken met koppeltekens.

Beperk de tekstbreedte in Voorvertoning tot
: Stel een maximale breedte in voor de hoofdtekst van de preview.

Maximum text width (pixels)
: De breedte van de hoofdtekst van het voorbeeld, in pixels, wanneer **Beperk de tekstbreedte in Voorvertoning tot** aan staat.
