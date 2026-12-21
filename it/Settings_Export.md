<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Opzioni in {% prefspane Export %}:

(Vedi [Esportazione](Exporting.html) per maggiori informazioni)

![Impostazioni: Esporta][1]

[1]: images/screenshots/preferences-Export.jpg @2x width=920px height=1031px class=preferencepane-scroll

### Export Profiles [export-profile]

Profilo di esportazione
: Scegli un profilo salvato dal menu. I profili conservano un set completo di preferenze di esportazione per passare da un flusso all'altro (per esempio PDF di stampa o HTML web). Il profilo corrente si aggiorna quando cambiano le impostazioni. Vedi [Profili di esportazione](Exporting.html#export-profiles).

Nuovo
: Crea un nuovo profilo dalle impostazioni correnti.

Maneggio
: Apre il gestore profili per rinominare, duplicare o eliminare i profili.

### Print and PDF [printpdf]

Disabilita collegamenti/evidenziazioni per PDF/Stampa
: Rimuove la formattazione (sottolineatura e colore) dai collegamenti durante la stampa.

Includi l'URL come annotazione di testo
: Durante la stampa o l'esportazione PDF, l'URL di un collegamento appare dopo il testo collegato.

Incorpora immagini durante la copia HTML
: Se è attivo, la copia di HTML negli appunti cerca le immagini locali e le codifica in Base64 come URL di dati nel codice.

Stampa colori e immagini di sfondo
: Per impostazione predefinita Marked stampa o esporta con sfondo bianco. Attiva questa opzione per includere colori e immagini di sfondo degli stili personalizzati.

Includi evidenziazioni della modalità lettura
: Includi per impostazione predefinita le evidenziazioni di lettura salvate quando stampi o salvi come PDF.

Mostra commenti in Stampa/PDF
: Include i commenti CriticMarkup, Scrivener, Word e Fountain come testo evidenziato durante la stampa o l'esportazione PDF. Le note a piè di pagina sono già nel documento e non cambiano.

Evita titoli orfani
: Impedisce che il titolo della sezione successiva resti in fondo alla pagina senza il contenuto che lo segue.

Utilizza il primo H1 come titolo di riserva
: Con app come Bear o l'anteprima in streaming, questa opzione consente di sostituire il nome file con il contenuto del primo H1. Se sono specificati metadati "title", quelli hanno sempre la precedenza.

Aggiungi un titolo alla sezione delle citazioni
: Inserisce questo titolo prima dell'elenco dei riferimenti quando il documento non ne ha già uno.

Titolo
: Testo del titolo dell'elenco dei riferimenti. Il valore predefinito è Riferimenti. Questo campo è disponibile quando **Aggiungi un titolo alla sezione delle citazioni** è attivo.

Note prima delle citazioni
: Tiene le note sopra l'elenco dei riferimenti. Se è disattivato, l'elenco viene prima e le note dopo. Si applica quando Apex colloca l'elenco automaticamente. L'opzione non è disponibile mentre **Note a piè di pagina** è attivo.

Note a piè di pagina
: Colloca le note in fondo alla pagina in cui compaiono, invece che alla fine del documento. Il PDF impaginato e la modalità libro usano questa collocazione. Mentre è attiva, **Note prima delle citazioni** e **Prima delle note a piè di pagina** non sono disponibili.

Dimensione personalizzata del carattere per l'esportazione/stampa
: Se è attivo, tutto il testo viene ridimensionato in base alla dimensione in punti scelta (la base predefinita è 10 punti).

Custom dimensione del carattere per l'esportazione/stampa
: Dimensione in punti usata quando **Dimensione personalizzata del carattere per l'esportazione/stampa** è attivo. L'intervallo va da 8 a 24.

### Sommario [table-of-contents]

Stampa il sommario
: Include un sommario automatico nella stampa o nel PDF.

Interruzione di pagina dopo
: Passa a una nuova pagina dopo un sommario inserito. Disponibile quando **Stampa il sommario** è attivo.

