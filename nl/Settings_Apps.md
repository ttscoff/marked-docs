# <%= @title %>

Opties in de {% prefspane Apps %}:

(Zie [Additional App Support](Additional_Application_Support.html))

![Settings: Apps][1]

[1]: images/screenshots/preferences-Apps.jpg @2x width=689px height=1031px class=preferencepane-scroll

### External Editors [external-editors]

Teksteditor
: Selecteer een teksteditor om het huidige document te ontvangen wanneer u {% kbd cmd E %} typt.

Links naar tekstbestanden moeten worden geopend in
: Bepaal het gedrag van Marked wanneer een link waarop in een voorbeeldvenster wordt geklikt, naar een lokaal tekstbestand leidt.

Bewerk nieuwe bestanden automatisch
: Wanneer u de opdracht "Nieuw bestand" gebruikt, wordt met deze optie automatisch het gemaakte bestand geopend in de door u gekozen externe editor.

Afbeeldingseditor
: Selecteer een applicatie die u wilt openen wanneer u met de rechtermuisknop op een lokale afbeelding klikt en "Afbeelding bewerken" selecteert.

Afbeeldingsannotatie/opmaakeditor
: Selecteer een applicatie die u wilt openen wanneer u met de rechtermuisknop op een lokale afbeelding klikt en "Afbeelding annoteren" is geselecteerd.

Als er geen editor is gekozen, presenteert Marked een menu met geïnstalleerde applicaties wanneer u bewerkt of annoteert. Het menu bevat veelgebruikte Markdown-, afbeeldings- en annotatiehulpmiddelen die u op uw Mac kunt vinden, een **Andere…**-optie om een app te kiezen uit `/Applications`, en **Gebruik deze app altijd** (standaard ingeschakeld) om uw keuze als standaard op te slaan. Gebruik de knop Wissen (cirkel met een X) naast elk Kies-besturingselement in {% prefspane Apps %} om een selectie te verwijderen en terug te keren naar de kiezer.

### Applicatiespecifieke instellingen [application-specific-settings]

Toon standaard opmerkingen en annotaties
: Indien aangevinkt, worden aantekeningen gemaakt in de documenten Scrivener, Fountain, Word en CriticMarkup gemarkeerd weergegeven in het voorbeeld. Haal het vinkje weg om volledig te verbergen. Deze kunnen ook worden omgeschakeld tijdens het lezen van een document vanuit het menu {% appmenu Gear, Proofing ({{ctrl}}{{cmd}}C)%}.
: Wanneer opmerkingen zijn ingeschakeld, verschijnen opmerkingen en voetnoten in een zijbalk. Als u de muisaanwijzer op een opmerking plaatst, wordt naar de plaats in het document verwezen waar deze voorkomt.

#### Hookmark [hookmark]

Los hook:// urls in afbeeldingen/links op
: Marked kan URL's lezen die door Hookmark zijn gemaakt en deze omzetten in hun pad op schijf.

#### Leanpub/GitBook [leanpubgitbook]

Schakel Leanpub-ondersteuning in
: Interpreteer bestanden met de naam `Book.txt` als indexbestanden en hanteer de speciale Leanpub-syntaxis.

Schakel GitBook-ondersteuning in
: Interpreteer bestanden met de naam `SUMMARY.md` als indexbestanden voor GitBook-documentatie.

#### DocC [docc]

[(Info on DocC Support)](DocC_Support.html)

Los DocC-afbeeldingsreferenties op
: Los in een `.docc` documentatiecatalogus extensieloze `![](ImageName)` verwijzingen op naar afbeeldingen in de catalogus `Resources` map, inclusief `~dark` en `@2x` varianten.

Los donkere en @2x afbeeldingsvarianten op
: Voor lokale afbeeldingen met een bestandsextensie (`images/icon.png`), detecteert u begeleidende `~dark` en `@2x` bestanden in dezelfde map en verzendt u responsieve `<picture>` markup. Werkt in elk Markdown of HTML document, niet alleen in DocC-catalogi. Zie [Image Variants](Image_Variants.html).

#### MarsEdit [marsedit]

Voeg de titel van het bericht toe als H1-kop
: Gebruik de titel van het geselecteerde bericht als Markdown header.

Toon metadata als tabel
: Indien ingeschakeld, worden metagegevens zoals categorieën en titels weergegeven als een Markdown tabel in het voorbeeld.

#### Mappen [folders]

Bekijk alleen een voorbeeld van deze extensies
: Bij het openen van een map zoekt Marked naar het meest recent gewijzigde document, standaard met extensies zoals `md`, `mmd` en `html`.

Folder preview extensions
: De extensies waar Marked naar zoekt bij het openen van een map. Beschikbaar wanneer **Bekijk alleen een voorbeeld van deze extensies** aan staat. De lijst hier overschrijft de standaard.

