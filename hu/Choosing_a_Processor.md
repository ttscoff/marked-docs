<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

A Marked ugyanazt a fájlt több beépített Markdown-processzorral is meg tudja jeleníteni. Mindegyik más kompromisszumot köt az **írási munkafolyamat** (könyvek, blogok, GitHub README-k) és a **kimenet vezérlése** (azonosítók, osztályok, metaadatok) között. Az alapértelmezettet a {% prefspane Processor %} panelen választod ki; a processzort dokumentumonként is felülírhatod.

Ha egyetlen processzort szeretnél, amely lefedi azokat a funkciókat, amelyek miatt az emberek általában a többit választják, kezdd az **Apex**-szel. A Markedben egységesített módban fut, így egy dokumentumban a CommonMark és a GitHub Flavored Markdown szokásai együtt használhatók a MultiMarkdown és a Kramdown funkcióival. Az Apexnek kiterjedt beállítási lehetőségei is vannak a szintaxishoz, a hivatkozásokhoz, az indexekhez és a kapcsolódó kimenethez.

Ez az oldal összefoglalja, miben különböznek a beépített processzorok. A szintaxis részleteihez lásd az [Apex (béta)](Apex.html) oldalt és a **Segítség → Markdown Hivatkozás** alatti referenciaoldalakat (például [MultiMarkdown v5 specifikáció](MultiMarkdown_v5_Spec.html), [Kramdown specifikáció](Kramdown_Spec.html), [CommonMark specifikáció](CommonMark_Spec.html), [Discount GFM specifikáció](Discount_GFM_Spec.html)).

---

## Apex (béta) [apex]

**A legjobb választás:** a legtöbb dokumentumhoz. Az Apex az első választás, ha nem akarod feladni az egyik processzor szintaxisát azért, hogy a másikét használd.

W> **Az Apex támogatása a Markedben béta állapotban van.** A viselkedés változhat, ahogy az integráció érik.

Az Apex egy **egységesített Markdown-feldolgozó**. A Markedben gyakorlatilag mindent megcsinál, amit a többi processzor, egyszerre: a CommonMark és a GitHub Flavored Markdown, a MultiMarkdown és a Kramdown funkciói együtt elérhetők. A Markeden belül nem váltod át az Apexet külön CommonMark-módra vagy Kramdown-módra.

