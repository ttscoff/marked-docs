<!-- MT-DRAFT: machine translation; human review required -->

#<%= @title %>

Opzioni in {% prefspane Apps %}:

(Vedi [Supporto aggiuntivo per le app](Additional_Application_Support.html))

![Impostazioni: App][1]

[1]: images/screenshots/preferences-Apps.jpg @2x width=689px height=1031px class=preferencepane-scroll

### External Editors [external-editors]

Editor di testo
: seleziona un editor di testo per ricevere il documento corrente quando digiti {% kbd cmd E %}.

I collegamenti ai file di testo dovrebbero aprirsi in
: determina il comportamento di Marked quando un collegamento cliccato in una finestra di anteprima porta a un file di testo locale.

Modifica automaticamente i nuovi file
: Quando si utilizza il comando "Nuovo file", questa opzione aprirà automaticamente il file creato nell'editor esterno scelto.

Editor di immagini
: selezionare un'applicazione da aprire quando si fa clic con il pulsante destro del mouse su un'immagine locale e si seleziona "Modifica immagine".

Editor di annotazioni/markup delle immagini
: selezionare un'applicazione da aprire quando si fa clic con il tasto destro del mouse su un'immagine locale e si seleziona "Annota immagine".

Se non viene scelto alcun editor, Marked presenta un menu di applicazioni installate quando modifichi o annoti. Il menu include i comuni strumenti Markdown, immagini e annotazioni presenti sul tuo Mac, un'opzione **Altro…** per scegliere qualsiasi app da `/Applications` e **Usa sempre questa app** (abilitata per impostazione predefinita) per salvare la tua scelta come predefinita. Utilizza il pulsante Cancella (cerchio con una X) accanto a ciascun controllo Scegli in {% prefspane Apps %} per rimuovere una selezione e tornare al selettore.

### Impostazioni specifiche dell'applicazione [application-specific-settings]

Mostra commenti e annotazioni per impostazione predefinita
: se selezionato, le annotazioni effettuate nei documenti Scrivener, Fountain, Word e CriticMarkup verranno visualizzate evidenziate nell'anteprima. Deseleziona per nasconderlo completamente. Questi possono anche essere attivati ​​durante la lettura di un documento dal menu {% appmenu Gear, Proofing ({{ctrl}}{{cmd}}C)%}.
: quando i commenti sono abilitati, i commenti e le note a piè di pagina verranno visualizzati in una barra laterale. Passare il mouse sopra un commento indicherà il punto in cui si trova nel documento.

#### Hookmark [hookmark]

Risolvi gli URL hook:// nelle immagini/link
: Marked può leggere gli URL creati da Hookmark, risolvendoli nel loro percorso su disco.

#### Leanpub/GitBook [leanpubgitbook]

Abilita il supporto Leanpub
: interpreta i file denominati `Book.txt` come file indice e gestisce la sintassi Leanpub speciale.

Abilita il supporto GitBook
: interpreta i file denominati `SUMMARY.md` come file di indice per la documentazione di GitBook.

#### DocC [docc]

[(Informazioni sul supporto DocC)](DocC_Support.html)

Risolvi i riferimenti alle immagini DocC
: all'interno di un catalogo di documentazione `.docc`, risolvi i riferimenti `![](ImageName)` senza estensione alle immagini nella cartella del catalogo `Resources`, incluse le varianti `~dark` e `@2x`.

Risolvi varianti di immagine scure e @2x
: per le immagini locali con estensione file (`images/icon.png`), rileva i file associati `~dark` e `@2x` nella stessa cartella ed emette markup reattivo `<picture>`. Funziona con qualsiasi documento Markdown o HTML, non solo con i cataloghi DocC. Vedi [Varianti immagine](Image_Variants.html).

#### MarsEdit [marsedit]

Includi il titolo del post come titolo H1
: utilizza il titolo del post selezionato come intestazione Markdown.

Mostra i metadati come tabella
: se abilitato, i metadati come categorie e titoli verranno visualizzati come tabella Markdown nell'anteprima.

#### Cartelle [folders]

Visualizza in anteprima solo queste estensioni
: Quando si apre una cartella, Marked cercherà il documento modificato più di recente, utilizzando per impostazione predefinita estensioni come `md`, `mmd` e `html`.

Folder preview extensions
: Le estensioni che Marked cerca quando si apre una cartella. Disponibile quando **Visualizza in anteprima solo queste estensioni** è attivo. L'elenco qui sovrascrive l'impostazione predefinita.

#### Scrivener [scrivener]

[(Informazioni sul supporto Scrivener)](Scrivener_Support.html)

