<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Le mappe mentali e i contorni possono essere incorporati nell'anteprima di Markdown utilizzando la [sintassi di inclusione di Marked] [include] o la [sintassi del blocco IA Writer] [ia]. Il comportamento dipende dal formato del file e dall'impostazione "Incorpora mappe come diagrammi della sirena" in {% prefspane Apps %} in *Mappe mentali/Contorni*.

[include]: Multi-File_Documents.html
[ia]: Multi-File_Documents.html#ia-writer-block-syntax

## Formati supportati [supported-formats]

### iPensieri X (.itmz) [ithoughts-x-itmz]

I file delle mappe mentali di iThoughts sono archivi zip contenenti dati della mappa e un'immagine di anteprima opzionale. MindBuilder salva le mappe in questo stesso formato `.itmz`, e Marked le apre allo stesso modo.

### FerventMind (.fvmd) [ferventmind-fvmd]

Le mappe di FerventMind sono archivi zip che contengono `map.xml`, `text.md`, `preview.png` e `assets/`. Vedi [FerventMind](FerventMind.html). **FerventMind files**, sotto **Embed as Mermaid mind maps:**, trasforma una mappa inclusa in un diagramma Mermaid. Disattivo incorpora il `preview.png` della mappa.

### MindManager (.mmap) [mindmanager-mmap]

I file MindManager sono archivi zip contenenti `Document.xml`. Sono supportati anche i pacchetti MindManager decompressi (una cartella contenente `Document.xml`) e percorsi diretti a `Document.xml`.

### Mente libera (.mm) [freemind-mm]

I file delle mappe mentali di FreeMind utilizzano l'estensione `.mm` e memorizzano i dati come XML. Marked rileva il formato FreeMind controllando che il contenuto del file inizi con `<map`; in caso contrario (ad esempio, uno snippet di codice), il file viene incluso come testo semplice. I file FreeMind sono supportati per l'incorporamento della mappa mentale della sirena.

### OPML (.opml) [opml-opml]

OPML (Outline Processor Markup Language) è un formato XML per profili gerarchici, ampiamente utilizzato da delineatori e lettori di feed. iThoughts e altre app possono esportare in OPML. Le conversioni contrassegnate includevano file OPML in diagrammi della mappa mentale della sirena.

### Bike (.bike) [bike-bike]

Vedi [Bike](Bike.html) per aprire un file `.bike`. Le strutture Bike incluse seguono la casella **Bike outlines**: attiva, una mappa mentale Mermaid (il nome del file, senza `.bike`, è il nodo radice); disattiva, un elenco Markdown nidificato senza titolo del documento.

### OmniOutliner (.ooutline) [omnioutliner-ooutline]

Le strutture di OmniOutliner si includono allo stesso modo. La casella **OmniOutliner outlines** sotto **Embed as Mermaid mind maps:** sceglie tra un diagramma Mermaid e un elenco Markdown. Aprire un file OmniOutliner è descritto in [OmniOutliner e OPML](OmniOutliner_and_OPML.html).

### Tree Outliner (.treeoutline) [tree-outliner-treeoutline]

Vedi [Tree Outliner](Tree_Outliner.html). La casella **Tree Outliner outlines** controlla sia l'apertura di un file `.treeoutline` sia l'inclusione. Attiva, disegna una mappa mentale Mermaid con il titolo del documento come radice. Disattiva, compila titoli ed elenchi; **Headings through level** nel gruppo *Tree Outliner* stabilisce fino a che livello arrivano i titoli.

## Incorpora come mappe mentali Mermaid [embed-as-mermaid-mind-maps]

In {% prefspane Apps %}, sotto *Mappe mentali e strutture*, il gruppo **Embed as Mermaid mind maps:** ha una casella per formato:

- **Bike outlines**
- **Mind maps (iThoughts)** (copre anche FreeMind e MindManager)
- **FerventMind files**
- **OPML files**
- **OmniOutliner outlines**
- **Tree Outliner outlines**

