# <%= @title %>

{% apponly div %}
*A dokumentáció legfrissebb verziójához keresse fel az [online verziót][help].*
{% endapponly %}

**Mindenképpen nézze meg a [Marked oktatóvideók](https://www.youtube.com/playlist?list=PLNoOPRHOBV0ptk_ka386xltm3VyVw6QgZ) növekvő gyűjteményét.**

## Mi az a Markdown? [whats-markdown]

[daringfireball]: http://daringfireball.net/projects/markdown/basics
[mmd5]: https://fletcher.github.io/MultiMarkdown-5/
[mdguide]: https://www.markdownguide.org/
[help]: http://markedapp.com/help/

A Markdown egy egyszerű szimbólumokat használó alapvető jelölőnyelv, amely lehetővé teszi HTML írását (és más formátumokba exportálását) egyszerű szintaxissal, például `*italics*` és `**bold**`. A Markdownt John Gruber hozta létre, és gyorsan a webes publikálás, a jegyzetelés, sőt a könyvkiadás de facto szabványává válik. Lehetővé teszi, hogy egy csomó eszköztár és formázási babrálás nélkül írjon, csak a szavakat írja le, és hagyja, hogy a processzorok (például a Marked) kezeljék a stílust és a formázást.

A Marked együttműködik a GitHub Flavored Markdown (GFM), CommonMark, Kramdown és MultiMarkdown szoftverekkel, és több változat szintaxisát is feldolgozhatja előnézethez (kibővíthető úgy, hogy szinte bármilyen processzorral működjön, amire szüksége van, beleértve a Textile-t, a reStructuredText-et, a Wikitextet és egyebeket). Mivel Ön itt van, valószínűleg tudja, mi legalább az egyik jelölőnyelv. Ha nem, kezdje el John Gruber [Markdown Basics][daringfireball] oldalán, nézze meg a [MarkdownGuide.org][mdguide] oldalt. A Marked teljes Markdown szintaktikai útmutatót tartalmaz a súgó menüben.

A [Markdown Dingus](x-marked-3://dingus) segítségével kísérletezhet a Markdown által támogatott különböző változataival.

## Mi az a Marked? [whats-marked]

A Marked egy élő Markdown előnézeti alkalmazás macOS-hez --- egy szerkesztőfüggetlen (Multi)Markdown-előnézeti alkalmazás, amely figyeli a fájl módosításait, és minden mentéskor frissíti az előnézetet. A formázás részleteinek szétválasztása és automatizálása lehetővé teszi, hogy többet összpontosítson az írásra és kevésbé a prezentációra, miközben továbbra is figyelemmel kíséri a végterméket.

A beállítási munkafolyamatokról és a szerkesztő-specifikus gyorsindításokról lásd: [Élő Markdown-előnézet Macen](Live_Markdown_Preview_on_Mac.html). A termék rövidebb áttekintéséért látogasson el a [markedapp.com/markdown-preview]( https://markedapp.com/markdown-preview/).

A Marked bármely helyileg elérhető fájllal működik, beleértve az iCloud dokumentumokat is. Csak húzzon egy szöveges dokumentumot bármelyik szerkesztőből a Markedre, és az HTML-előnézetként jeleníti meg, és elkezdi figyelni a változásokat, és írás közben frissíti az előnézetet. Még [többfájlos dokumentumokat](Multi-File_Documents.html) is is fel tud dolgozni egy alapvető „include” szintaxis használatával, vagy Scrivener, Leanpub és mmd_merge indexformátumokból.

A Marked további funkciókkal rendelkezik, beleértve a szószámlálást és más dokumentumstatisztikát, képes más alkalmazások fölött lebegni, vagy elhalványulni a háttérben, és számos jól kidolgozott stílusban megjelenítheti a munkáit. Nyomtathat, vagy PDF, Word dokumentumok, teljes HTML-dokumentumok (stílusok és képek) formájában, vagy HTML-forrás- vagy RTF-adatokat másolhat a vágólapra egy billentyűleütéssel. A Marked rendelkezik egy AppleScript-szótárral és egy [URL-kezelővel](URL_Handler.html) is, amelyek megkönnyítik a munkafolyamatba való integrálását.

Igen, és működik egy csomó kedvenc alkalmazásával: szövegszerkesztőkkel a Vimtől és az Emacs-től a Sublime Text és TextMate-ig, Markdown szerkesztők, mint a MultiMarkdown Composer, Byword és iA Writer, még olyan alkalmazások is, amelyekre talán nem is számít, mint például az Ulysses, a Scrivener, a VoodooPad, a MarsEdit és még sok más.

## Felhasználási példa [example-uses]

A Marked bármely szövegszerkesztőt Markdown-kompatibilis szerkesztővé változtat. Az előnézet mindig elérhető, és munka közben frissül.

* Ha kedvenc szerkesztője nem kínál élő Markdown előnézetet, nyissa meg a dokumentumot, amelyen dolgozik, a Marked alkalmazásban, és tegye az ablakot oldalra lebegő módba a teljes értékű Markdown írási élmény érdekében.
* Szeret írni vagy blogolni MacVim vagy más terminál alapú szerkesztőben? Most már van egy szinkronizált Markdown előnézete munka közben.
* A Marked a meglévő Markdown előnézeten felül és azon túlmenően is kínál megjelenítési lehetőségeket, és ehelyett használható teljes szószám és dokumentumstatisztika, írási javaslatok biztosítására, és még a Markdown formázási hibáinak kiemelésére is.
* A Marked szerkesztő nélkül is használható. Csak húzza a Markdown fájlokat az ikonra az előnézetük megtekintéséhez, kinyomtatásához és PDF, DOC, RTF vagy HTML forráskódba exportáláshoz. A Marked **megnyithat `.rtf` és `.rtfd` fájlokat** is forrásdokumentumként ([RTF és RTFD támogatás](RTF_Support.html)).
* Az automatikus mentést végző alkalmazásokban az előnézet minden segítség nélkül lépést tart az írással. Használja bármelyik szerkesztővel... vagy az összes* szerkesztővel.
* Könyvet írni? A Marked több fájlt is összeállíthat a munkája teljes előnézetéhez, és még a mellékelt fájlok változásait is meg tudja nézni, és minden mentéskor frissíti a fő dokumentumot. Akár egy egész mappát is meg tud nézni a változások miatt, és automatikusan átváltja az előnézetet az éppen frissített fájlra. Ha készen áll, közzéteheti EPUB, DOCX vagy TextBundle formátumban.
* AI kódoló platformmal dolgozik? Nyisson meg egy tervet vagy dokumentációs mappát a Marked alkalmazásban, és amikor a mappában lévő Markdown fájl megváltozik, a Marked megjeleníti azt, és automatikusan a legutóbbi szerkesztés pontjáig görget. A Marked Sellő diagramokat jelenít meg, és mindenféle kiterjesztett szintaxist képes kezelni. Kövesse nyomon a terveket és a dokumentációt munka közben, anélkül, hogy váltana a fájlok között.