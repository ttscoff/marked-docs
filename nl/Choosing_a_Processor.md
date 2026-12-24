# <%= @title %>

Marked kan hetzelfde bestand voorvertonen met verschillende ingebouwde Markdown-processors. Elke processor maakt een andere afweging tussen de **schrijfworkflow** (boeken, blogs, GitHub-README's) en **uitvoercontrole** (ID's, klassen, metadata). De standaard kies je in {% prefspane Processor %}; je kunt de processor ook per document overschrijven.

Als je één processor wilt die de functies dekt waarvoor mensen meestal de andere kiezen, begin dan met **Apex**. In Marked draait Apex in de uniforme modus, zodat één document de gewoonten van CommonMark en GitHub Flavored Markdown kan combineren met functies van MultiMarkdown en Kramdown. Apex heeft ook uitgebreide configuratieopties voor syntax, citaten, indexen en gerelateerde uitvoer.

Deze pagina vat samen hoe de ingebouwde processors verschillen. Voor de syntaxdetails zie je [Apex (bèta)](Apex.html) en de referentiepagina's onder **Help → Markdown Referentie** (bijvoorbeeld [MultiMarkdown v5-specificatie](MultiMarkdown_v5_Spec.html), [Kramdown-specificatie](Kramdown_Spec.html), [CommonMark-specificatie](CommonMark_Spec.html), [Discount GFM-specificatie](Discount_GFM_Spec.html)).

---

## Apex (bèta) [apex]

**Beste keuze voor:** de meeste documenten. Apex is de eerste keuze als je de syntax van de ene processor niet wilt opgeven om die van een andere te gebruiken.

W> **Apex-ondersteuning in Marked is in bèta.** Het gedrag kan nog veranderen naarmate de integratie verder uitrijpt.

Apex is een **uniforme Markdown-processor**. In Marked doet Apex vrijwel alles wat de andere processors doen, tegelijk: CommonMark en GitHub Flavored Markdown, MultiMarkdown en Kramdown-functies zijn samen beschikbaar. In Marked zet je Apex niet om naar een aparte CommonMark-modus of Kramdown-modus.

