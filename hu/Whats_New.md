<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

A Marked 3 más alkalmazás, mint a Marked 2. Ön továbbra is máshol ír, a Marked pedig továbbra is mentéskor mutatja a dokumentumot. Ami változott: meddig viheti el az előnézet a szöveget. Hosszú olvasás, könyv, hangosan felolvasott szöveg vagy Word-fájl.

Ez a rövid lista. A [teljes változásnapló](changelog.html) tartalmazza a 3.0 óta megjelent minden verziót.

## Olvasás [read-it]

A [Könyvmód](Book_Mode.html) könyvként rendezi el az előnézetet, amelyet lapozni lehet, borítóval, tartalomjegyzékkel és megjegyzett hellyel. Ugyanazt a tördelést használja, mint a lapokra osztott PDF, így az előnézet megegyezik az exporttal.

Az [Olvasási mód](Reading_Mode.html) hosszú dokumentumhoz való. Megjegyzi a helyet, kiemeli az aktuális blokkot, és olyan kiemeléseket ment, amelyeket megjegyzéssel láthat el és exportálhat.

A [Teleprompter](Teleprompter.html) hangos felolvasáshoz való. Nagy betűs témára és vezérlősávra vált, lejátszással, szünettel és visszatekeréssel. A [Hang követése](Teleprompter.html#follow-voice) görget, miközben Ön beszél, a [Felvétel](Teleprompter.html#recording) pedig M4A-ként menti a felvételt.

[Deck](Deck.html) diákként jeleníti meg az előnézetet, előadói jegyzetekkel, listaépítéssel, átmenetekkel, hat témával, valamint Bemutatás funkcióval egy második kijelzőn. A diaáttekintő, amelyet a `#` címsoraid csoportosítanak, lehetővé teszi, hogy bárhová ugorj. A Görgessen a Szerkesztés lehetőséghez követni tudja a szerkesztéseidet a diasoron keresztül.

## Átadás [hand-it-off]

A [Word](Working_With_DOCX.html)-támogatás újraírva. Nyisson meg egy DOCX-et, és a Marked tiszta Markdownná alakítja, a változáskövetést CriticMarkupként. Az export valódi Word-stílusokkal, élőfejjel és élőlábbal ír DOCX-et.

A Marked maga fordítja a [Scrivener 3](Scrivener_Support.html)-projekteket, és mentéskor frissíti az előnézetet. Ezt a külső szkriptek nélkül végzi, amelyekre a Marked 2 támaszkodott.

A [CriticMarkup](CriticMarkup.html) ugyanígy újraírva. Az előnézet meg tudja mutatni a jelölést, az eredetit és a szerkesztett szöveget, és a feldolgozás már nem függ külső szkriptektől.

## Munkába állítás [put-it-to-work]

Az [egyéni szabályok](Custom_Processor.html) processzort, shell-parancsot vagy szövegátalakítást futtatnak, ha egy fájl egyezik egy névvel, egy elérési úttal vagy valamivel a szövegben.

Az [Egy mappa átnézése](Folder_Watching.html#review-a-folder) sorban végigmegy a mappa fájljain, oldalsávval és a folyamat jelzésével az ablak címében, és olvasás közben kipipálja őket.

A [Kérdezzen a dokumentumról](AI_Ask_About_Document.html) összefoglal egy dokumentumot, és kérdésekre válaszol róla az Apple Intelligence segítségével, a Macjén.

Az [EPUB-export](EPUB_Export.html#designing-a-cover) borítót készíthet egy színből, egy színátmenetből, egy logóból vagy egy teljes képből, a Macre telepített bármely betűtípussal.