A Markedben naponta használt szintaxishoz lásd az [Apex (béta)](Apex.html) oldalt, a teljes upstream dokumentációhoz pedig az [Apex wikit](https://github.com/ApexMarkdown/apex/wiki).

### Erősségek [strengths-apex]

- **Egy dokumentum, több változat:** a kerített kód, a feladatlisták, az áthúzás és a GFM-táblázatok együtt állnak a lábjegyzetekkel, a rövidítésekkel, a metaadatokkal, a definíciós listákkal, a matematikával és az attribútumlistákkal.
- **Metaadatok és hivatkozások:** a YAML front matter, a MultiMarkdown-stílusú `Key: Value` fejlécek és a Pandoc címblokkjai felismerésre kerülnek. Az értékek `[%key]` segítségével beszúrhatók. A hivatkozások és az irodalomjegyzékek támogatottak, beleértve a Pandoc `[@key]` és a MultiMarkdown `[#key]` stílusát.
- **A kimenet vezérlése:** Kramdown-stílusú soron belüli attribútumlisták (`{: #id .class}`), Pandoc-stílusú attribútumok (`{#id .class}`), szögletes zárójeles spanek és kerített divek.
- **A Marked kényelmi funkciói:** a kiemelések, a Critic Markup és a tartalomjegyzék-jelölők működnek az előnézetben.

### Beállítások [apex-configuration]

Az Apexnek **kiterjedt beállítási lehetőségei** vannak. Ha az Apex az alapértelmezett processzor, nyisd meg az **Apex beállítása** lapot a {% prefspane Processor %} panelről, hogy a szintaxisfunkciókat be- vagy kikapcsold, és megadd a hivatkozási fájlokat, az irodalomjegyzék stílusát, az indexeket, a táblázatokat, a kiemeléseket és az akadálymentességi beállításokat. Ezek a beállítások csak az Apexre vonatkoznak. Lásd: [Apex beállítások](Apex_Configuration.html).

A processzort dokumentumonként is felülírhatod olyan metaadatokkal, mint a `Processor: apex`.

### Azonosítók és kézi címsorok [apex-ids]

- Az automatikusan generált címsorazonosítók alapértelmezés szerint **kisbetűs, kötőjellel elválasztott** szavak, ugyanabban az általános stílusban, mint a GitHub. A többi azonosítóformátum az Apex wiki [Header IDs](https://github.com/ApexMarkdown/apex/wiki/Header-IDs) oldalán van dokumentálva.
- A kézi címsorazonosítók használhatják a MultiMarkdown záró formáját, a `## Headline Text [my-id]` alakot, vagy attribútumformákat, például `## Headline Text {#my-id}` és `## Headline Text {: #my-id}`.

### Mikor válassz valami mást [when-to-pick-something-else-apex]

Akkor válassz egyetlen változatú processzort, ha annak szűkebb viselkedésére van szükséged, és nem akarod az Apex kombinált funkciókészletét. Ha csak a GitHub jelenlegi elemzőjéhez a lehető legközelebb akarsz kerülni, használd a **CommonMark (GFM)** processzort. Egy klasszikus Markdown-motorhoz, kisebb bővítménykészlettel, használd a **Discount** processzort.

---

## MultiMarkdown (v5) [multimarkdown-v5]

**A legalkalmasabb a következőkhöz:** hosszú próza, tudományos vagy műszaki írás, és bármi, ami **metaadatokra**, **hivatkozásokra** és **MultiMarkdown-specifikus** funkciókra támaszkodik.

A Marked a **MultiMarkdown 5** változatot tartalmazza (az upstream dokumentációhoz lásd a [MultiMarkdown felhasználói útmutatót](https://fletcher.github.io/MultiMarkdown-5/)). A v6 és v7 funkcióihoz használd az Apexet.

### Erősségek [strengths]

- **Elbeszélő és hivatkozásokban gazdag dokumentumok:** a lábjegyzetek, az irodalomjegyzék és a hivatkozások, valamint a táblázatok első osztályúak.
- **Metaadatok:** szabványos MultiMarkdown metaadatblokkok (`Key: Value` fejlécek), valamint **transzklúzió** és egyéb MMD-kényelmi funkciók a v5-ös útmutatóból.
- **Metaadat-helyettesítés:** a metaadatok kulcsai `[%key]` stílusú helyettesítéssel beszúrhatók a törzsbe, így a címek, a szerzőnevek és a hasonló értékek szinkronban maradnak a fejléccel.
- **Táblázatok, képek és kereszthivatkozások:** összhangban a MultiMarkdown 5-höz dokumentált funkciókkal.

### Azonosítók és kézi címsorok [ids-and-manual-headings]

- A címsorazonosítók úgy vannak **normalizálva**, hogy általában **kisbetűs, összefűzött** slugok jönnek létre (szóköz nélkül: a szavak összefutnak).
- A **kézi címsorazonosítókhoz** a MultiMarkdown a `## Headline Text [my-id]` formát használja (a szögletes zárójeles azonosító a címsor szövege után).

### Mikor válassz valami mást [when-to-pick-something-else]

Ha MultiMarkdown-funkciókat **és** GitHub-stílusú feladatlistákat vagy Kramdown attribútumlistákat szeretnél ugyanabban a dokumentumban, kezdd az **Apex**-szel. Ha **GitHub-stílusú** feladatlistákra és a GitHub jelenlegi elemzőjének pontos viselkedésére van szükséged, válaszd a **CommonMark (GFM)** processzort. Ha tetszőleges elemeken **részletes HTML-osztályokra és -azonosítókra** van szükséged, fontold meg a **Kramdown** használatát.

---

## Kramdown [kramdown]

**A legjobb a következőhöz:** olyan dokumentumokhoz, ahol **pontos vezérlést szeretnél a HTML-kimenet felett**: saját **osztályok**, **azonosítók** és attribútumok, hogy a CSS konkrét blokkokat és spaneket célozhasson meg.

A mérvadó útmutató a [kramdown szintaxisreferenciája](https://kramdown.gettalong.org/syntax.html).

### Erősségek [strengths-2]

- **Többnyire kompatibilis** a MultiMarkdown-stílusú szokásokkal a mindennapi Markdownhoz, és saját bővítményeket is ad hozzá.
- **Soron belüli és blokk-attribútumlisták (IAL):** csatold a `{: #id .class key="value"}` jelölést bekezdésekhez, címsorokhoz, kódblokkokhoz, hivatkozásokhoz, képekhez és egyebekhez. Ideális Jekyll-stílusú oldalakhoz és saját stíluslapokhoz.
- **Címsorazonosítók:** a kramdown az automatikusan generált címsorazonosítókat **kisbetűs, kötőjellel elválasztott** szavakra normalizálja (például `my-section-title`). A **kézi azonosítókhoz** használd a `{#id}` formát a címsor szövege után; például Setext esetén: `My Section {#my-section}`, majd az aláhúzás, vagy ATX esetén: `# My Section {#my-section}` (a pontos elhelyezéshez és az IAL-szabályokhoz lásd a kramdown [headers](https://kramdown.gettalong.org/syntax.html#headers) oldalát).
- **Definíciós listák, lábjegyzetek, intelligens tipográfia, matematikai blokkok:** gazdag funkciókészlet olyan kiadási folyamatokhoz, amelyeknek több kell a „sima” Markdownnál.

### Mikor válassz valami mást [when-to-pick-something-else-2]

Ha a Kramdown attribútumlistáit **és** GitHub-feladatlistákat vagy MultiMarkdown-metaadatokat szeretnél ugyanabban a dokumentumban, kezdd az **Apex**-szel. Ha a **csak MultiMarkdownra jellemző** metaadat-helyettesítésre (`[%key]`) vagy MMD-specifikus hivatkozási folyamatokra támaszkodsz, a **MultiMarkdown** jobban megfelelhet. Azoknak a **README- és tárolódokumentumoknak**, amelyeknek online egyezniük kell a GitHubbal, általában a **CommonMark (GFM)** áll közelebb.

---

## CommonMark (GitHub Flavored Markdown / cmark-gfm) [commonmark-github-flavored-markdown-cmark-gfm]

**A legjobb:** **README-fájlokhoz**, **issue- vagy PR-leírásokhoz** és **projektdokumentációhoz**, amelyeknek a lehető legjobban meg kell felelniük a **GitHub jelenlegi Markdown-viselkedésének**.

A Marked **GFM**-orientált motort használ (cmark-gfm). A formális specifikáció a [GitHub Flavored Markdown Spec](https://github.github.com/gfm/), amely a [CommonMark](https://commonmark.org/) fölé épül.

### Erősségek [strengths-3]

- **A GitHubhoz legközelebbi egyezés:** a táblázatok, az áthúzások, a feladatlista-elemek, a nyelvcímkés kerített kódblokkok és az automatikus hivatkozások úgy viselkednek, mint a modern GitHub-megjelenítés.
- **Egyértelmű elemzés:** a CommonMark pontosan meghatározza a blokk- és soron belüli elsőbbséget, valamint a listasabályokat. Néhány szélső esetben szigorúbb, mint a „klasszikus” Markdown.pl viselkedése, de **kiszámíthatóbb**, ha megtanulod a szabályokat.
- **Gyakorlati a tördelt szöveghez:** a bekezdés- és listasabályok úgy készültek, hogy jól működjenek a keményen tördelt prózával (lásd a specifikáció lusta folytatásokról és listákról szóló szakaszait).

### Címsorazonosítók [header-ids]

Az automatikusan generált címsorhorgonyok jellemzően **kisbetűsek és kötőjellel elválasztottak**, összhangban a szokásos GitHub-stílusú slugképzéssel.

### Mikor válassz valami mást [when-to-pick-something-else-3]

Ha GitHub-stílusú Markdownt **és** MultiMarkdown-metaadatokat, hivatkozásokat vagy Kramdown attribútumlistákat szeretnél, kezdd az **Apex**-szel. A GFM önmagában nem reprodukálja ezeket a folyamatokat. Könyvekhez, szakdolgozatokhoz vagy sok metaadathoz használd a **MultiMarkdown** vagy a **Kramdown** processzort, ahogy az eset kívánja.

---

## Discount [discount]

**A legjobb:** egy **gyors, C-alapú** processzor, amely a **klasszikus Markdownt** és egy **régebbi GitHub-ízű** funkciókészletet követ. Akkor hasznos, ha az **eredeti Markdownhoz** közelebbi viselkedést szeretnél, plusz táblázatokat, lábjegyzeteket és kapcsolódó bővítményeket, a teljes CommonMark-szabálykönyv nélkül.

A projekt oldala: [Discount](https://www.pell.portland.or.us/~orc/Code/discount/).

### Erősségek [strengths-4]

- **PHP Markdown Extra stílusú táblázatok** és sok bővítmény (lábjegyzetek, kerített kód, ha engedélyezve van, és így tovább; hogy a Marked mit kapcsol be, azt a Marked [Discount GFM specifikációja](Discount_GFM_Spec.html) írja le).
- **Opcionális „GitHub” extrák** az upstream Discountban (például jelölőnégyzetes listák, ha a megfelelő jelzőkkel készült); a Marked az általa szállított kombinációt a Discount specifikációs oldalán dokumentálja.
- **SmartyPants-stílusú tipográfia** és egyéb kényelmi funkciók a Discount oldalán (bár a mellékelt processzorok mindegyike kínál tipográfiai funkciókat).
- Filozófiailag közel áll a **John Gruber Markdownjához**, praktikus bővítményekkel, nem pedig a teljes CommonMark tesztcsomaghoz.

### Mikor válassz valami mást [when-to-pick-something-else-4]

Ha klasszikus Markdownt szeretnél a többi processzor szélesebb funkciókészletével, kezdd az **Apex**-szel. Ha **képpontpontos egyezést szeretnél a mai github.com-mal**, válaszd a **CommonMark (GFM)** processzort. A **MultiMarkdown-metaadatokhoz és hivatkozásokhoz** használd a **MultiMarkdown** processzort.

---

## Gyors összehasonlítás [quick-comparison]

| Szempont | Apex | MultiMarkdown | Kramdown | CommonMark (GFM) | Discount |
|--------|------|---------------|--------|------------------|----------|
| **Elsődleges használat** | Egy processzor vegyes dokumentumokhoz | Próza, dolgozatok, könyvek | Formázott HTML, Jekyll-szerű oldalak | README-k, GitHub-szerű dokumentumok | Klasszikus MD + bővítmények |
| **Hivatkozások / metaadatok** | Erős, beleértve az MMD- és Pandoc-stílusokat | Erős | Más szintaxison keresztül | Nincs | Nincs |
| **Kézi címsorazonosító stílusa** | `## Title [id]`, `{#id}`, `{: #id }` | `## Title [id]` | `## Title {: #id }` (IAL) | A specifikáció és a GitHub slugszabályai | Nincs |
| **Automatikus címsorazonosítók** | Alapértelmezés szerint kisbetűs, kötőjeles | Kisbetűs, összefűzött | Kisbetűs, kötőjeles | Kisbetűs, kötőjeles | Kisbetűs, kötőjeles |
| **Extra attribútumok (osztályok/azonosítók)** | IAL-ok, spanek és kerített divek | Korlátozott MMD-mechanizmusok | **IAL-ok**, nagyon erősek | Korlátozott | Korlátozott |
| **Beállítások** | Kiterjedt Apex-beállítások | A Marked processzorbeállításai | A Marked processzorbeállításai | A Marked processzorbeállításai | A Marked processzorbeállításai |

---

## Lásd még [see-also]

- [Apex (béta)](Apex.html): a Markedben használt egységesített processzor szintaxisa
- [Apex beállítások](Apex_Configuration.html): szintaxis-, hivatkozás-, index- és egyéb Apex-beállítások
- [Beállítások: Processzor](Settings_Processor.html): alapértelmezett processzor és kapcsolódó beállítások
- [Markdown Dingus](Markdown_Dingus.html): a processzorok kipróbálása egymás mellett a Markedben
- [Egyedi processzor](Custom_Processor.html): szükség esetén a saját eszközlánc beillesztése
