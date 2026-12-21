<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

A Deck a Markdown-dokumentumot diákká alakítja az előnézetben. A diaváltások, az előadói jegyzetek és a lépésenkénti megjelenítések ugyanazt a szintaxist használják, mint a Deckset és a Pandoc. A Marked továbbra is a dokumentum aktuális processzorát futtatja, az egyéni processzort is beleértve. A Deck témája a módhoz tartozik. Nem szerepel a stílusmenüben, és a dokumentum stílusa visszatér, amikor kilép a módból.

## Belépés a Deckbe [entering-deck]

Válassza a {% appmenu Előnézet, Deck %} lehetőséget. Ha egy fájl `deck: true` sorral kezdődik, és ahhoz a dokumentumhoz nincs mentett választás, a fájl Deckben nyílik meg. A dokumentumhoz korábban megadott választás felülírja a fájl beállítását. A `deck: false` csak akkor tartja kikapcsolva a Decket, ha nincs mentett választás.

A Marked dokumentumonként megjegyzi, hogy be volt-e kapcsolva a Deck, melyik diánál tartott, és bekapcsolta-e a [Görgessen a Szerkesztés lehetőséghez](#deck-scroll-to-edit) funkciót a deckhez. A diát a kezdősorával jegyzi meg. Ha a Present közben lép ki az alkalmazásból, a következő indításkor a Marked gyakorló módban nyílik meg, nem Presentben.

A Deck HTML-előnézethez nem érhető el. Ha a deck témáját nem sikerül betölteni, a Deck kikapcsolva marad, az állapotsor pedig jelzi, hogy a deck témája nem tölthető be.

A kilépéshez válassza újra a **Deck** lehetőséget, vagy kattintson a sávon az **Exit** gombra. Ha a Present fut, az előbb leáll. Kilépéskor a dokumentum stílusa visszaáll, és a stílusmenü ismét használható.

## Gyakorlás [rehearsal]

Az előnézet egyszerre egy diát mutat 16:9 arányú keretben, vagy 4:3 arányúban, ha a fájlban `ratio: 4:3` szerepel. A keret sötét színpadon, fekete sávokkal illeszkedik, és a méretéhez igazodik. Az alsó sáv a **Deck** feliratot, a diák számát (`3 / 12`), az előző és a következő lépés nyilait, egy áttekintő gombot, a téma- és megjelenésmenüt, a **Present** lejátszógombját, valamint az **Exit** gombot mutatja. Ha egy gomb fölé viszi a mutatót, megjelenik a neve. Az aktuális dia előadói jegyzetei ebben a sávban találhatók, és görgethetők. Ha a dia magasabb a keretnél, a sáv **Overflow** feliratot mutat. A közönségnézet nem.

A stílusmenü a Deck bekapcsolt állapotában szürkített, a stílusváltoztatásokat pedig figyelmen kívül hagyja a program. A dokumentum mentett stílusa nem változik.

Ha az előnézet az első válaszadó:

- {% kbd right %}, {% kbd down %}, {% kbd space %} vagy {% kbd pgdn %}: következő lépés, majd a következő dia.
- {% kbd left %}, {% kbd up %} vagy {% kbd pgup %}: előző lépés. A dia első lépéséről az előző diára lép, teljesen felépített állapotban.
- {% kbd cmd left %} vagy {% kbd home %}: első dia.
- {% kbd cmd right %} vagy {% kbd end %}: utolsó dia, teljesen felépítve.
- {% kbd o %}: megnyitja a [diaáttekintőt](#overview). A {% kbd o %} vagy a {% kbd esc %} újra bezárja.
- {% kbd e %} és {% kbd shift E %}: a következő, illetve az előző olyan diára lép, amelyen változtatás történt, ha a [Görgessen a Szerkesztés lehetőséghez](#deck-scroll-to-edit) be van kapcsolva a deckhez.
- A {% kbd esc %} nem lép ki a Deckből.

Ezek a billentyűk megtartják a szokásos jelentésüket, amíg a forrásszerkesztőben vagy más szövegmezőben gépel.

Ha a [CriticMarkup](CriticMarkup.html) be van kapcsolva, a Deck a mód teljes ideje alatt az elfogadott szöveget mutatja. Kilépéskor a korábban használt nézet áll vissza. Ez az ideiglenes választás nem kerül mentésre a CriticMarkup-beállításaként.

A gyakorlás közbeni mentés újraépíti a deck, és azon a dián marad, amely a tárolt sort tartalmazza.

### Diaáttekintő [overview]

Nyomja meg a {% kbd o %} billentyűt, vagy kattintson a sáv áttekintő gombjára, hogy minden diát csempeként lásson, az aktuális témával és megjelenéssel. Annak a diának, amelyiknél jár, kiemelt a száma. A nyílbillentyűk mozgatják a körvonalat, a {% kbd home %} és a {% kbd end %} az első, illetve az utolsó csempére ugrik, a {% kbd return %} vagy a {% kbd space %} pedig a körvonalazott diára lép. A csempére kattintani is lehet. A {% kbd o %} vagy a {% kbd esc %} megnyomásával, illetve a csempéken kívülre kattintva az áttekintő elmozdulás nélkül bezáródik.

Ha legalább két dia elsőszintű címsorral (`# Title`) kezdődik, az áttekintő szakaszokba csoportosítja a csempéket. Minden szakasz fejléce tartalmazza a címsor szövegét és a diák számát, és új sorban kezdődik. Az első `# ` dia előtti diák felirat nélküli csoportban állnak legfelül. Egy fejlécre kattintva a szakasz első diájára lép. A {% kbd [ %} vagy a {% kbd ] %} megnyomásával a körvonal az előző, illetve a következő szakaszra mozog, a fel és le nyilak pedig továbblépnek a szomszédos szakaszba. Hasznos szakaszokhoz használjon `#` címsort a beszéd egyes részeit nyitó diákon, a bennük lévő diákon pedig `##` vagy kisebbet. Az a deck, amelynek minden diáján `#` szerepel, minden diához külön fejlécet kap.

Az áttekintő a gyakorlás közben és az előadói nézetben is működik, utóbbinak saját áttekintő gombja van. Az előadói nézetben egy dia kiválasztása a közönség képernyőjét is odébb viszi. A közönség képernyőjén az áttekintő soha nem jelenik meg.

### Görgessen a Szerkesztés lehetőséghez a deckben [deck-scroll-to-edit]

Ha a Deck be van kapcsolva, válassza a **Görgessen a Szerkesztés lehetőséghez** lehetőséget az előnézet jobb gombos menüjéből vagy a menüsorból, hogy bekapcsolja a deckhez. Ezután minden mentés után a deck az első változtatást tartalmazó diára ugrik, vagy az utolsóra, ha a Beállításokban megfordította a különbségek sorrendjét. A {% kbd e %} a következő, a {% kbd shift E %} az előző olyan diára lép, amelyen változtatás van. Mindkettő a végeken körbefordul. Az a dia, amelyre érkezik, teljesen felépítve jelenik meg.

A deck ugyanazokat a változásjelölőket használja, mint a normál előnézet. Kapcsolja be a **Az összes különbségjelző megjelenítése** beállítást itt: {% prefspane Preview %}, hogy minden módosult dián legyen jelölő, és így megállóhely is a {% kbd e %} számára. Ez a választás független a normál előnézet Görgessen a Szerkesztés lehetőséghez beállításától, és alapértelmezés szerint ki van kapcsolva. A dokumentummal együtt mentődik, így a fájl újranyitásakor is bekapcsolva marad. A változásjelölők soha nem jelennek meg a diákon. A Presentben a deck nem ugrik, és a {% kbd e %} nem csinál semmit.

## Present [present]

A **Present** a sáv lejátszógombja, a Preview menüben pedig **Present Deck** néven szerepel. A menüpont csak akkor érhető el, ha a Deck be van kapcsolva.

Két vagy több kijelző esetén a közönség a keretet a másik kijelzőn látja, jegyzetek és sáv nélkül. A dokumentumablak ott marad, ahol van, és a jegyzeteket, a következő diát, egy időzítőt és a diák számát mutatja. Az utolsó diánál a következő dia területén **End** áll. Az időzítő a Present kezdetekor indul. Az időzítőre kattintva nullázhatja. A közönség keretére vagy a következő dia miniatűrjére kattintva továbbléphet. A jegyzetekre kattintás nem lép tovább.

Egyetlen kijelzőn a dokumentumablak a közönség keretével tölti ki a képernyőt. A jegyzetek, a sáv és az időzítő rejtve marad. A {% kbd esc %} kilép a Presentből, és visszatér a gyakorláshoz. A Deckből nem lép ki. A {% kbd esc %} nem csinál semmit, amíg egy szövegmező fókuszban van.

Ha a közönség kijelzője lecsatlakozik, a közönségablak bezárul, és a bemutató az egyetlen megmaradt kijelzőn folytatódik.

A Present közbeni mentés nem változtatja meg, amit a közönség lát. Az előadói nézet **Updated** feliratot mutat, ha új változat áll készen. Fogadja el, hogy mindkét nézet újraépüljön, és azon a dián maradjon, amely a tárolt sort tartalmazza. A Presentből kilépve a függőben lévő újraépítés a gyakorláshoz való visszatéréskor lép életbe.

## Témák és megjelenés [themes]

A Deck hat témával rendelkezik: **Standard**, **League**, **Night**, **Solarized**, **Paper** és **Dracula**. Mindegyiknek van világos és sötét megjelenése, és a kettőt külön választhatja ki. Az **Automatic** a Mac beállítását követi, és vele együtt változik, a bemutató közben is.

Négy helyen állíthatja be őket. A legerősebbtől a leggyengébbig:

1. {% appmenu Előnézet, Deck Theme %} és {% appmenu Előnézet, Deck Appearance %}, vagy a sáv két felugró menüje gyakorlás közben. A Marked megjegyzi a választást az adott dokumentumhoz. A törléséhez válassza a **Document Default** lehetőséget.
2. `theme:` és `appearance:` a fájlban.
3. **Default deck theme** és **Default deck appearance** itt: {% prefspane Preview %}.
4. Standard, a Mac megjelenését követő megjelenéssel.

A téma és a megjelenés egymástól függetlenül dől el, így egy sötét megjelenés kiválasztása nem érinti a fájlban megadott témát. A régi `theme: light` és `theme: dark` továbbra is működik, és az adott megjelenésű Standard témát jelenti. Ugyanabban a fájlban egy `appearance:` sor felülírja őket. A módosítás azonnal érvényesül az előnézeten és a közönség képernyőjén is, és ugyanazon a dián marad.

## Diák írása [writing-slides]

A diaváltás olyan sor, amely csak `---` tartalmaz, fölötte és alatta üres sorral, kód nélküli blokkon kívül (fenced code block). Az üres sorok nélküli `---` vízszintes elválasztó marad. A kódblokk soha nem diaváltás, jegyzet vagy parancs. A diaváltás nélküli dokumentum egyetlen dia. Az üres diát a program elhagyja.

A parancsok a fájl elején állnak, soronként egy, köztük üres sor nélkül. Egy üres sor lezárja a blokkot. Ugyanezeket a kulcsokat a YAML front matterből is beolvassa, ha a Marked már eltávolította azt a blokkot.

| Parancs | Értékek |
|---|---|
| `deck` | `true` vagy `false` |
| `build-lists` | `true`, `false`, `all` (azonos ezzel: `true`) vagy `notFirst` |
| `ratio` | `16:9` vagy `4:3` |
| `theme` | `standard`, `league`, `night`, `solarized`, `paper` vagy `dracula` |
| `appearance` | `light`, `dark` vagy `auto` |
| `transition` | `none`, `fade`, `push`, `cover`, `zoom`, `star` vagy `cube` |

Az értékek összehasonlításakor a kis- és nagybetű nem számít. Az ismeretlen értéket a program figyelmen kívül hagyja. Az alapértékek: a deck kikapcsolva, kivéve ha a menüből kapcsolta be, a listák lépésenkénti felépítés nélkül, 16:9, a Standard téma, a rendszert követő megjelenés, és nincs átmenet. Bármilyen más kulcsot tartalmazó sor lezárja a parancsblokkot, és a diában marad.

```markdown
deck: true
build-lists: true
ratio: 16:9
theme: league
appearance: dark
transition: fade

# Quarterly review

Ship status, then the ask.

^ Open by thanking the support crew.

---

## Where we are

- Preview is solid
- Export profiles need a pass

^ Pause after the first bullet.
```

Az a bekezdés, amely `^` jellel kezdődik, előadói jegyzet. A kalapot és az utána álló egy szóközt a program eltávolítja. A jegyzetek a dia bármely pontján állhatnak, és ugyanabban a sorrendben jelennek meg. Nem részei a diának.

Az a sor, amely csak `. . .` jelet tartalmaz, szünetet tart a következő blokk előtt. Az a sor, amely csak `[.build-lists: notFirst]` (vagy `true`, `false` vagy `all`) jelet tartalmaz, az adott dia listáinak felépítési módját állítja be. A dián az utolsó ilyen sor érvényes, és a sor nem jelenik meg. Az a sor, amely `[fit]` jellel és egy szóközzel kezdődik, a sort a tartalomoszlop szélességére skálázza.

## Dia színei [slide-colors]

Egy dia saját színeket állíthat be olyan sorokkal, amelyek csak egy szögletes zárójelbe tett parancsot tartalmaznak. A sorok nem jelennek meg, és egy kulcsnál az utolsó sor érvényes.

| Sor | Hatás |
| --- | --- |
| `[.alt]` | Az aktuális téma alternatív palettáját használja, hogy a dia kiemelkedjen a deck többi részéből. Minden témának saját van, világos és sötét változatban. |
| `[.background: #102030]` | Beállítja a dia hátterét. |
| `[.color: #ffffff]` | Beállítja a szöveg színét. |
| `[.accent: #ff8800]` | Beállítja a hangsúlyszínt, amelyet a cím alatti vonal, a felsorolásjelek, a hivatkozások és az idézetsáv használ. |

A színek `#rgb` vagy `#rrggbb` formátumúak. Az az érték, amely nem szín, figyelmen kívül marad. Ha háttért állít be szövegszín nélkül, a szöveg fehér vagy közel fekete lesz, attól függően, melyik olvasható jobban. A hangsúlyszínt a program sosem találgatja, ezért az a dia, amelyen csak saját háttér van, megtartja a téma hangsúlyszínét, amely esetleg rosszul olvasható rajta. A kifejezett sorok felülírják az alt palettát, így az `[.alt]` és a `[.accent: #00ff00]` együtt az alt színeket adja zöld hangsúllyal.

A színek csak arra a diára vonatkoznak, beleértve az áttekintésben látható csempéjét és az előadói ablakban látható előnézetét is. A kerítéses kódblokkon belüli sorok érintetlenek maradnak.

## Átmenetek [transitions]

Az átmenet animálja az egyik diáról a másikra váltást. Az egész deckhez a parancsblokkban vagy a front matterben állítsa be a `transition:` kulccsal, egy dián pedig írjon egy olyan sort, amely csak `[.transition: push]` jelet tartalmaz. A sor nem jelenik meg, és a dián az utolsó érvényes. A `[.transition: none]` az adott diánál kikapcsolja az átmeneteket.

| Név | Mozgás |
|---|---|
| `fade` | A régi dia elhalványul, és megjelenik az új. |
| `push` | Az új dia balra tolja ki a régit. |
| `cover` | Az új dia becsúszik a régi fölé. |
| `zoom` | A régi dia nagyobbodik és elhalványul, miközben az új a helyére kerül. |
| `star` | Csillagtörlés. Az új dia egy táguló ötágú csillagon át nyílik meg. Visszalépéskor a csillag bezárul az elhagyott dia fölött. Vicc, de működik. |
| `cube` | A dia egy kocka oldalként fordul a következőre. A keret kicsit eltávolodik, hogy a fordulás elférjen, majd visszaáll. |

Egy dia átmenete az, amelyet akkor használ a program, amikor megérkezik hozzá. Visszalépéskor a mozgás fordítva játszódik le, annak a diának az átmenetével, amelyet elhagy. Mindegyik nagyjából 0,4 másodpercig tart. A listák lépésenkénti felépítése és a szünetek nem animáltak, ahogy a Deckbe való belépés, a mentés utáni újraépítés és a sorra ugrás sem. A Present közben mindkét képernyő animál. Ha a Rendszerbeállításokban be van kapcsolva a Mozgás csökkentése, a diák azonnal váltanak.

## Elrendezés [layout]

A címszerű diák középre igazítottak: egyetlen címsor, vagy egyetlen címsor egy legfeljebb 240 karakteres bekezdéssel, egyetlen idézetblokk, vagy egyetlen kép. Minden más dia felülre igazított, a listák, a kód és a táblázatok balra igazítva.

A képek és a videók a dián belül maradnak. Az önmagában álló kép vagy klip vágás nélkül kitölti a keretet, a címsor alatt vagy egy szövegsor mellett álló pedig a megmaradt helyet foglalja el. Képhez használj Markdown képcímkét. A videó ugyanígy működik: ha a fájl ismert videótípus (`mp4`, `m4v`, `mov`, `webm` vagy `ogv`), a `![](clip.mp4)` videólejátszóvá válik a Deckben, a Markdown pedig változatlan marad. Egy HTML `<video>` címke is megfelel. A videó egy építési lépés (build step). Egyszer lépj előre a lejátszásához, a következő előre lépés leállítja, és továbblép, így sosem kell a lejátszóra kattintanod. Visszalépéskor a klip visszatekeredik, és a klip akkor is leáll, ha elhagyod a diáját. Az előadói nézetben a klip némítva játszik, a következő dia területén pedig a „Play video” felirat áll, mielőtt elindulna. A fájlokat a dokumentum melletti mappában tartsd, és relatív elérési utakkal hivatkozz rájuk.

Ha a lista lépésenkénti felépítése be van kapcsolva, az elemek a forrás sorrendjében jelennek meg. A `notFirst` az első elemet láthatóan hagyja, a többit lépésenként építi fel. A `. . .` szünet önálló lépés, és az utána következő lista továbbra is elemenként épül fel.

## További módok [other-modes]

A Deck indítása kikapcsolja a Book Mode, a Teleprompter, a Reading Mode és a Speed Read módot. Ezek bármelyikének bekapcsolása előbb kilép a Deckből.