Quando la casella di un formato è **attiva** (il valore predefinito per i formati supportati), Marked converte i file inclusi di quel tipo in diagrammi [Mermaid](https://mermaid.js.org/):

**iThoughts, FerventMind, MindManager, FreeMind, OPML, Bike, OmniOutliner e Tree Outliner** — Resi come diagrammi mindmap Mermaid con il layout ad albero ordinato. Per iThoughts e MindManager, le informazioni sulla forma (arrotondato, rettangolo, esagono e così via) vengono conservate quando sono disponibili. FreeMind (`.mm`) e OPML usano lo stesso formato di mappa mentale. Le strutture Bike (`.bike`) usano il nome del file incluso (senza estensione) come nodo radice. Tree Outliner usa il titolo del documento come radice. Le etichette dei nodi sono testo semplice (i collegamenti diventano il testo del collegamento; le attività compaiono come prefissi ☐ / ☑). Mermaid è incluso per impostazione predefinita in ogni anteprima Markdown.

Quando la casella di un formato è **disattivata**:

- **iThoughts** — L'immagine di anteprima integrata (`preview.png`) del file .itmz viene incorporata come immagine base64. Il testo alternativo usa il nome del file.
- **FerventMind** — Viene incorporata l'immagine di anteprima della mappa (`preview.png`).
- **MindManager** — La struttura viene incorporata come elenco Markdown nidificato.
- **FreeMind** — La struttura viene incorporata come elenco Markdown nidificato.
- **OPML** — La struttura viene incorporata come elenco Markdown nidificato (nessuna mappa mentale).
- **Bike** — La struttura viene incorporata come elenco Markdown nidificato (senza titolo del documento). Le righe di titolo sono in grassetto e le attività diventano caselle GitHub. Vedi [Bike](Bike.html).
- **OmniOutliner** — La struttura viene incorporata come elenco o elenco di spunta Markdown nidificato.
- **Tree Outliner** — La struttura viene compilata in titoli ed elenchi Markdown. Il titolo del documento è il titolo di livello 1, e **Headings through level** stabilisce fino a che livello arrivano i titoli. Vedi [Tree Outliner](Tree_Outliner.html).

## Includi la sintassi [include-syntax]

Utilizzare la stessa sintassi degli altri file include:

	<<[percorso/verso/map.itmz]
	<<[percorso/verso/map.fvmd]
	<<[percorso/alla/mappa.mmap]
	<<[percorso/alla/mappa.mm]
	<<[percorso/al/profilo.opml]
	<<[percorso/verso/profilo.bici]
	<<[path/to/outline.treeoutline]

Oppure con la sintassi del blocco iA Writer:

	/percorso/a/map.itmz

I percorsi possono essere relativi al documento principale o assoluti (iniziando con `/` o `~`). Per i dettagli vedere [Documenti multi-file](Multi-File_Documents.html).

## Conversione OPML [opml-conversion]

I file OPML utilizzano elementi `<outline>` nidificati con un attributo `text`. Quando "Incorpora come diagramma della Sirena" è abilitato (vedi [Impostazioni: App](Settings_Apps.html)), la conversione produce una mappa mentale della Sirena utilizzando lo stesso formato di iThoughts e MindManager:

- I contorni figli di `<body>` diventano il livello superiore (o i figli di una radice "Contorno" se sono presenti più elementi di livello superiore)
- I contorni nidificati definiscono la gerarchia
- Mancante o vuoto `text` viene visualizzato come `(unnamed)`
- Il testo è ripulito; i personaggi speciali vengono scappati per la Sirena

## Conversione bici [bike-conversion]

I file Bike `.bike` sono HTML con una `<ul>` radice ed elementi `<li>`. In modalità elenco, ogni riga è un elemento di elenco: le righe `data-type="heading"` sono in grassetto e le righe `data-type="task"` sono caselle GitHub (spuntate quando `data-done` ha un orario, o quando `data-checked` / `data-completed` è vero). La formattazione e i link nel testo del nodo diventano Markdown. Aprire un file `.bike` usa sempre questo elenco. Quando un file incluso è incorporato come mappa mentale Mermaid, il nome del file (senza estensione) è l'unico nodo radice e le etichette sono testo semplice per la sintassi mindmap di Mermaid.
