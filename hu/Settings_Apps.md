<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

A {% prefspane Apps %} opciói:

(Lásd: [További alkalmazástámogatás](Additional_Application_Support.html))

![Beállítások: Alkalmazások][1]

[1]: images/screenshots/preferences-Apps.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Külső szerkesztők [external-editors]

Szövegszerkesztő
: Válasszon ki egy szövegszerkesztőt, amely az {% kbd cmd E %} beírásakor fogadja az aktuális dokumentumot.

A szövegfájlokra mutató hivatkozásoknak meg kell nyílniuk
: Meghatározza a Marked viselkedését, amikor az előnézeti ablakban egy hivatkozásra kattintva helyi szövegfájlhoz vezet.

Az új fájlok automatikus szerkesztése
: Az "Új fájl" parancs használatakor ez az opció automatikusan megnyitja a létrehozott fájlt a választott külső szerkesztőben.

Képszerkesztő
: Válassza ki azt az alkalmazást, amely megnyílik, ha a helyi képre jobb gombbal kattint, és a „Kép szerkesztése” lehetőséget választja.

Képannotáció/jelölőszerkesztő
: Válasszon ki egy alkalmazást, amely megnyílik, ha a helyi képre jobb gombbal kattint, és a „Kép megjegyzése” van kiválasztva.

Ha nincs kiválasztva szerkesztő, a Marked megjeleníti a telepített alkalmazások menüjét, amikor szerkeszti vagy megjegyzéseket fűz. A menüben megtalálhatók a Mac számítógépen található általános Markdown, kép és annotációs eszközök, az **Egyéb…** opció, amellyel bármelyik alkalmazást kiválaszthatja az `/Applications` közül, és a **Mindig használja ezt az alkalmazást** (alapértelmezés szerint engedélyezve van), hogy elmentse választását alapértelmezettként. A kijelölés eltávolításához és a kiválasztóhoz való visszatéréshez használja a törlés gombot (körbe X-szel) a {% prefspane Apps %}-ben szereplő Válasszon vezérlőelemek mellett.

### Alkalmazás-specifikus beállítások [application-specific-settings]

Alapértelmezés szerint a megjegyzések és megjegyzések megjelenítése
: Ha be van jelölve, a Scrivener, Fountain, Word és CriticMarkup dokumentumokban készített megjegyzések kiemelve jelennek meg az előnézetben. Törölje a jelölést a teljes elrejtéshez. Ezek a {% appmenu Gear, Proofing ({{ctrl}}{{cmd}}C)%} menüből egy dokumentum olvasása közben is átkapcsolhatók.
: Ha a megjegyzések engedélyezve vannak, a megjegyzések és lábjegyzetek az oldalsávon jelennek meg. Ha egy megjegyzés fölé viszi az egeret, az arra mutat, hogy a megjegyzés hol található a dokumentumban.

#### Hookmark [hookmark]

Oldja fel a hook:// URL-eket a képekben/linkekben
: A Marked be tudja olvasni a Hookmark által létrehozott URL-eket, és feloldja azokat a lemezen lévő elérési útjukra.

#### Leanpub/GitBook [leanpubgitbook]

Leanpub támogatás engedélyezése
: A `Book.txt` nevű fájlokat indexfájlként értelmezi, és speciális Leanpub szintaxist kezel.

Engedélyezze a GitBook támogatást
: A `SUMMARY.md` nevű fájlokat indexfájlként értelmezi a GitBook dokumentációhoz.

#### DocC [docc]

[(Információ a DocC támogatásról)](DocC_Support.html)

DocC képhivatkozások feloldása
: A `.docc` dokumentációkatalógusban oldja meg a kiterjesztések nélküli `![](ImageName)` hivatkozásokat a `Resources` katalógus mappájában található képekre, beleértve a `~dark` és `@2x` változatokat.

Sötét és @2x képváltozatok feloldása
: A (`images/icon.png`) fájlkiterjesztésű helyi képeknél észleli a `~dark` és `@2x` kísérőfájlokat ugyanabban a mappában, és érzékeny `<picture>` jelölést bocsát ki. Bármilyen Markdown vagy HTML dokumentumban működik, nem csak a DocC katalógusokban. Lásd: [Képváltozatok](Image_Variants.html).

#### MarsEdit [marsedit]

Adja meg a bejegyzés címét H1 címsorként
: Használja a kiválasztott bejegyzés címét Markdown fejlécként.

Metaadatok megjelenítése táblázatként
: Ha engedélyezve van, a metaadatok, például a kategóriák és a címek Markdown táblázatként jelennek meg az előnézetben.

#### Mappák [folders]

Csak ezeket a bővítményeket tekintse meg
: Mappa megnyitásakor a Marked a legutóbb módosított dokumentumot keresi, alapértelmezés szerint a következő kiterjesztéssel: `md`, `mmd` és `html`.

Mappa előnézeti bővítmények
: Azok a kiterjesztések, amelyeket a Marked mappa megnyitásakor keres. Akkor érhető el, ha a **Csak ezeket a bővítményeket tekintse meg** be van kapcsolva. Az itt található lista felülírja az alapértelmezettet.

#### Scrivener [scrivener]