Zie [Apex (bèta)](Apex.html) voor de syntax die Marked dagelijks gebruikt, en de [Apex-wiki](https://github.com/ApexMarkdown/apex/wiki) voor de volledige upstream-documentatie.

### Sterke punten [strengths-apex]

- **Eén document, meerdere varianten:** afgeschermde code, takenlijsten, doorhalingen en GFM-tabellen staan naast voetnoten, afkortingen, metadata, definitielijsten, wiskunde en attributenlijsten.
- **Metadata en citaten:** YAML-frontmatter, MultiMarkdown-koppen `Key: Value` en Pandoc-titelblokken worden herkend. Waarden kun je invoegen met `[%key]`. Citaten en bibliografieën worden ondersteund, inclusief de stijlen Pandoc `[@key]` en MultiMarkdown `[#key]`.
- **Uitvoercontrole:** inline attributenlijsten in Kramdown-stijl (`{: #id .class}`), attributen in Pandoc-stijl (`{#id .class}`), spans tussen haken en afgeschermde divs.
- **Gemakken van Marked:** callouts, Critic Markup en inhoudsopgavemarkeringen werken in de voorvertoning.

### Configuratie [apex-configuration]

Apex heeft **uitgebreide configuratieopties**. Als Apex de standaardprocessor is, open je **Apex configureren** vanuit {% prefspane Processor %} om syntaxfuncties aan of uit te zetten en om citatiebestanden, bibliografiestijl, indexen, tabellen, callouts en toegankelijkheidsopties in te stellen. Die instellingen gelden alleen voor Apex. Zie [Apex-configuratie](Apex_Configuration.html).

Je kunt de processor ook per document overschrijven met metadata zoals `Processor: apex`.

### ID's en handmatige koppen [apex-ids]

- Automatisch gegenereerde kop-ID's zijn standaard **kleine letters, gescheiden door koppeltekens**, dezelfde algemene stijl als GitHub. Andere ID-formaten staan op de Apex-wikipagina over [Header IDs](https://github.com/ApexMarkdown/apex/wiki/Header-IDs).
- Handmatige kop-ID's kunnen de afsluitende vorm van MultiMarkdown gebruiken, `## Headline Text [my-id]`, of attribuutvormen zoals `## Headline Text {#my-id}` en `## Headline Text {: #my-id}`.

### Wanneer je iets anders kiest [when-to-pick-something-else-apex]

Kies een processor met één variant als je dat smallere gedrag nodig hebt en de gecombineerde functieset van Apex niet wilt. Voor de nauwste overeenkomst met alleen de huidige parser van GitHub gebruik je **CommonMark (GFM)**. Voor een klassieke Markdown-engine met een kleinere set extensies gebruik je **Discount**.

---

## MultiMarkdown (v5) [multimarkdown-v5]

**Beste keuze voor:** lange proza, academisch of technisch schrijven, en alles wat leunt op **metadata**, **citaten** en **MultiMarkdown-specifieke** functies.

Marked wordt geleverd met **MultiMarkdown 5** (zie de [MultiMarkdown-gebruikershandleiding](https://fletcher.github.io/MultiMarkdown-5/) voor de upstream-documentatie). Gebruik Apex voor functies uit v6 en v7.

### Sterke punten [strengths]

- **Verhalende documenten met veel verwijzingen:** voetnoten, bibliografie en citaten, en tabellen zijn eersteklas.
- **Metadata:** standaard MultiMarkdown-metadatablokken (koppen `Key: Value`), plus **transclusie** en andere MMD-gemakken uit de v5-handleiding.
- **Metadatavervanging:** sleutels uit metadata kun je in de tekst invoegen met vervanging in de stijl `[%key]`, zodat titels, auteursnamen en vergelijkbare waarden synchroon blijven met de kop.
- **Tabellen, afbeeldingen en kruisverwijzingen:** afgestemd op de functies die voor MultiMarkdown 5 zijn gedocumenteerd.

### ID's en handmatige koppen [ids-and-manual-headings]

- Kop-ID's worden zo **genormaliseerd** dat er meestal **kleine letters, aaneengeschakelde** slugs ontstaan (geen spaties: de woorden lopen in elkaar over).
- Voor **handmatige kop-ID's** gebruikt MultiMarkdown de vorm `## Headline Text [my-id]` (de identificatie tussen haken na de koptekst).

### Wanneer je iets anders kiest [when-to-pick-something-else]

Als je MultiMarkdown-functies **en** takenlijsten in GitHub-stijl of Kramdown-attributenlijsten in hetzelfde document wilt, begin dan met **Apex**. Als je takenlijsten in **GitHub-stijl** en het exacte gedrag van de huidige parser van GitHub nodig hebt, kies dan **CommonMark (GFM)**. Als je **gedetailleerde HTML-klassen en -ID's** op willekeurige elementen nodig hebt, overweeg dan **Kramdown**.

---

## Kramdown [kramdown]

**Beste keuze voor:** documenten waarin je **precieze controle over de HTML-uitvoer** wilt: eigen **klassen**, **ID's** en attributen, zodat je CSS specifieke blokken en spans kan aanspreken.

De [kramdown-syntaxreferentie](https://kramdown.gettalong.org/syntax.html) is de gezaghebbende gids.

### Sterke punten [strengths-2]

- **Grotendeels compatibel** met gewoonten in MultiMarkdown-stijl voor dagelijks Markdown, en voegt eigen extensies toe.
- **Inline- en blokattributenlijsten (IAL's):** koppel `{: #id .class key="value"}` aan alinea's, koppen, codeblokken, links, afbeeldingen en meer. Ideaal voor sites in Jekyll-stijl en eigen stylesheets.
- **Kop-ID's:** kramdown normaliseert automatisch gegenereerde kop-ID's naar **kleine letters, gescheiden door koppeltekens** (bijvoorbeeld `my-section-title`). Voor **handmatige ID's** gebruik je de vorm `{#id}` na de koptekst, bijvoorbeeld Setext: `My Section {#my-section}` en daarna de onderstreping, of ATX: `# My Section {#my-section}` (zie de [headers](https://kramdown.gettalong.org/syntax.html#headers) van kramdown voor de exacte plaatsing en IAL-regels).
- **Definitielijsten, voetnoten, slimme typografie, wiskundeblokken:** een rijke functieset voor publicatiepijplijnen die meer nodig hebben dan «gewoon» Markdown.

### Wanneer je iets anders kiest [when-to-pick-something-else-2]

Als je de attributenlijsten van Kramdown **en** GitHub-takenlijsten of MultiMarkdown-metadata in hetzelfde document wilt, begin dan met **Apex**. Als je vertrouwt op metadatavervanging die **alleen bij MultiMarkdown** hoort (`[%key]`) of op MMD-specifieke citatieworkflows, is **MultiMarkdown** wellicht geschikter. Voor **README's en repositorydocumentatie** die online met GitHub moeten overeenkomen, ligt **CommonMark (GFM)** meestal dichterbij.

---

## CommonMark (GitHub Flavored Markdown / cmark-gfm) [commonmark-github-flavored-markdown-cmark-gfm]

**Beste keuze voor:** **README-bestanden**, **issue- of PR-beschrijvingen** en **projectdocumentatie** die zo dicht mogelijk bij het **huidige Markdown-gedrag van GitHub** moeten liggen.

Marked gebruikt een engine die op **GFM** is gericht (cmark-gfm). De formele specificatie is de [GitHub Flavored Markdown Spec](https://github.github.com/gfm/), gebouwd op [CommonMark](https://commonmark.org/).

### Sterke punten [strengths-3]

- **Dichtste overeenkomst met GitHub:** tabellen, doorhalingen, takenlijstitems, afgeschermde codeblokken met taaltags en autolinks gedragen zich als de moderne GitHub-weergave.
- **Eenduidig parsen:** CommonMark definieert blok- en inline-voorrang en lijstregels precies. In sommige randgevallen is dat strenger dan het «klassieke» gedrag van Markdown.pl, maar **voorspelbaarder** zodra je de regels kent.
- **Praktisch bij afgebroken tekst:** alinea- en lijstregels zijn gemaakt om goed te werken met hard afgebroken proza (zie de specificatiesecties over luie voortzettingen en lijsten).

### Kop-ID's [header-ids]

Automatisch gegenereerde kopankers zijn meestal **kleine letters, gescheiden door koppeltekens**, in lijn met de gebruikelijke slugging in GitHub-stijl.

### Wanneer je iets anders kiest [when-to-pick-something-else-3]

Als je Markdown in GitHub-stijl **en** MultiMarkdown-metadata, citaten of Kramdown-attributenlijsten wilt, begin dan met **Apex**. GFM alleen reproduceert die workflows niet. Voor boeken, scripties of zware metadata gebruik je **MultiMarkdown** of **Kramdown**, afhankelijk van het geval.

---

## Discount [discount]

**Beste keuze voor:** een **snelle processor in C** die **klassiek Markdown** en een **oudere GitHub-functieset** volgt. Handig als je gedrag wilt dat dichter bij **oorspronkelijk Markdown** ligt, plus tabellen, voetnoten en verwante extensies, zonder het volledige CommonMark-regelboek.

Projectsite: [Discount](https://www.pell.portland.or.us/~orc/Code/discount/).

### Sterke punten [strengths-4]

- **Tabellen in de stijl van PHP Markdown Extra** en veel extensies (voetnoten, afgeschermde code indien ingeschakeld, enzovoort; zie Markeds [Discount GFM-specificatie](Discount_GFM_Spec.html) voor wat Marked inschakelt).
- **Optionele «GitHub»-extra's** in upstream Discount (bijvoorbeeld selectievakjeslijsten wanneer die met de juiste vlaggen zijn gebouwd); Marked documenteert de meegeleverde combinatie op de Discount-specificatiepagina.
- **Typografie in SmartyPants-stijl** en andere gemakken die op de Discount-site staan (hoewel alle meegeleverde processors typografiefuncties bieden).
- Filosofisch dicht bij **John Grubers Markdown** plus praktische extensies, in plaats van de volledige CommonMark-testsuite.

### Wanneer je iets anders kiest [when-to-pick-something-else-4]

Als je klassiek Markdown wilt plus de bredere functieset van de andere processors, begin dan met **Apex**. Voor **pixelnauwkeurige overeenkomst met het huidige github.com** kies je **CommonMark (GFM)**. Voor **MultiMarkdown-metadata en citaten** gebruik je **MultiMarkdown**.

---

## Snelle vergelijking [quick-comparison]

| Criterium | Apex | MultiMarkdown | Kramdown | CommonMark (GFM) | Discount |
|--------|------|---------------|--------|------------------|----------|
| **Primair gebruik** | Eén processor voor gemengde documenten | Proza, papers, boeken | Opgemaakte HTML, sites in Jekyll-stijl | README's, documenten in GitHub-stijl | Klassiek MD + extensies |
| **Citaten / metadata** | Sterk, inclusief MMD- en Pandoc-stijlen | Sterk | Via andere syntax | Nee | Nee |
| **Stijl van handmatige kop-ID's** | `## Title [id]`, `{#id}`, `{: #id }` | `## Title [id]` | `## Title {: #id }` (IAL) | Slugregels van de spec en GitHub | Geen |
| **Automatische kop-ID's** | Kleine letters met koppeltekens, standaard | Kleine letters aaneengeschakeld | Kleine letters met koppeltekens | Kleine letters met koppeltekens | Kleine letters met koppeltekens |
| **Extra attributen (klassen/ID's)** | IAL's, spans en afgeschermde divs | Beperkte MMD-mechanismen | **IAL's**, zeer sterk | Beperkt | Beperkt |
| **Configuratie** | Uitgebreide Apex-opties | Processorinstellingen van Marked | Processorinstellingen van Marked | Processorinstellingen van Marked | Processorinstellingen van Marked |

---

## Zie ook [see-also]

- [Apex (bèta)](Apex.html): syntax van de uniforme processor die Marked gebruikt
- [Apex-configuratie](Apex_Configuration.html): syntax-, citatie-, index- en andere Apex-opties
- [Settings: Processor](Settings_Processor.html): standaardprocessor en gerelateerde opties
- [Markdown Dingus](Markdown_Dingus.html): probeer processors naast elkaar in Marked
- [Custom Processor](Custom_Processor.html): sluit indien nodig je eigen toolchain aan