TOC level H1 marker
: Sceglie il marcatore di elenco delle voci H1 del sommario. **TOC level H2 marker** fino a **TOC level H6 marker** impostano il marcatore di ogni livello più profondo. I livelli dopo H6 usano il marcatore H6.

### Definire i margini di stampa (specificati in punti) [margins]

Top margin
: Margine di stampa superiore, in punti. **Bottom margin**, **Left margin** e **Right margin** impostano gli altri tre lati.

### Intestazioni e piè di pagina: [headers-and-footers]

Configura carattere, logo, campi di intestazione e piè di pagina, formati di data e ora, inclusione nella prima pagina, offset della numerazione e bordi. I segnaposto includono `%title`, `%logo`, `%page`, `%total`, `%date`, `%time`, `%h1`, `%h2` e altri.

Vedi [Intestazioni e piè di pagina](Exporting.html#headers-and-footers) in [Esportazione](Exporting.html) per il riferimento dei segnaposto e gli esempi. Vedi [Formati di data e ora](Exporting.html#dateandtimeformats) per i codici di `%date` e `%time`.

Font:
: Carattere delle intestazioni e dei piè di pagina.

Header/footer font size
: Dimensione in punti del testo di intestazione e piè di pagina.

Intestazione a sinistra
: Testo o segnaposto del lato sinistro dell'intestazione. **Intestazione al centro** e **Intestazione a destra** impostano gli altri campi dell'intestazione. **Piè di pagina a sinistra**, **Piè di pagina al centro** e **Piè di pagina a destra** impostano i campi del piè di pagina.

Formato data
: Stringa di formato in stile strftime per `%date` nelle intestazioni e nei piè di pagina. Il valore predefinito è `%m-%d-%Y`. Vedi [Formati di data e ora](Exporting.html#dateandtimeformats).

Formato ora
: Stringa di formato in stile strftime per `%time` nelle intestazioni e nei piè di pagina. Il valore predefinito è `%I:%M %p`. Vedi [Formati di data e ora](Exporting.html#dateandtimeformats).

Header on first page
: Se è deselezionato, la prima pagina non stampa l'intestazione.

Footer on first page
: Se è deselezionato, la prima pagina non stampa il piè di pagina.

Offset numerazione pagine:
: Regola il numero da cui inizia la numerazione. Per esempio, se il sommario è sulla prima pagina e vuoi che la numerazione inizi dalla seconda, imposta l'offset su -1. La pagina 2 diventa la pagina 1 e il totale delle pagine viene adeguato.

Border below header
: Stampa una linea orizzontale sotto l'intestazione.

Border above footer
: Stampa una linea orizzontale sopra il piè di pagina.

Logo:
: Percorso dell'immagine usata per `%logo` in un'intestazione o in un piè di pagina.

**Ripristina formati predefiniti** si trova nella finestra di esportazione PDF, in Intestazioni e piè di pagina. Riporta le stringhe di data e ora a `%m-%d-%Y` e `%I:%M %p`.

### Interruzioni di pagina: [page-breaks]

Sostituisci le linee orizzontali con interruzioni di pagina
: Trasforma le linee orizzontali del documento in interruzioni di pagina. Forza anche le note su una nuova pagina.

Prima delle note a piè di pagina
: Mette le note, se ce ne sono, su una pagina propria alla fine del documento stampato. Non è disponibile mentre **Note a piè di pagina** è attivo.

Prima delle citazioni
: Inizia l'elenco dei riferimenti su una nuova pagina. Un titolo subito sopra resta con l'elenco.

Prima degli H1
: Usa i titoli di livello 1 come divisori di sezione, iniziandoli sempre su una nuova pagina.

Prima degli H2
: Usa i titoli di livello 2 come divisori di sezione, iniziandoli sempre su una nuova pagina.

Escludere il primo H1
: Ignora il primo titolo di livello uno del documento quando gli H1 servono da interruzioni di pagina. Questa casella compare quando **Prima degli H1** è attivo.

Show page breaks in preview
: Mostra una linea tratteggiata chiara dove le interruzioni sono inserite con la sintassi &lt;!\--BREAK\--&gt; o selezionando le opzioni di interruzione automatica nelle impostazioni di esportazione.