[(Információ a Scrivener támogatásáról)](Scrivener_Support.html)

Adja meg a dokumentumok címét címsorként
: Az oldalak és a beágyazott oldalak címének elemzése hierarchikus Markdown fejlécek létrehozásához.

Ha hiányzik, adja hozzá a fordítási metaadatokat
: Ha egy Scrivener projektnek nincs `metadata` dokumentuma vagy meglévő MultiMarkdown fejléce, fűzze hozzá a Címet és a Szerzőt a projekt fordítási beállításaiból (`Settings/compile.xml`).

.scriv fájlok megnyitása Scrivener kifejezéssel, ha Marked
: Ha egy Scrivener dokumentumot a Marked alkalmazásban nyit meg, akkor automatikusan nyissa meg a Scrivenerben is.

Markdown formázás feltételezése
: Kezelje az iratgyűjtő dokumentumokat a Scrivenerben írt Markdownként (gépelt listák, táblázatok, kerítések, üres sorok a bekezdések között), nem csupán a Scrivener formázott szövegszerkezeteként.

A Scrivener returneket kezelje így
: A Return értelmezése a Scrivenerben Markdownná alakításkor. Az **Automatikus** a **Markdown formázás feltételezése** beállítást követi: lágy sortörések, ha Markdownot feltételez, bekezdéstörések, ha nem. A **Lágy sortörések (sorok összekapcsolása)** az egymást követő Returnöket egy bekezdésen belüli lágy törésekké vonja össze (egy üres sor új bekezdést kezd; a **Megőrzi a sortöréseket a bekezdésekben** hatálya alá tartozik). A **Bekezdéstörések (külön tartani)** minden Returnt Markdown-bekezdésként tart meg. A csőtáblák és a keretezett kódblokkok érintetlenek maradnak.

#### Szó [word]

[(Tudnivalók a Microsoft Wordről)](Microsoft_Word.html)

Változáskövetés konvertálása ↔ CriticMarkup
: Ha engedélyezve van, a Word dokumentumok változáskövetése importáláskor CriticMarkup formátumba, a DOCX fájlok exportálásakor pedig a CriticMarkup Word változáskövetéssé.

Custom Word Styles folder
: Kattintson az **Open Custom Word Styles Folder…** gombra a mappa megnyitásához, ahol a Marked az egyéni DOCX-exportstílusokat keresi (`~/Library/Application Support/Marked/Custom Word Styles/` a Direct és Setapp buildeken). A Mac App Store builden a Marked először hozzáférést kérhet, majd megjegyzi azt a mappát. Lásd: [Munka DOCX-fájlokkal](Working_With_DOCX.html#adding-custom-export-styles).

#### Tree Outliner [tree-outliner]

[(Tudnivalók a Tree Outlinerről)](Tree_Outliner.html)

Címsorok eddig a szintig
: A dokumentum címe az 1. címsor. A vázlat szintjei eddig a szintig címsorok maradnak, a mélyebb csomópontok beágyazott listák lesznek. A jegyzetek bekezdések lesznek. Akkor használatos, ha a **Tree Outliner vázlatok** ki van kapcsolva a **Beágyazás sellő gondolattérképként** alatt.

#### Gondolattérképek és körvonalak [MindMapsOutlines]

Beágyazás sellő gondolattérképként
: Minden jelölőnégyzet egy mellékelt formátumot vezérel. Ha **be** van kapcsolva, a mellékelt fájl Mermaid gondolattérkép-diagrammá alakul (tidy-fa-layout). Ha **ki**, a Marked az adott formátum alternatíváját használja.
: **Gondolattérképek (iThoughts)** — iThoughts X (.itmz), MindManager (.mmap), FreeMind (.mm). Ha be van kapcsolva: Mermaid gondolattérkép. Ha ki van kapcsolva: az iThoughts beágyazza előnézeti képét; a MindManager és a FreeMind beágyazott Markdown listákká konvertál.
: **FerventMind-fájlok** (.fvmd). Ha be van kapcsolva: Mermaid-gondolattérkép. Ha ki van kapcsolva: a térkép `preview.png` képe. Lásd: [FerventMind](FerventMind.html).
: **OPML fájlokat** (.opml). Ha be van kapcsolva: Mermaid gondolattérkép. Ha ki: beágyazott Markdown lista.
: **OmniOutliner körvonalai** (.ooutline). Ha be van kapcsolva: Mermaid gondolattérkép. Ha ki van kapcsolva: beágyazott Markdown lista (vagy ellenőrző lista, ahol van).
: **Kerékpár körvonalai**. Ha be van kapcsolva: Mermaid-gondolattérkép. Ha ki: beágyazott Markdown-lista. Lásd: [Bike](Bike.html).
: **Tree Outliner vázlatok** (.treeoutline). Ha be van kapcsolva: Mermaid-gondolattérkép. Ha ki: Markdown-címsorok és -listák. Lásd: [Tree Outliner](Tree_Outliner.html).

#### Markdownifier [markdownifier]

Használjon beépített hivatkozásokat
: Miután egy weboldalt Markdownná alakított, a hivatkozási stílusú hivatkozásokat soron belüli `[text](url)` formátumba alakítja.
