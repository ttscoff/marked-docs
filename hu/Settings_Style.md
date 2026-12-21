# <%= @title %>

A {% prefspane Style %} beállításai:

![Settings: Style][1]

[1]: images/screenshots/preferences-Style.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Stílusok [styles]

Alapértelmezett stílus
: Az itt kiválasztott stílus töltődik be minden új ablakhoz, kivéve ha [a dokumentum metaadataiban dokumentumspecifikus stílus van megadva](Per-Document_Settings.html) (például „Marked Style: Grump").

Default preview font size (px)
: Az üres mező a stílus saját méretét használja. Egy pozitív szám a CSS-pixelben megadott előnézeti gyökér-betűméretet állítja be. A képek mérete változatlan marad. Az exportálás és a nyomtatás nem használja ezt a méretet.

Stílusok kezelése
: Megnyitja a [Stíluskezelő](Style_Manager.html) ablakot. Adjon hozzá CSS-fájlokat a meghajtójáról, hogy megjelenjenek a stílusválasztó menükben. Használja a `Add New Style` gombot, vagy húzza a CSS-fájlokat erre az ablakra. Húzással átrendezheti, a jelölőnégyzetekkel pedig ki- és bekapcsolhatja a stílusokat.

További témák
: Megnyitja az online témagalériát, ahol további stílusokat böngészhet és telepíthet.

Kövesse nyomon a CSS-módosításokat
: Ha ez be van kapcsolva, a Marked figyeli az aktuális stílus lemezen történő változásait, ami segít az egyéni stílusok szerkesztésében és a webfejlesztésben.

További CSS
: Az itt megadott CSS minden téma normál stíluslapja után kerül hozzáfűzésre. Ez egy részleges átfedő réteg, nem pedig teljes témahelyettesítő.
: A Marked átírja a mezőben szereplő szelektorokat (például a nyomtatási szabályoknak a `body.mkprinting #wrapper …`-t kell használniuk). Nincs méret- vagy érvényességi korlátozás — lásd az [Egyéni CSS létrehozása](Writing_Custom_CSS.html#additional-css-settings) című részt.
: Ez minden dokumentumra és minden stílusra vonatkozik, beleértve a HTML-exportot is, ha a stílusok be vannak illesztve. Ha feltételek alapján szeretne egyéni CSS-t alkalmazni a dokumentumokra, használja a Custom Szabályokat a {% prefspane Processor %} alatt.

### Matematika és kód [math-and-code]

Szintaxis kiemelés
: Bekapcsolja a highlight.js [szintaxiskiemelést](Syntax_Highlighting.html) a kódblokkokhoz.

Szintaxis téma
: A szintaxiskiemelt kódblokkokhoz használt téma. Akkor érhető el, ha a **Szintaxis kiemelés** be van kapcsolva.

Only if language specified
: A szintaxiskiemelés csak azokra a keretezett kódblokkokra vonatkozik, amelyeknél meg van adva a nyelv.

Sorszámok megjelenítése kódblokkban
: Ha a szintaxis kiemelés be van kapcsolva, a sorszámok megjelenítése a kiemelt blokkon (blokkonkénti `linenums` / `nolinenums` felülírással).

MathJax
: Betölti a [MathJax](MathJax.html)-ot a MathML-egyenletek megjelenítéséhez.

MathJax forrás
: Válasszon **Helyi** (beépített) vagy **CDN** opciót. Akkor érhető el, ha a **MathJax** be van kapcsolva.

KaTeX
: Betölti a [KaTeX](MathJax.html#katex)-et a MathJax alternatívájaként. Csak az egyik választható a kettő közül.

Számegyenletek
: Ha alkalmazható, a Marked ábraszámokat ad a megjelenített egyenletekhez.

Egyenletszámok bekapcsolva
: A számozáshoz válasszon **Balra** vagy **Jobbra** opciót. Akkor érhető el, ha a **Számegyenletek** be van kapcsolva.

Csak AMS
: MathJax használata esetén csak az AMS-egyenleteket számozza. Akkor érhető el, ha a **Számegyenletek** be van kapcsolva.

Speciális MathJax konfiguráció (JSON)
: Kattintson a **Speciális konfiguráció** gombra az egyéni MathJax-konfiguráció paneljének megnyitásához. Lásd: [MathJax](MathJax.html).

Pásztázási és nagyítási diagramok
: Ha Mermaid-diagramok vannak jelen, engedélyezi a nagyítást a {% kbd cmd %}-görgetéssel, valamint a mozgatást kattintással és húzással.

Kerített SVG megjelenítése
: A ```svg kódblokkokat képként rajzolja. Kapcsolja ki a SVG forrás megjelenítéséhez.

### Elrendezés és tipográfia [layout-and-typography]

Stílus szó szerinti (kód) blokkok költészet
: Ha be van jelölve, a tabulátorral behúzott, keretezett vagy beillesztett kód versként jelenik meg kódblokk helyett (szintaxiskiemelés nélkül, a témától függő speciális stílussal).

Engedélyezze a témáknak, hogy szöveget kódblokkokba burkoljanak
: Ha be van jelölve, a témák tördelhetik a szöveget a `pre>code` blokkokon belül. Ha nincs bejelölve, a vízszintes túlcsordulás mindig görgethető marad.

Mindig csomagolja be a kódot
: A kódblokkok tördelésének kikényszerítése a téma beállításaitól függetlenül (felülírja a téma tördelési viselkedését).

RTL-szöveg észlelése és stílusa
: A dokumentum egyes elemeinek nyelvét felismeri, és ennek megfelelően jobbról balra íródó (RTL) stílust alkalmaz rájuk.

Az Outline engedélyezése a bővítményekhez
: A felsorolt kiterjesztésű fájloknál automatikusan bekapcsolja az Outline módot.

Használja az APA stílust
: APA stílusú vázlatok használata az alapértelmezett decimális formátum helyett.

A lábjegyzetjelzőket szögletes zárójelekkel körbe kell venni
: Ha be van jelölve, a lábjegyzetjelölők az alapértelmezett MultiMarkdown formázást használják ([1]). Kapcsolja ki a szögletes zárójelek eltávolításához.

Nyomdailag helyes idézőjelek és írásjelek létrehozása
: A SmartyPants használata az intelligens idézőjelekhez, a hármaspont-átalakításhoz és más tipográfiai funkciókhoz (MultiMarkdown).

Akadályozza meg az özvegyek megjelenését a címsorokban és a bekezdésekben
: Nem törhető szóközt kényszerít a címsorok és bekezdések utolsó két szava közé, hogy egyetlen szó se kerüljön új sorba.

Automatikus elválasztás a bekezdésekben
: Engedélyezi a szavak automatikus elválasztását szótagolással.

Korlátozza a szöveg szélességét az Előnézetben
: Az előnézet törzsének maximális szélességének beállítása.

Maximális szövegszélesség (pixel)
: Az előnézet törzsének szélessége pixelben, ha a **Korlátozza a szöveg szélességét az Előnézetben** be van kapcsolva.
