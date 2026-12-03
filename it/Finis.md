# <%= @title %>

Trascina un progetto Finis su Marked per vedere in anteprima il libro compilato. Un progetto Finis è un pacchetto `.finis`. Ogni capitolo è un file Markdown, e `.finis/project.json` conserva l'ordine di lettura e le regole di compilazione.

## Aprire un progetto [opening-a-project]

Apri il pacchetto `.finis` stesso. Marked compila il libro e lo mostra in un'unica anteprima. Il titolo della finestra è il titolo del progetto, oppure il nome del pacchetto se il progetto non ha un titolo.

Premi **⌘E** per aprire il progetto in Finis.

Salvare `project.json` o un capitolo che fa parte del libro aggiorna l'anteprima.

## Cosa Marked lascia fuori [what-marked-leaves-out]

Marked segue le regole di compilazione che Finis usa per il libro:

- I documenti e le cartelle non inclusi vengono omessi. Lasciare fuori una cartella omette anche tutto quello che contiene.
- Le note e i documenti guida vengono omessi.
- Gli stati nell'elenco di esclusione del progetto vengono omessi.
- Gli elementi nel cestino di Finis vengono omessi.

Marked non offre un pannello per scegliere i capitoli a mano, e non applica le dimensioni di pagina, la copertina o le impostazioni dei media di Finis. L'anteprima è il Markdown compilato.

## Parti e capitoli [parts-and-chapters]

Quando il progetto compila le cartelle come parti, ogni cartella di primo livello è una parte. Il suo titolo è di livello 1, e ogni documento al suo interno inizia su una nuova pagina.

Quando il progetto compila le cartelle come capitoli, ogni cartella di primo livello è un capitolo. I documenti al suo interno sono scene e restano sulla stessa pagina.

Se il progetto non imposta una modalità per le cartelle, Marked usa le parti quando una cartella di primo livello contiene un'altra cartella che a sua volta contiene documenti inclusi. Altrimenti usa i capitoli. Un libro fatto solo di documenti, senza cartelle, non ha titoli di parte o di capitolo e non ha interruzioni di pagina tra quei documenti.

## Interruzioni di pagina [page-breaks]

Un documento impostato sulla propria pagina inizia e finisce con un'interruzione di pagina. Marked toglie il primo titolo Markdown di quel documento, così non si ripete sotto il titolo generato. I titoli setext restano come sono.

Le interruzioni di pagina adiacenti si riducono a una sola.

## Titoli [headings]

I titoli delle cartelle usano il nome della cartella, oppure il testo del titolo che il progetto imposta per quella cartella. Il livello parte da 1 e aumenta di uno per ogni cartella nidificata, fermandosi al livello 6. Se il progetto chiede un avviso quando un titolo è più profondo del livello 6, l'anteprima usa comunque il livello 6 e mostra una nota di una riga.

Un documento riceve un titolo generato solo quando il progetto chiede i titoli dei documenti, oppure quando quel documento chiede un titolo e il progetto non disattiva i titoli dei documenti. Marked toglie un `.md` finale solo quando usa il nome del file come titolo. Se il file inizia già con lo stesso titolo, Marked non lo aggiunge di nuovo.

La numerazione si applica solo ai titoli che Marked inserisce. Lo stile segue l'impostazione di numerazione del progetto: nessuna, araba, romana o in parole. Le etichette seguono la lingua del progetto per inglese, italiano, francese, tedesco, spagnolo e portoghese. Le altre lingue usano etichette inglesi e numeri arabi.

## Frontespizio [front-matter]

Quando il progetto include un frontespizio, Marked aggiunge un blocco MultiMarkdown con titolo, sottotitolo, autore e lingua che hanno un valore. Se il primo documento incluso inizia già con metadati YAML o MultiMarkdown, Marked lascia quel blocco com'è e non ne aggiunge un altro.

## Immagini [images]

I percorsi relativi di immagini e collegamenti vengono riscritti dalla cartella del capitolo al pacchetto del progetto, così le immagini conservate nel progetto compaiono comunque nell'anteprima unita. Gli indirizzi web, i collegamenti email e i collegamenti che iniziano con `#` restano invariati. Un percorso che uscirebbe dal pacchetto resta invariato.