Includi i titoli dei documenti come titoli
: analizza il titolo delle pagine e delle pagine nidificate per creare intestazioni Markdown gerarchiche.

Add compile metadata when missing
: quando un progetto Scrivener non ha un documento `metadata` o un'intestazione MultiMarkdown esistente, anteponi Titolo e Autore dalle impostazioni di compilazione del progetto (`Settings/compile.xml`).

Apri i file .scriv in Scrivener quando vengono aperti in Marked
: quando un documento Scrivener viene aperto in Marked, lo apre automaticamente anche in Scrivener.

Presupponi formattazione Markdown
: Tratta i documenti raccoglitori come Markdown scritti in Scrivener (elenchi digitati, tabelle, recinzioni, righe vuote tra i paragrafi) anziché nella sola struttura rich-text Scrivener.

Tratta i return di Scrivener come
: Come interpretare Return in Scrivener durante la conversione in Markdown. **Automatico** segue **Presupponi formattazione Markdown**: interruzioni di riga morbide quando si assume Markdown, interruzioni di paragrafo quando non lo è. **Interruzioni di riga morbide (unisci righe)** uniscono i Return consecutivi in interruzioni morbide all'interno di un paragrafo (una riga vuota inizia un nuovo paragrafo; soggetto a **Conserva le interruzioni di riga nei paragrafi**). **Interruzioni di paragrafo (mantieni separate)** mantengono ogni Return come un paragrafo Markdown. Le tabelle con barre verticali e i blocchi di codice delimitati non sono interessati.

#### Word [word]

[(Informazioni su Microsoft Word)](Microsoft_Word.html)

Convert change tracking ↔ CriticMarkup
: se abilitato, il rilevamento delle modifiche nei documenti Word verrà convertito in CriticMarkup al momento dell'importazione e CriticMarkup verrà convertito nel rilevamento delle modifiche di Word durante l'esportazione di file DOCX.

Custom Word Styles folder
: Fai clic su **Open Custom Word Styles Folder…** per aprire la cartella in cui Marked cerca gli stili di esportazione DOCX personalizzati (`~/Library/Application Support/Marked/Custom Word Styles/` nelle build Direct e Setapp). Nella build del Mac App Store, Marked può chiedere prima l'accesso, poi ricorda quella cartella. Vedi [Lavorare con DOCX](Working_With_DOCX.html#adding-custom-export-styles).

#### Tree Outliner [tree-outliner]

[(Informazioni su Tree Outliner)](Tree_Outliner.html)

Titoli fino al livello
: Il titolo del documento è il titolo di livello 1. I livelli della struttura restano titoli fino a questo livello, e i nodi più profondi diventano elenchi annidati. Le note diventano paragrafi. Si usa quando **schemi Tree Outliner** è disattivo sotto **Incorpora come mappe mentali della Sirena**.

#### Mappe mentali e schemi [MindMapsOutlines]

Incorpora come mappe mentali della Sirena
: ciascuna casella di controllo controlla un formato incluso. Quando **attivo**, il file incluso viene convertito in un diagramma della mappa mentale della sirena (layout ad albero ordinato). Quando **disattivato**, Marked utilizza l'alternativa per quel formato.
: **Mind maps (iThoughts)** — iThoughts X (.itmz), MindManager (.mmap), FreeMind (.mm). Se attivo: mappa mentale della sirena. Se disattivato: iThoughts incorpora la sua immagine di anteprima; MindManager e FreeMind si convertono in elenchi Markdown nidificati.
: **File di FerventMind** (.fvmd). Se attivo: mappa mentale Mermaid. Se disattivo: il `preview.png` della mappa. Vedi [FerventMind](FerventMind.html).
: **OPML file** (.opml). Se attivo: mappa mentale della sirena. Se disattivato: elenco Markdown nidificato.
: **Elenchi strutturati di OmniOutliner** (.ooutline). Se attivo: mappa mentale della sirena. Se disattivato: elenco Markdown nidificato (o elenco di controllo, ove applicabile).
: **Elenchi strutturati di Bike**. Se attivo: mappa mentale Mermaid. Se disattivato: elenco Markdown nidificato. Vedi [Bike](Bike.html).
: **schemi Tree Outliner** (.treeoutline). Se attivo: mappa mentale Mermaid. Se disattivato: titoli ed elenchi Markdown. Vedi [Tree Outliner](Tree_Outliner.html).

#### Markdownifier [markdownifier]

Utilizza collegamenti in linea
: i documenti Markdown creati da Markdownifier utilizzeranno collegamenti in linea anziché di riferimento.
