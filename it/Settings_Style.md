# <%= @title %>

Le opzioni nel {% prefspane Style %}:

![Impostazioni: Stile][1]

[1]: images/screenshots/preferences-Style.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Stili [styles]

Stile predefinito
: Lo stile selezionato qui verrà caricato per tutte le nuove finestre, a meno che non sia [indicato uno stile specifico del documento nei metadati](Per-Document_Settings.html) (ad es. "Marked Style: Grump").

Default preview font size (px)
: Se vuoto, usa la dimensione dello stile. Un numero positivo imposta la dimensione del carattere radice dell'anteprima in pixel CSS. Le immagini restano della stessa dimensione. L'esportazione e la stampa non usano questa dimensione.

Gestisci stili
: Apre la finestra [Gestione stili](Style_Manager.html). Aggiungi file CSS dal tuo disco per farli comparire nei menu di selezione degli stili. Usa il pulsante `Add New Style` oppure trascina i file CSS in questa finestra. Trascina per riordinare e usa le caselle di controllo per attivare o disattivare gli stili.

Altri temi
: Apre la galleria di temi online per sfogliare e installare stili aggiuntivi.

Tieni traccia delle modifiche CSS
: Quando questa opzione è attiva, Marked monitorerà lo stile corrente per rilevare modifiche su disco, facilitando la modifica di stili personalizzati e lo sviluppo web.

CSS aggiuntivi
: Il CSS aggiunto qui viene inserito dopo il foglio di stile normale di ogni tema. È una sovrapposizione parziale, non un sostituto completo del tema.
: Marked riscrive i selettori in questo campo (ad esempio, le regole di stampa dovrebbero usare `body.mkprinting #wrapper …`). Non esiste alcun controllo di dimensione o validità --- vedi [Creare CSS personalizzato](Writing_Custom_CSS.html#additional-css-settings).
: Questo si applica a tutti i documenti e a tutti gli stili, incluso l'export HTML quando gli stili sono inclusi. Se vuoi applicare CSS personalizzato ai documenti in base a determinate condizioni, usa Regole personalizzate in {% prefspane Processor %}.

### Math and Code [math-and-code]

Evidenziazione della sintassi
: Attiva l'evidenziazione della sintassi di highlight.js per i [blocchi di codice](Syntax_Highlighting.html).

Syntax theme
: Il tema usato per i blocchi di codice con evidenziazione della sintassi. Disponibile quando **Evidenziazione della sintassi** è attiva.

Solo se la lingua è specificata
: L'evidenziazione della sintassi verrà applicata solo ai blocchi di codice delimitati (fenced) per cui è stato specificato un linguaggio.

Mostra i numeri di riga nei blocchi di codice
: Quando l'evidenziazione della sintassi è attiva, visualizza i numeri di riga sui blocchi evidenziati (con sostituzioni `linenums` / `nolinenums` per blocco).

MathJax
: Carica [MathJax](MathJax.html) per visualizzare le equazioni MathML.

MathJax source
: Scegli **Locale** (incluso) o **CDN**. Disponibile quando **MathJax** è attivo.

KaTeX
: Carica [KaTeX](MathJax.html#katex) come alternativa a MathJax. È possibile selezionare solo uno dei due.

Number equations
: Se applicabile, Marked aggiungerà numeri di figura alle equazioni renderizzate.

Equazioni numeriche attivate
: Scegli **Left** o **Right** per la numerazione. Disponibile quando **Number equations** è attivo.

Solo AMS
: Se usi MathJax, numera solo le equazioni AMS. Disponibile quando **Number equations** è attivo.

Advanced MathJax configuration (JSON)
: Fai clic su **Configurazione avanzata** per aprire un foglio per la configurazione personalizzata di MathJax. Vedi [MathJax](MathJax.html).

Diagrammi di panoramica e zoom
: Quando sono presenti diagrammi Mermaid, abilita lo zoom con {% kbd cmd %}-scroll e la panoramica facendo clic e trascinando.

Renderizza SVG in blocchi di codice
: Disegna i blocchi ```svg come immagini. Disattiva per mostrare il codice SVG.

### Impaginazione e tipografia [layout-and-typography]

Lo stile letterale (codice) blocca come poesia
: Se selezionata, il codice indentato con tabulazioni, delimitato o incluso viene visualizzato come poesia invece che come blocco di codice (senza syntax highlighting, con uno stile speciale a seconda del tema).

Consenti ai temi di racchiudere il testo all'interno di blocchi di codice
: Se selezionata, i temi possono causare il ritorno a capo all'interno dei blocchi `pre>code`. Se deselezionata, l'overflow orizzontale scorrerà sempre.

Incapsula sempre il codice
: Forza il ritorno a capo nei blocchi di codice indipendentemente dalle impostazioni del tema (sovrascrive il comportamento di ritorno a capo del tema).

Rileva e modella il testo RTL
: Rileva la lingua per ogni elemento del documento e applica di conseguenza lo stile da destra a sinistra.

Abilita struttura per le estensioni
: Attiva automaticamente la modalità Struttura per i file con le estensioni elencate.

Utilizza lo stile APA
: Usa strutture in stile APA invece del formato Decimale predefinito.

Circonda i marcatori delle note a piè di pagina con parentesi quadre
: Se selezionata, usa la formattazione predefinita di MultiMarkdown per i marcatori delle note a piè di pagina ([1]). Deseleziona per rimuovere le parentesi quadre.

Genera virgolette e punteggiatura tipograficamente corrette
: Usa SmartyPants per le virgolette intelligenti, la conversione dei puntini di sospensione e altre funzioni tipografiche (MultiMarkdown).

Previeni le vedove nei titoli e nei paragrafi
: Forza uno spazio unificatore (non interrompibile) tra le ultime due parole di titoli e paragrafi, per evitare che una singola parola vada a capo da sola.

Sillabazione automatica nei paragrafi
: Consente alle parole di andare a capo automaticamente tramite la sillabazione.

Limita la larghezza del testo in Anteprima a
: Imposta una larghezza massima per il corpo dell'anteprima.

Maximum text width (pixels)
: La larghezza del corpo dell'anteprima, in pixel, quando **Limita la larghezza del testo in Anteprima a** è attiva.
