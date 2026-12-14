<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Marked 3 è un'app diversa da Marked 2. Si continua a scrivere altrove, e Marked continua a mostrare il documento quando lo si salva. Ciò che è cambiato è fin dove l'anteprima può portare un testo: una lettura lunga, un libro, un copione letto ad alta voce o un file di Word.

Questo è l'elenco breve. Il [registro completo delle modifiche](changelog.html) contiene ogni versione dalla 3.0.

## Leggere [read-it]

La [Modalità libro](Book_Mode.html) dispone l'anteprima come un libro da sfogliare, con una copertina, un indice e un punto ricordato. Usa la stessa impaginazione di un PDF impaginato, così l'anteprima corrisponde all'esportazione.

La [Modalità lettura](Reading_Mode.html) è per un documento lungo. Tiene il segno, mette a fuoco il blocco corrente e salva evidenziazioni che si possono commentare ed esportare.

Il [Gobbo elettronico](Teleprompter.html) serve per leggere ad alta voce. Passa a un tema a caratteri grandi e a una barra di controllo, con riproduzione, pausa e riavvolgimento. [Segui la voce](Teleprompter.html#follow-voice) scorre mentre si parla, e la [Registrazione](Teleprompter.html#recording) salva la presa come M4A.

[Deck](Deck.html) presenta l'anteprima come diapositive, con note del relatore, build degli elenchi, transizioni, sei temi e la modalità Presenta su un secondo display. Una panoramica delle diapositive, raggruppata in base alle intestazioni `#`, permette di passare rapidamente a qualsiasi punto. Scorri fino a Modifica può seguire le tue modifiche attraverso la presentazione.

## Consegnare [hand-it-off]

Il supporto per [Word](Working_With_DOCX.html) è stato riscritto. Si apre un DOCX e Marked lo trasforma in Markdown pulito, con le revisioni come CriticMarkup. L'esportazione scrive un DOCX con stili Word veri, intestazioni e piè di pagina.

Marked compila i progetti di [Scrivener 3](Scrivener_Support.html) e aggiorna l'anteprima al salvataggio. Fa questo lavoro da solo, senza gli script esterni da cui dipendeva Marked 2.

[CriticMarkup](CriticMarkup.html) è stato riscritto allo stesso modo. L'anteprima può mostrare il markup, l'originale e il testo modificato, e l'elaborazione non dipende più da script esterni.

## Metterlo al lavoro [put-it-to-work]

Le [regole personalizzate](Custom_Processor.html) eseguono un processore, un comando di shell o una trasformazione del testo quando un file corrisponde a un nome, a un percorso o a qualcosa nel testo.

[Revisiona una cartella](Folder_Watching.html#review-a-folder) scorre i file di una cartella in ordine, con una barra laterale e l'avanzamento nel titolo della finestra, e spunta ciascuno mentre si legge.

[Chiedi informazioni sul documento](AI_Ask_About_Document.html) riassume un documento e risponde a domande su di esso con Apple Intelligence, sul Mac.

L'[esportazione EPUB](EPUB_Export.html#designing-a-cover) può disegnare una copertina da un colore, una sfumatura, un logo o un'immagine intera, in qualsiasi font installato sul Mac.
