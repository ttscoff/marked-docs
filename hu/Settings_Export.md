<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

A {% prefspane Export %} opciói:

(További információért lásd: [Exportálás](Exporting.html))

![Beállítások: Exportálás][1]

[1]: images/screenshots/preferences-Export.jpg @2x width=920px height=1031px class=preferencepane-scroll

### Profilok exportálása [export-profile]

Profil exportálása
: Válasszon egy mentett profilt a felugró menüből. A profilok a teljes exportbeállítás-készletet tárolják, hogy gyorsan válthasson a munkafolyamatok között (például nyomtatási PDF és webes HTML). Az aktuális profil frissül, amikor a beállítások változnak. Lásd: [Exportprofilok](Exporting.html#export-profiles).

Új
: Új profilt hoz létre az aktuális beállításokból.

Kezelése
: Megnyitja a profilkezelőt az átnevezéshez, másoláshoz vagy törléshez.

### Nyomtatás és PDF [printpdf]

Linkek/kiemelések letiltása a PDF/Print
: Nyomtatáskor eltávolítja a linkek formázását (aláhúzás és szín).

Adja meg az URL-t szöveges megjegyzésként
: Nyomtatáskor vagy PDF-exportáláskor a link URL-je a hivatkozott szöveg után jelenik meg.

Képek beágyazása másoláskor HTML
: Ha be van kapcsolva, a HTML vágólapra másolásakor a helyi képeket megkeresi, és Base64 kódolással adat-URL-ként beágyazza a forrásba.

Nyomtasson háttérszíneket és képeket
: Alapértelmezés szerint a Marked fehér háttérrel nyomtat vagy exportál. Kapcsolja be, ha az egyéni stílusok háttérszíneit és képeit is szeretné.

Olvasási mód kiemeléseinek belefoglalása
: A mentett olvasási kiemelések alapértelmezett belefoglalása nyomtatáskor vagy PDF-mentéskor.

Megjegyzések megjelenítése nyomtatásban/PDF
: A CriticMarkup, Scrivener, Word és Fountain megjegyzéseket kiemelt szövegként jeleníti meg nyomtatáskor vagy PDF-exportáláskor. A lábjegyzetek már a dokumentumban vannak, és nem változnak.

Akadályozza meg az árva címsorokat
: Megakadályozza, hogy a következő szakasz címsora a lap alján, a hozzá tartozó tartalom nélkül jelenjen meg.

Használja az első H1-et tartalék címként
: Olyan appoknál, mint a Bear, vagy a streamelt előnézetnél ez a beállítás a fájlnevet az első H1 tartalmával helyettesítheti. Ha van „title” metaadat, az mindig elsőbbséget élvez.

Cím hozzáadása az irodalomjegyzékhez
: Ezt a címet az irodalomjegyzék elé teszi, ha a dokumentumnak még nincs ilyen címe.

Cím
: Az irodalomjegyzék címszövege. Az alapértelmezés Irodalomjegyzék. Ez a mező akkor érhető el, ha a **Cím hozzáadása az irodalomjegyzékhez** be van kapcsolva.

Lábjegyzetek az irodalomjegyzék előtt
: A lábjegyzetek az irodalomjegyzék fölött maradnak. Kikapcsolva az irodalomjegyzék kerül előre, a lábjegyzetek utána. Ez akkor érvényes, amikor az Apex automatikusan helyezi el a listát. A beállítás nem érhető el, amíg a **Lábjegyzetek az oldal alján** be van kapcsolva.

Lábjegyzetek az oldal alján
: A lábjegyzeteket annak az oldalnak az aljára teszi, amelyen megjelennek, nem a dokumentum végére. A lapokra bontott PDF és a Könyv mód ezt a elhelyezést használja. Amíg be van kapcsolva, a **Lábjegyzetek az irodalomjegyzék előtt** és a **Lábjegyzetek előtt** nem érhető el.

Custom betűméret az exportáláshoz/nyomtatáshoz
: Ha be van kapcsolva, a teljes szöveg a választott pontméret szerint méreteződik (az alapértelmezett alap 10 pont).

Betűméret exportálása
: A pontméret, amelyet a **Custom betűméret az exportáláshoz/nyomtatáshoz** bekapcsolásakor használ. A tartomány 8 és 24 között van.

### Tartalomjegyzék [table-of-contents]

Tartalomjegyzék nyomtatása
: Automatikus tartalomjegyzéket tesz a nyomtatásba vagy a PDF-be.

Oldaltörés után
: A beszúrt tartalomjegyzék után új oldalra tör. Akkor érhető el, ha a **Tartalomjegyzék nyomtatása** be van kapcsolva.

TOC szint H1 marker
: A tartalomjegyzék H1 bejegyzéseinek listajelét választja. A **TOC szint H2 marker** és a **TOC szint H6 marker** közötti beállítások a mélyebb szintek jelét adják meg. A H6 utáni szintek a H6 jelét használják.

### Margók [margins]

Felső margó
: A felső nyomtatási margó pontban. Az **Alsó margó**, a **Bal margó** és a **Jobb margó** a másik három oldalt állítja.

### Fejlécek és láblécek [headers-and-footers]

Állítsa be a betűtípust, a logót, a fejléc- és láblécmezőket, a dátum- és időformátumot, az első oldalon való megjelenést, az oldalszám-eltolást és a szegélyeket. A helyőrzők között szerepel a `%title`, `%logo`, `%page`, `%total`, `%date`, `%time`, `%h1`, `%h2` és továbbiak.

A helyőrzők leírását és példáit lásd: [Fejlécek és láblécek](Exporting.html#headers-and-footers) az [Exportálás](Exporting.html) oldalon. A `%date` és `%time` formátumkódjai: [Dátum- és időformátumok](Exporting.html#dateandtimeformats).

Fejléc/lábléc betűtípus
: A fejlécek és láblécek betűtípusa.

Fejléc/lábléc betűmérete
: A fejléc- és láblécszöveg pontmérete.

Fejléc balra
: A fejléc bal oldalának szövege vagy helyőrzői. A **Fejléc középen** és a **Fejléc jobbra** a többi fejlécmezőt állítja. A **Lábléc balra**, a **Lábléc középen** és a **Lábléc jobbra** a láblécmezőket állítja.

Dátumformátum
: strftime jellegű formátum a `%date` helyőrzőhöz a fejlécekben és láblécekben. Az alapértelmezés `%m-%d-%Y`. Lásd: [Dátum- és időformátumok](Exporting.html#dateandtimeformats).

Időformátum
: strftime jellegű formátum a `%time` helyőrzőhöz a fejlécekben és láblécekben. Az alapértelmezés `%I:%M %p`. Lásd: [Dátum- és időformátumok](Exporting.html#dateandtimeformats).

Fejléc az első oldalon
: Ha nincs bejelölve, az első oldalon nem nyomtatódik fejléc.

Lábléc az első oldalon
: Ha nincs bejelölve, az első oldalon nem nyomtatódik lábléc.

Oldalszám eltolás
: Azt állítja, milyen számmal kezdődik az oldalszámozás. Ha például a tartalomjegyzék az első oldalon van, és a számozást a második oldalon szeretné kezdeni, állítsa az eltolást -1-re. A 2. oldal így 1. oldal lesz, és az összes oldalszám ennek megfelelően módosul.

Szegély a fejléc alatt
: Vízszintes vonalat nyomtat a fejléc alá.

Szegély a lábléc felett
: Vízszintes vonalat nyomtat a lábléc fölé.

Logó elérési útja
: A `%logo` helyőrzőhöz használt kép elérési útja a fejlécben vagy a láblécben.

Az **Alapértelmezett formátumok visszaállítása** a PDF-export ablakban, a Fejlécek és láblécek résznél van. A dátum- és időformátumot `%m-%d-%Y` és `%I:%M %p` értékre állítja vissza.

### Oldaltörések [page-breaks]

Cserélje le a vízszintes szabályokat oldaltörésekkel
: A dokumentum vízszintes vonalait oldaltöréssé alakítja. Ez a lábjegyzeteket is új oldalra kényszeríti.

Lábjegyzetek előtt
: A lábjegyzeteket, ha vannak, saját oldalra teszi a nyomtatott dokumentum végén. Nem érhető el, amíg a **Lábjegyzetek az oldal alján** be van kapcsolva.

Irodalomjegyzék előtt
: Az irodalomjegyzéket új oldalon kezdi. A közvetlenül fölötte lévő címsor a listával együtt marad.

H1s előtt
: Az 1. szintű címsorokat szakaszelválasztóként használja, és mindig új oldalon kezdi őket.

H2s előtt
: A 2. szintű címsorokat szakaszelválasztóként használja, és mindig új oldalon kezdi őket.

Csak az első félévben
: Figyelmen kívül hagyja a dokumentum első első szintű címsorát, amikor a H1-ek oldaltörésként szolgálnak. Ez a jelölőnégyzet akkor jelenik meg, ha a **H1s előtt** be van kapcsolva.

Oldaltörések megjelenítése az előnézetben
: Halvány szaggatott vonalat mutat ott, ahol a törések az &lt;!\--BREAK\--&gt; szintaxissal vagy az Export beállítások automatikus törési jelölőivel kerülnek be.
