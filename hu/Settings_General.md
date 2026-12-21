<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

A {% prefspane General %} opciói:

![Beállítások: Általános][1]

[1]: images/screenshots/preferences-General.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Állapotsor [status-bar]

Stílusválasztó megjelenítése
: Megjeleníti a stílusválasztót az előnézeti ablak alsó sávjában.

Szószám megjelenítése
: A szószám (és a statisztika gomb) megjelenítése az előnézeti ablak alsó sávjában.

Helyette a karakterszám megjelenítése
: Az állapotsor számlálója szavak helyett karaktereket mutat. Ez a lehetőség akkor érhető el, ha a **Szószám megjelenítése** be van kapcsolva.

A szószám nem tartalmazza
: A szószám számítások figyelmen kívül hagyhatják a következők bármelyikét:

- **Lábjegyzetek/Idézetek**
- **Blokkidézetek**
- **Behúzott kódblokkok** (a bekerített kódblokkok mindig kizártak)
- **Képfeliratok**

### Parancsikonok [shortcuts]

Kattintson a parancsikon mezőre egy eseményt kiváltó gyorsbillentyű-kombináció rögzítéséhez:

Marked aktiválása
: Váltás a Markedre, ha ezt a gyorsbillentyűt bármelyik alkalmazásban megnyomja.

Emelje fel az első ablakot
: A legelső (utolsó aktív) Marked előnézeti ablak előtérbe emelése az aktuális alkalmazás elhagyása nélkül.

Nyissa meg az Akciópalettát
: Nyissa meg a [Gyors műveletek](Quick_Actions.html) parancspalettát, amíg a Marked aktív. Ez a parancsikon a {% appmenu File, Quick Actions… %}-re vonatkozik, és csak a Markedben működik (más alkalmazásokban nem).

Riasztások visszaállítása
: A korábban elvetett figyelmeztető párbeszédpanelek visszaállítása, hogy újra megjelenhessenek.

### Ablak [window]

A megnyitott dokumentumok visszaállítása a Marked indításakor
: Ha engedélyezve van, a Marked újra megnyitja azokat a dokumentumokat, amelyek a legutóbbi kilépéskor nyitva voltak. Kapcsolja ki ezt a funkciót, ha ablakok nélkül szeretne kezdeni. Ez a beállítás Marked-specifikus és független a **Zárja be az ablakokat, amikor kilép egy alkalmazásból** dokkolási lehetőségtől.

Visszatérés az előző alkalmazáshoz
: Ha engedélyezve van, ha egy emelési/frissítési művelet hatására a Marked előtérbe kerül, a billentyűzet fókusza visszakerül arra az alkalmazásra, amelyik a frissítés előtt a legelső volt (például a szövegszerkesztőben). Ha le van tiltva, a Marked soha nem hajtja végre ezt a fókusz átadást. Ha a Marked nem lesz a legelső, akkor ennek az opciónak nincs hatása.

Vigye elő a frissített dokumentumot
: Az előnézet frissítésekor válassza ki a fülét, vagy rendezze az ablakot előre **csak a Markeden belül**. Ha egy másik alkalmazás van a legelső helyen (például a szövegszerkesztő), a Marked a háttérben marad – a megfelelő lap kerül kiválasztásra, így az készen áll, amikor visszavált a Markedre. Ha az előnézetet az összes alkalmazás fölé szeretné megjeleníteni a Marked aktiválása nélkül, használja inkább az **Emelje fel az ablakot frissítéskor** lehetőséget.

Emelje fel az ablakot frissítéskor
: Ha változást észlel egy figyelt fájlban, az adott dokumentum előnézeti ablaka az Asztalon lévő többi ablak fölé emelkedik anélkül, hogy aktiválná a Markedet.

Átlátszó a háttérben
: Az ablak halványítása, ha nincs fókuszban. Az átlátszatlanságot az **Ablak átlátszatlansága** csúszkával állíthatja be.

A nagyméretű dokumentumok memóriaigényes funkcióinak letiltása
: Letilt néhány processzorigényes funkciót, például az összecsukható címsorokat, ha a dokumentumok mérete meghaladja a 100 KB-ot.

Új dokumentumok nyílnak meg
: Válassza a **Külön ablakok**, **Kövesse a rendszert** (a macOS lapozási beállítása) vagy **Lap az aktuális ablakban** lehetőséget. Lapok használatakor navigáljon a {% kbd cmd shift [/] %} és a [Quick Open panel](Quick_Open.html) gombbal.

⌘1–⌘9 használata stílusok kiválasztásához
: Alapértelmezés szerint be van jelölve, így a {% kbd cmd 1 %}–{% kbd cmd 9 %} stílusokat választ. Kapcsolja ki, ha a {% kbd cmd 1 %}–{% kbd cmd 8 %} az adott lapra vált (a {% kbd cmd 9 %} pedig az utolsó lapra). A stílusok billentyűparancsai ekkor a {% kbd opt cmd 1 %} billentyűtől indulnak. Lásd: [A ⌘1–⌘9 használata lapokhoz](Style_Manager.html#cmd-number-tabs).

A Finderből megnyitott fájlok
: Válassza ki, mi történjen, ha egyetlen Markdown-fájlt nyit meg a Finderből, a Dockról vagy a Megnyitás ezzel menüből. A **A „Új dokumentumok nyílnak meg” beállítás követése** (az alapértelmezés) új ablakban vagy lapon nyitja meg, a fentiek szerint. Az **Az előtérben lévő dokumentum cseréje** a fájlt a legelső Marked-ablakba cseréli, így a Finderből sok fájl átnézése nem halmoz fel ablakokat vagy lapokat. A csere továbbra is megjelenik az Előzmények menüben, és a {% kbd cmd [ %} billentyűvel léphet vissza. Több fájl egyszerre történő megnyitása, egy már megnyitott fájl megnyitása, valamint a Markeden belüli megnyitás (például a [Quick Open](Quick_Open.html) segítségével) a szokásos módon működik. Lásd még: [Mappa fájljainak böngészése](Document_Navigation.html#browsing-a-folder-of-files).
