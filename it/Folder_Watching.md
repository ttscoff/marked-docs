<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Rilascia una **cartella** di note di testo normale su Marked. Marked apre una finestra di anteprima che tiene sempre traccia del file idoneo **modificato più di recente** all'interno di quella cartella (.md, .txt, .markdown, ecc., corrispondente ai filtri del tipo di file di Marked).

Gli aggiornamenti vengono eseguiti ogni volta che viene salvato un file controllato: se il file più recente corrisponde a quello precedente, Marked scorre verso l'area di modifica rilevata; quando cambi documento, l'intera anteprima passa al file attivo.

## Funziona bene con nvUltra, nvALT e strumenti simili [works-well-with-nvultra-nvalt-and-similar-tools]

Le app per notebook che lasciano singoli file sul disco (classiche **nvALT**, **nvUltra**, librerie in stile **Notational Velocity**, cartelle Git sincronizzate, cartelle scratch di Dropbox, ecc.) si accoppiano naturalmente con la visualizzazione delle cartelle: scrivi in una finestra e mantieni Marked bloccato accanto ad essa senza riaprire manualmente le anteprime.

**nvUltra** offre anche **[Anteprima file in Marked](nvUltra.html)** nel suo menu contestuale quando vuoi aprire note specifiche in Marked direttamente, e **[Enable Marked Streaming Preview](nvUltra.html#streaming-preview)** nel menu Vista per un'anteprima dal vivo mentre scrivi. **nvALT** trasmette automaticamente mentre è aperto; vedi [nvALT](nvALT.html).

Marked espone anche lo stesso comportamento dell'osservatore sotto altri nomi di menu quando si consolidano molti piccoli capitoli in quella che sembra un'unica esperienza di lettura; vedere anche [Documenti multi-file](Multi-File_Documents.html) per i manoscritti che uniscono intenzionalmente più fonti Markdown.

## Revisiona una cartella [review-a-folder]

Quando devi leggere un gruppo di file in ordine, per esempio una serie di prompt generati o bozze di capitoli, attiva la modalità di revisione per la cartella. In una finestra di cartella scegli **Storia > Revisiona questa cartella**. Se stai guardando un singolo file, lo stesso comando apre la sua cartella in modalità di revisione.

![Barra laterale di revisione e avanzamento][folder-review]

In modalità di revisione:

- Marked apre il primo file che non hai ancora revisionato, nell'ordine dei nomi del Finder (`file2.md` viene prima di `file10.md`).
- **Storia > Segna come revisionato e successivo** (⌃⌘↩) spunta il file corrente e apre il successivo non revisionato.
- Il titolo della finestra e la barra laterale di revisione mostrano l'avanzamento, per esempio «42 / 118».
- Fai clic su un file nella barra laterale per aprirlo, o sulla sua casella per segnarlo come revisionato o non revisionato. Un trattino nella casella significa che il file è cambiato dopo la revisione, quindi conta di nuovo come non revisionato.
- Il menu a comparsa della barra laterale mostra tutti i file, solo quelli non revisionati o solo quelli revisionati. **Storia > Mostra barra laterale di revisione** nasconde o mostra la barra laterale.
- Salvare altri file nella cartella aggiorna il conteggio senza allontanarti dal file che stai leggendo.

Marked ricorda l'avanzamento di ogni cartella, e una cartella che stavi revisionando si riapre in modalità di revisione. La modalità di revisione elenca solo i file direttamente nella cartella, non quelli nelle sottocartelle. Oltre ai file Markdown e di testo, include documenti Word (`.docx`), OPML, Bike (`.bike` e `.biked`), strutture Tree Outliner e pacchetti TextBundle. Immagini, PDF, HTML e altri file sono esclusi. Scegli di nuovo **Revisiona questa cartella** per disattivare la modalità; l'avanzamento viene conservato.

Puoi anche attivare la revisione facendo clic destro sull'anteprima (lontano da un collegamento o un'immagine) e scegliendo **Revisiona questa cartella**.

[folder-review]: images/Folder_Review.jpg @2x width=512px height=415px class=center