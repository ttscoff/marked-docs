<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

A {% prefspane Processor %} opciói:

![Beállítások: Processzor][1]

[1]: images/screenshots/preferences-Processor.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Feldolgozás Markdown -val [process-markdown-with]

Alapértelmezett processzor
: A CommonMark processzort részesítik előnyben a GitHub-felhasználók, a MultiMarkdown ideális az íróknak, a Discount és a Kramdown pedig speciális célokat szolgál. Az **Apex (béta)** lefedi azokat a funkciókat, amelyekért általában a CommonMarkot, a GitHub Flavored Markdownt, a MultiMarkdownt vagy a Kramdownt választják. Lásd: [Apex (béta)](Apex.html). A Marked kompenzálja a szintaxis közötti különbségeket. További információkért lásd a __Súgó->Megjelölési hivatkozás__ részt.

Apex beállítások
: Ha az **Apex (béta)** az alapértelmezett processzor, kattintson a **Configure Apex** gombra a szintaxis, a hivatkozási fájlok és az indexbeállítások megadásához. Lásd: [Apex beállítások](Apex_Configuration.html).

Custom Szabályok
: Kattintson a Custom Szabályok gombra a Szabályszerkesztő megnyitásához, ahol az illeszkedési feltételek alapján különböző feldolgozókat és dokumentum-átalakításokat adhat meg. A részletekért lásd: [Egyéni processzor](Custom_Processor.html).

Teljes lemezhozzáférés
: Kattintson a **Grant** gombra, hogy engedélyt adjon a Markednek a homokozón kívüli fájlok olvasására, ha egyéni processzorokat vagy más olyan funkciókat használ, amelyek szélesebb fájlhozzáférést igényelnek.

A processzorok közötti különbségek felfedezéséhez tekintse meg a [Markdown Dingus](Markdown_Dingus.html) részt.

### HTML [html]

Hozzon létre azonosítókat a címsorokon
: Fejlécazonosítókat generál a h1-h6 címke tartalma alapján.

Használjon véletlenszerű lábjegyzet-azonosítókat
: Véletlenszerű lábjegyzetazonosítókat generál az ütközések elkerülése érdekében, amikor több dokumentum jelenik meg egy oldalon.

Markdown feldolgozása a HTML kifejezésen belül
: Alapértelmezés szerint a HTML-címkéken belüli Markdown általában figyelmen kívül marad. Ez az opció arra kényszeríti a Markedet, hogy folytassa a feldolgozást a blokkelemeken belül. Vegye figyelembe, hogy bizonyos jelölések problémákat okozhatnak.

### Renderelés [rendering]

Megőrzi a sortöréseket a bekezdésekben
: Tartsa tiszteletben a bekezdésszöveg sortöréseit, és az előző sorral való összefűzés helyett kemény törésekre cserélje.

Renderer GitHub jelölőnégyzeteket
: Jelenítse meg a `- [ ]` és `- [x]` jelölőnégyzeteket a listákban. A jelölőnégyzetek megjelennek az előnézethez, de nem működnek a Markedben.

Renderer GitHub :emoji:
: Jelenítse meg az `:name:` rövid kódokat GitHub-stílusú hangulatjelként az előnézetben.

\#A szöveg címke
: Lehetővé teszi a hashtagek (`#` közvetlenül utána szóköz nélküli szöveg) címkékként, nem címsorként értelmezését. Ez a funkció alapértelmezett a Bear felhasználók számára.

Stíluscímkék
: Ha a **\#A szöveg címke** engedélyezve van, a felismert címkéket kapszula stílussal jelenítse meg. A címkék megjeleníthetők vagy elrejthetők a következőből: {% appmenu {{gear}}, Proofing, Show Comments %}.

![#Text is tag enabled][textistag]

[textistag]: images/textistag.jpg @2x width=896px height=274px class=center

Render ==kiemelés== és ~~törlés~~
: Ha ez az opció engedélyezve van, akkor a `==highlight==` szöveg HTML `<mark>` címkeként jelenik meg, amely sárga kiemelésként jelenik meg, hacsak a stílus másként nem módosítja. Ezenkívül a `~~delete~~` szintaxis egy `<del>` címkével jelenik meg.

Megjelenítés mint CriticMarkup
: Ha ez az opció engedélyezve van, akkor a `==highlight==` és `~~delete~~` szintaxis át lesz konvertálva CriticMarkup formátumba, amely ezután megjeleníthető eredeti, jelölő és szerkesztett nézetben. Akkor érhető el, ha a **Render ==kiemelés== és ~~törlés~~** be van kapcsolva.

A ~szöveg~ megjelenítése aláhúzásként
: Ha ez az opció be van kapcsolva, a `~text~` egyedi hullámokkal körülvéve aláhúzottként jelenik meg. Ez ütközik az alsó index MultiMarkdown szintaxisával, és alapértelmezés szerint le van tiltva.

Kezelje a +++-t oldaltörésként
: Ha engedélyezve van, a rendszer egy három vagy több `+` karakterből álló sort oldaltörésként kezel (ugyanúgy, mint a `<!--BREAK-->`). Kompatibilis az iA Writerrel. Alapértelmezés szerint ki.

// sorok konvertálása megjegyzésekké
: Ha engedélyezve van, a `//` karakterrel kezdődő sorok CriticMarkup megjegyzésekké alakulnak. Kompatibilis az iA Writerrel. Alapértelmezés szerint ki.

iA Writer-jegyzetek eltávolítása
: Ha be van kapcsolva, a Marked az előnézet előtt eltávolítja a fájl végén lévő iA Writer-jegyzetblokkot. A blokk egy SHA-256 kivonatot tartalmazó `Annotations:` sor, majd `@név` és `&név` tartománysorok, gyakran egy magában álló `---` felettük. Alapértelmezés szerint ki. Ha az `Annotations:` sor után közönséges szöveg következik, a fájl változatlan marad.

iA Writer-kompatibilitás
: Ha engedélyezve van, a Marked támogatja az iA Writer tartalomblokkjait. A `/` jellel és fájlútvonallal kezdődő sor (legfeljebb három vezető szóköz megengedett) beilleszti az adott fájlt: a szöveges és Markdown-fájlok beillesztésre kerülnek, a kódfájlok kódblokká válnak, a képek megjelennek. A címet idézőjelben vagy zárójelben az útvonal után lehet megadni. A csak egy kép URL-jét tartalmazó sor megjeleníti a képet. A keretezett kódblokkokban és a `<pre>` blokkokban lévő sorok soha nem alakulnak át. Kapcsolja ki, ha az útvonallal kezdődő sorok váratlanul lecserélődnek. Alapértelmezés szerint be van kapcsolva.
