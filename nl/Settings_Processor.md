# <%= @title %>

Opties in de {% prefspane Processor %}:

![Settings: Processor][1]

[1]: images/screenshots/preferences-Processor.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Verwerk Markdown met [process-markdown-with]

Verwerk Markdown met
: De CommonMark-processor heeft de voorkeur voor GitHub-gebruikers, MultiMarkdown is ideaal voor schrijvers, en Discount en Kramdown hebben gespecialiseerde doeleinden. **Apex (bèta)** dekt de functies waarvoor mensen meestal CommonMark, GitHub Flavored Markdown, MultiMarkdown of Kramdown kiezen. Zie [Apex (bèta)](Apex.html). Marked compenseert enkele verschillen tussen de syntaxis. Zie __Help->Markdown Referentie__ voor aanvullende informatie.

Apex-opties
: Wanneer **Apex (bèta)** de standaardprocessor is, klikt u op **Configure Apex** om syntaxis, citatiebestanden en indexopties in te stellen. Zie [Apex-configuratie](Apex_Configuration.html).

Custom Regels
: Klik op de knop Custom Regels om de Regeleditor te openen, waar u verschillende processors en documenttransformaties kunt opgeven die moeten worden uitgevoerd op basis van overeenkomende criteria. Zie [Custom Processor](Custom_Processor.html) voor details.

Volledige schijftoegang
: Klik op **Studiebeurs** om Marked toestemming te geven om bestanden buiten de sandbox te lezen bij gebruik van aangepaste processors of andere functies die bredere bestandstoegang nodig hebben.

Om de verschillen tussen de processors te ontdekken, bekijk de [Markdown Dingus](Markdown_Dingus.html).

### HTML [html]

Genereer ID's voor koppen
: Genereer header-ID's op basis van de inhoud van de h1-h6-tag.

Gebruik willekeurige voetnoot-ID's
: Genereer willekeurige voetnoot-ID's om conflicten te voorkomen wanneer meerdere documenten op één pagina worden weergegeven.

Verwerk Markdown binnen HTML
: Standaard wordt Markdown binnen de HTML tags meestal genegeerd. Deze optie dwingt Marked om door te gaan met de verwerking binnen blokelementen. Houd er rekening mee dat sommige markeringen problemen kunnen veroorzaken.

### Weergave [rendering]

Bewaar regeleinden in alinea's
: Respecteer regeleinden in alineatekst en vervang deze door harde onderbrekingen in plaats van aaneenschakeling met de vorige regel.

Geef GitHub selectievakjes weer
: Render `- [ ]` en `- [x]` voor het maken van selectievakjes in lijsten. Selectievakjes worden weergegeven als voorbeeld, maar zijn niet functioneel binnen Marked.

Geef GitHub weer:emoji:
: Geef `:name:` shortcodes weer als emoji in GitHub-stijl in het voorbeeld.

\#Tekst is tag
: Hiermee kunnen hashtags (`#` onmiddellijk gevolgd door tekst zonder spatie) worden geïnterpreteerd als tags, niet als koppen. Deze functionaliteit is standaard voor Bear-gebruikers.

Stijltags
: Wanneer **#Tekst is tag** is ingeschakeld, worden herkende tags weergegeven met capsulestijl. Tags kunnen worden weergegeven of verborgen voor {% appmenu {{gear}}, Proofing, Show Comments %}.

![#Text is tag enabled][textistag]

[textistag]: images/textistag.jpg @2x width=896px height=274px class=center

Render ==highlight== en ~~delete~~
: Als deze optie is ingeschakeld, wordt `==highlight==` tekst weergegeven als een HTML `<mark>` tag, die als een gele markering verschijnt, tenzij anders gewijzigd door een stijl. Bovendien wordt de syntaxis `~~delete~~` weergegeven met een tag `<del>`.

Renderen als CriticMarkup
: Als deze optie is ingeschakeld, wordt de syntaxis `==highlight==` en `~~delete~~` geconverteerd naar CriticMarkup, die vervolgens kan worden weergegeven in de originele, opmaak- en bewerkte weergaven. Beschikbaar wanneer **Render ==highlight== en ~~delete~~** aan staat.

Geef ~tekst~ weer als onderstrepingsteken
: Als deze optie is ingeschakeld, wordt `~text~` omgeven door enkele tildes onderstreept weergegeven. Dit is in strijd met de MultiMarkdown-syntaxis voor subscript en is standaard uitgeschakeld.

Behandel +++ als pagina-einden
: Indien ingeschakeld, wordt een regel van drie of meer `+`-tekens behandeld als een pagina-einde (hetzelfde als `<!--BREAK-->`). Compatibel met iA Writer. Standaard uitgeschakeld.

Converteer // regels naar commentaar
: Indien ingeschakeld, worden regels die beginnen met `//` geconverteerd naar CriticMarkup-opmerkingen. Compatibel met iA Writer. Standaard uitgeschakeld.

iA Writer-annotaties verwijderen
: Als dit aan staat, verwijdert Marked het iA Writer-annotatieblok aan het einde van een bestand vóór het voorbeeld. Dat blok is een `Annotations:`-regel met een SHA-256-hash, daarna `@naam`- en `&naam`-bereikregels, vaak met een losse `---` er net boven. Standaard uit. Als gewone tekst de `Annotations:`-regel volgt, blijft het bestand ongewijzigd.

iA Writer-compatibiliteit
: Indien ingeschakeld ondersteunt Marked de inhoudsblokken van iA Writer. Een regel die begint met `/` gevolgd door een bestandspad (maximaal drie spaties aan het begin toegestaan) voegt dat bestand in: tekst- en Markdown-bestanden worden ingevoegd, codebestanden worden codeblokken en afbeeldingen worden weergegeven. Een optionele titel kan na het pad tussen aanhalingstekens of haakjes volgen. Een regel met alleen een afbeeldings-URL toont de afbeelding. Regels binnen omheinde codeblokken en `<pre>`-blokken worden nooit omgezet. Schakel dit uit als regels die met een pad beginnen onverwacht worden vervangen. Standaard ingeschakeld.