#### Scrivener [scrivener]

[(Info on Scrivener Support)](Scrivener_Support.html)

Voeg documenttitels toe als koppen
: Parseer de titel van pagina's en geneste pagina's om hiërarchische Markdown headers te maken.

Add compile metadata when missing
: Wanneer een Scrivener-project geen `metadata` document of bestaande MultiMarkdown header heeft, zet u Titel en Auteur vóór de compileerinstellingen van het project (`Settings/compile.xml`).

Open .scriv-bestanden in Scrivener wanneer ze worden geopend in Marked
: Wanneer een Scrivener document wordt geopend in Marked, wordt het automatisch ook geopend in Scrivener.

Uitgaan van Markdown-opmaak
: Behandel binderdocumenten als Markdown geschreven in Scrivener (getypte lijsten, tabellen, hekjes, lege regels tussen alinea's) in plaats van alleen in de Scrivener rich-text-structuur.

Scrivener-returns behandelen als
: Hoe Return in Scrivener te interpreteren bij conversie naar Markdown. **Automatisch** volgt **Uitgaan van Markdown-opmaak**: zachte regeleinden als Markdown wordt aangenomen, alinea-einden als dat niet het geval is. **Zachte regeleinden (regels samenvoegen)** voegen opeenvolgende Returns samen tot zachte regeleinden binnen een alinea (een lege regel begint een nieuwe alinea; afhankelijk van **Bewaar regeleinden in alinea's**). **Alinea-einden (gescheiden houden)** houden elke Return als een Markdown-alinea. Pijptabellen en omheinde codeblokken blijven onaangetast.

#### Word [word]

[(Informatie over Microsoft Word)](Microsoft_Word.html)

Convert change tracking ↔ CriticMarkup
: Indien ingeschakeld, wordt het bijhouden van wijzigingen in Word-documenten geconverteerd naar CriticMarkup bij het importeren, en wordt CriticMarkup geconverteerd naar het bijhouden van wijzigingen in Word bij het exporteren van DOCX bestanden.

Custom Word Styles folder
: Klik op **Open Custom Word Styles Folder…** om de map te openen waarin Marked zoekt naar aangepaste DOCX-exportstijlen (`~/Library/Application Support/Marked/Custom Word Styles/` in Direct- en Setapp-builds). In de Mac App Store-build kan Marked eerst om toegang vragen en onthoudt die map daarna. Zie [Working with DOCX](Working_With_DOCX.html#adding-custom-export-styles).

#### Tree Outliner [tree-outliner]

[(Informatie over Tree Outliner)](Tree_Outliner.html)

Koppen tot en met niveau
: De documenttitel is kop 1. Overzichtsniveaus blijven koppen tot dit niveau, en diepere knopen worden geneste lijsten. Notities worden alinea's. Wordt gebruikt wanneer **Tree Outliner-overzichten** uit staat onder **Insluiten als zeemeermin-mindmaps**.

#### Mindmaps en overzichten [MindMapsOutlines]

Insluiten als zeemeermin-mindmaps
: Elk selectievakje bestuurt één inbegrepen formaat. Wanneer **aan** wordt het opgenomen bestand geconverteerd naar een Mermaid-mindmapdiagram (opgeruimde boomstructuur). Wanneer **uit**, gebruikt Marked het alternatief voor dat formaat.
: **Mind maps (iThoughts)** — iThoughts X (.itmz), MindManager (.mmap), FreeMind (.mm). Indien ingeschakeld: Mermaid-mindmap. Indien uitgeschakeld: iThoughts sluit de voorbeeldafbeelding in; MindManager en FreeMind converteren naar geneste Markdown lijsten.
: **FerventMind-bestanden** (.fvmd). Indien ingeschakeld: Mermaid-mindmap. Indien uitgeschakeld: de `preview.png` van de kaart. Zie [FerventMind](FerventMind.html).
: **OPML bestanden** (.opml). Indien ingeschakeld: Mermaid-mindmap. Indien uitgeschakeld: geneste Markdown lijst.
: **OmniOutliner-omtrekken** (.ooutline). Indien ingeschakeld: Mermaid-mindmap. Indien uitgeschakeld: geneste Markdown lijst (of checklist indien van toepassing).
: **Fiets contouren**. Indien ingeschakeld: Mermaid-mindmap. Indien uitgeschakeld: geneste Markdown-lijst. Zie [Bike](Bike.html).
: **Tree Outliner-overzichten** (.treeoutline). Indien ingeschakeld: Mermaid-mindmap. Indien uitgeschakeld: Markdown-koppen en -lijsten. Zie [Tree Outliner](Tree_Outliner.html).

#### Markdownifier [markdownifier]

Gebruik inlinelinks
: Na het converteren van een webpagina naar Markdown, converteert u links in verwijzingsstijl naar inline `[text](url)`-indeling.
