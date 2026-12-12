<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

A Teleprompter egy előnézeti mód, amellyel hangosan felolvashat egy dokumentumot. Beépített, nagy betűs témát tölt be, a jelenlegi sort egy világosabb sávban tartja középen, és a lejátszás vezérlőit az előnézetre helyezi. A téma a módhoz tartozik. Nem jelenik meg a stílusmenüben, és az azonos néven telepített saját stílus érintetlen marad.

## Belépés a Teleprompterbe [entering-teleprompter]

Válassza az {% appmenu Előnézet, Teleprompter %} menüpontot, vagy kattintson jobb gombbal az előnézetre, és válassza a **Teleprompter** elemet. A Marked átvált a teleprompter-témára, és megjeleníti a vezérlősávot, szüneteltetve azon a helyen, ahol már olvasott. A Lejátszás vagy a Hang követése elindítja a mozgást. A módba lépés nem ugrik az elejére, és nem vált teljes képernyőre.

Válassza újra a Teleprompter elemet, kattintson a sáv **X** jelére, vagy nyomja meg a {% kbd esc %} billentyűt a kilépéshez. Ha egy szövegmezőben gépel, a {% kbd esc %} annál a mezőnél marad. Kilépéskor a Marked visszaállítja a használt stílust. A Marked nem jegyzi meg a Teleprompteret az app bezárása után.

A Teleprompternek függőlegesen görgethető előnézetre van szüksége. HTML-dokumentumokhoz és vízszintes elrendezésekhez nem érhető el.

## Vezérlők [controls]

A sáv az előnézeten marad, akkor is, ha az ablak eszköztára rejtett.

- A **Lejátszás / Szünet** elindít vagy megállít mindent, ami éppen fut: a görgetést, a Hang követését és a felvételt. A {% kbd space %} ugyanezt teszi. A billentyű nyomva tartása nem kapcsolgat tovább. A Lejátszás visszahozza, ami a szünet előtt futott. Ha semmi sem futott, a Lejátszás elindítja a görgetést.
- A **Visszatekerés** szünetelteti a görgetést, a Hang követését és a felvételt, majd az elejére ugrik. A felvétel szünetelve marad, hogy a felvételt elölről kezdhesse. A Teleprompterben marad.
- A **Felvétel** M4A formátumban rögzíti a hangját. Lásd: [Felvétel](#recording).
- A **Hang követése** görget, miközben olvas. Lásd: [Hang követése](#follow-voice).
- A **−** és a **+** lassítja vagy gyorsítja a görgetést. A sáv a sebességet szó/percben és egy stoppert mutat. Amíg egy felvétel nyitva van, az óra a felvételt követi. Különben a görgetést és a Hang követését követi. A visszatekerés nullázza az órát, ha nem vesz fel. Az [Automatikus görgetés](Autoscroll.html) billentyűi ugyanezt a sebességet módosítják.
- Az **X** kilép a Teleprompterből.

## Hang követése [follow-voice]

A Hang követése görgeti az előnézetet, miközben olvas. A gomb a teleprompter sávján van. Kattintson a mikrofonra, és piros lesz, amíg a Marked figyel. Olvasson gyorsabban, és az előnézet tartja a lépést. Lassítson, akadjon el vagy álljon meg, és vár.

A Lejátszás és a Hang követése nem fut egyszerre. Az egyik elindítása leállítja a másikat. Kattintson újra a mikrofonra, hogy abbahagyja a figyelést. Ez nem állítja le a felvételt. A {% kbd space %} együtt szünetelteti a görgetést, a Hang követését és a felvételt.

Első alkalommal a macOS beszédfelismerést és mikrofont kér. A felismerés ezen a Macen marad. Ha az eszközön futó felismerés nem érhető el a jelenlegi nyelvhez, vagy nincs mikrofon csatlakoztatva, a Marked jelzi, és a Hang követése kikapcsolva marad.

A Markdown-forrás időzített szünetei az egyenletes görgetéshez valók. A Hang követése nem használja őket.

## Felvétel [recording]

A visszatekerés melletti kör felveszi a hangját, miközben olvas. A fájl csak hang, és M4A formátumban kerül mentésre.

A Felvétel a beállításokat nyitja meg, mielőtt a felvétel elindul:

- A **Mikrofon** a rendszer alapértelmezése, vagy egy, amelyet kiválaszt.
- Az **Indítás ezzel** az Automatikus görgetés, a Hang követése vagy semmi más. A semmi más addig vár, amíg meg nem nyomja a Lejátszást, vagy be nem kapcsolja a Hang követését.
- A **Visszaszámlálás** nincs, 3, 5 vagy 10 másodperc. A szám az előnézeten jelenik meg, aztán a felvétel elindul.
- A **Felvétel mentése** a végén megkérdezi, hova kerüljön a fájl, vagy egy kiválasztott mappába ment.
- A **Felvétel leállítása a szöveg végén** lezárja a felvételt, amikor a görgetés vagy a Hang követése a végére ér. A lehetőség be van kapcsolva, amíg ki nem kapcsolja.

Amíg a hang írása tart, a gomb piros négyzet. Szünetnél halvány piros kör lesz. A Lejátszás vagy a {% kbd space %} együtt megállítja a görgetést, a Hang követését és a felvételt, majd visszahozza őket. A Hang követésének kikapcsolása önmagában futva hagyja a felvételt. A visszatekerés szünetelteti a felvételt és az elejére ugrik, hogy újra olvashasson anélkül, hogy eldobná a hangot.

Kattintson újra a felvétel gombra a befejezéshez. Ha azt kérte, hogy kérdezzen, válassza ki, hova kerüljön az M4A. Ha megszakítja, a Marked megtartja a fájlt, és megmutatja a Finderben. A hang nélküli felvétel elvetésre kerül, és a Marked jelzi, hogy nem készült felvétel.

A stopper a felvételt követi, amíg egy felvétel nyitva van. Csak akkor jár, amikor a hang írása tart, és a visszatekerés nem nullázza. Ha nem vesz fel, az óra a görgetést és a Hang követését követi, és a visszatekerés nullázza.

Az első felvételnél a macOS mikrofont kér. A felvételhez nincs szükség beszédfelismerésre. Arra a Hang követésének van szüksége.

## Stílus és más módok [style-and-other-modes]

A stílusmenü halvány, amíg a Teleprompter be van kapcsolva, és a stílusváltások figyelmen kívül maradnak. A dokumentum mentett stílusa nem változik, így az export kilépés után újra azt a stílust használja. A Teleprompter bekapcsolt állapotában a nyomtatás a teleprompter-témát használja, mert az van a képernyőn. Lépjen ki előbb a módból, ha a szokásos stílust szeretné nyomtatni.

A Teleprompter indítása kikapcsolja a könyvmódot, az olvasási módot és a gyorsolvasást. Ezek bármelyikének bekapcsolása kilép a Teleprompterből.

Ha a [CriticMarkup](CriticMarkup.html) be van kapcsolva, a Teleprompter a szerkesztett nézetet mutatja, és elrejti a Jelölés, Eredeti és Szerkesztett sávot. Kilépéskor a Marked visszaállítja a használt nézetet. Ez az ideiglenes választás nem kerül mentésre CriticMarkup-beállításként.

## Szünetek a szövegben [pauses-in-the-script]

Továbbra is tehet időzített szüneteket a Markdown-forrásba. Amikor ez a pont a képernyő közepére ér, a görgetés a beállított másodpercekig vár. Lásd: [Automatikus görgetés szünetei](Special_Syntax.html#pauses).
