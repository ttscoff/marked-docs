<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Il gobbo elettronico è una modalità di anteprima per leggere un documento ad alta voce. Carica un tema integrato a caratteri grandi, tiene la riga corrente in una fascia più chiara al centro e mette i controlli di riproduzione sull'anteprima. Il tema appartiene alla modalità. Non compare nel menu degli stili, e uno stile personale installato con lo stesso nome resta intatto.

## Entrare nel gobbo [entering-teleprompter]

Scegli {% appmenu Anteprima, Gobbo elettronico %}, oppure fai clic destro sull'anteprima e scegli **Gobbo elettronico**. Marked passa al tema del gobbo e mostra la barra dei controlli, in pausa nel punto in cui stavi già leggendo. Play o Segui la voce avviano il movimento. Entrare nella modalità non salta all'inizio e non passa a schermo intero.

Scegli di nuovo Gobbo elettronico, fai clic sulla **X** della barra o premi {% kbd esc %} per uscire. Se stai scrivendo in un campo di testo, {% kbd esc %} resta in quel campo. All'uscita Marked ripristina lo stile che stavi usando. Marked non ricorda il gobbo dopo aver chiuso l'app.

Il gobbo ha bisogno di un'anteprima che scorre in verticale. Non è disponibile per i documenti HTML né per i layout orizzontali.

## Controlli [controls]

La barra resta sull'anteprima, anche quando la barra degli strumenti della finestra è nascosta.

- **Play / Pausa** avvia o ferma tutto ciò che è in corso: lo scorrimento, Segui la voce e una registrazione. {% kbd space %} fa lo stesso. Tenere premuto il tasto non continua a commutare. Play riporta ciò che era in esecuzione prima della pausa. Se non c'era nulla, Play avvia lo scorrimento.
- **Riavvolgi** mette in pausa lo scorrimento, Segui la voce e una registrazione, poi salta all'inizio. La registrazione resta in pausa così puoi ricominciare la take dall'inizio. Resti nel gobbo.
- **Registra** cattura la tua voce come M4A. Vedi [Registrazione](#recording).
- **Segui la voce** fa scorrere l'anteprima mentre leggi. Vedi [Segui la voce](#follow-voice).
- **−** e **+** rallentano o accelerano lo scorrimento. La barra mostra la velocità in parole al minuto e un cronometro. Finché una take è aperta, l'orologio segue la registrazione. Altrimenti segue lo scorrimento e Segui la voce. Riavvolgi azzera l'orologio quando non stai registrando. I tasti di [Scorrimento automatico](Autoscroll.html) cambiano la stessa velocità.
- **X** esce dal gobbo.

## Segui la voce [follow-voice]

Segui la voce fa scorrere l'anteprima mentre leggi. Il comando è sulla barra del gobbo. Fai clic sul microfono e diventa rosso mentre Marked ascolta. Leggi più in fretta e l'anteprima sta al passo. Rallenta, inciampa o fermati, e aspetta.

Play e Segui la voce non funzionano insieme. Avviarne uno ferma l'altro. Fai di nuovo clic sul microfono per smettere di ascoltare. Questo non ferma una registrazione. {% kbd space %} mette in pausa lo scorrimento, Segui la voce e una registrazione insieme.

La prima volta, macOS chiede il riconoscimento vocale e il microfono. Il riconoscimento resta su questo Mac. Se il riconoscimento sul dispositivo non è disponibile per la lingua attuale, o non c'è un microfono collegato, Marked te lo dice e lascia Segui la voce spento.

Le pause temporizzate nel Markdown servono allo scorrimento costante. Segui la voce non le usa.

## Registrazione [recording]

Il cerchio accanto a Riavvolgi registra la tua voce mentre leggi. Il file è solo audio, salvato come M4A.

Registra apre le impostazioni prima che la take inizi:

- **Microfono** è il predefinito di sistema, oppure uno che scegli.
- **Inizia con** è Scorrimento automatico, Segui la voce o nient'altro. Nient'altro aspetta finché non premi Play o attivi Segui la voce.
- **Conto alla rovescia** è nessuno, 3, 5 o 10 secondi. Il conteggio appare sull'anteprima, poi la take inizia.
- **Salva registrazione** chiede dove mettere il file alla fine, oppure salva in una cartella che scegli.
- **Interrompi la registrazione alla fine del copione** chiude la take quando lo scorrimento o Segui la voce arriva alla fine. L'opzione è attiva finché non la disattivi.

Mentre l'audio viene scritto, il pulsante è un quadrato rosso. In pausa diventa un cerchio rosso tenue. Play, o {% kbd space %}, ferma insieme lo scorrimento, Segui la voce e la registrazione, poi li riporta. Disattivare Segui la voce da solo lascia la registrazione in corso. Riavvolgi mette in pausa la take e salta all'inizio, così puoi rileggere senza buttare l'audio.

Fai di nuovo clic sul pulsante di registrazione per terminare. Se avevi chiesto di essere interpellato, scegli dove salvare l'M4A. Se annulli, Marked tiene il file e lo mostra nel Finder. Una take senza audio viene scartata, e Marked dice che non è stato registrato nulla.

Il cronometro segue la registrazione finché una take è aperta. Corre solo mentre l'audio viene scritto, e Riavvolgi non lo azzera. Quando non stai registrando, l'orologio segue lo scorrimento e Segui la voce, e Riavvolgi lo azzera.

La prima volta che registri, macOS chiede il microfono. La registrazione non ha bisogno del riconoscimento vocale. È Segui la voce che ne ha bisogno.

## Stile e altre modalità [style-and-other-modes]

Il menu degli stili è attenuato mentre il gobbo è attivo, e i cambi di stile vengono ignorati. Lo stile salvato del documento non cambia, quindi l'esportazione usa di nuovo quello stile dopo l'uscita. Stampare con il gobbo attivo usa il tema del gobbo, perché quella è l'anteprima sullo schermo. Esci prima dalla modalità quando vuoi lo stile abituale in stampa.

Avviare il gobbo disattiva la modalità libro, la modalità di lettura e la lettura veloce. Attivarne una esce dal gobbo.

Se [CriticMarkup](CriticMarkup.html) è attivo, il gobbo mostra la vista modificata e nasconde la barra Markup, Originale e Modificato. All'uscita Marked ripristina la vista che stavi usando. Quella scelta temporanea non viene salvata come impostazione di CriticMarkup.

## Pause nel copione [pauses-in-the-script]

Puoi ancora inserire pause temporizzate nella sorgente Markdown. Quando quel punto raggiunge il centro dello schermo, lo scorrimento attende i secondi che hai impostato. Vedi [Pause di scorrimento automatico](Special_Syntax.html#pauses).
