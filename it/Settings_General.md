<!-- MT-DRAFT: machine translation; human review required -->

#<%= @title %>

Opzioni in {% prefspane General %}:

![Impostazioni: Generale][1]

[1]: images/screenshots/preferences-General.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Barra di stato [status-bar]

Mostra selettore stile
: mostra il selettore di stile nella barra inferiore della finestra di anteprima.

Mostra il conteggio delle parole
: mostra il conteggio delle parole (e il pulsante delle statistiche) nella barra inferiore della finestra di anteprima.

Mostra invece il conteggio dei caratteri
: Il contatore nella barra di stato mostra caratteri anziché parole. Questa opzione è disponibile quando **Mostra il conteggio delle parole** è attivo.

Il conteggio delle parole esclude
: i calcoli del conteggio delle parole possono ignorare qualsiasi combinazione di:

- **Note/Citazioni**
- **Blockquote**
- **Blocchi di codice rientrati** (i blocchi di codice protetti sono sempre esclusi)
- **Didascalie delle immagini**

### Scorciatoie [shortcuts]

Fare clic sul campo del collegamento per registrare una combinazione di tasti di scelta rapida che attiva un evento:

Attiva Marked
: Passa a Selezionato quando si preme questo tasto di scelta rapida in qualsiasi applicazione.

Visualizza in Marked la finestra corrente
: porta in primo piano la finestra di anteprima contrassegnata in primo piano (ultima attiva) senza uscire dall'applicazione corrente.

Apri la tavolozza delle azioni
: apre la palette dei comandi [Azioni rapide](Quick_Actions.html) mentre è attivo Segnato. Questa scorciatoia si applica a {% appmenu File, Quick Actions… %} e funziona solo all'interno di Marked (non da altre applicazioni).

Reimposta avvisi
: ripristina tutte le finestre di dialogo di avviso precedentemente ignorate in modo che possano essere visualizzate nuovamente.

### Finestra [window]

Ripristina i documenti aperti all'avvio di Marked
: Se abilitato, Marked riapre i documenti che erano aperti l'ultima volta che sei uscito. Disattiva questa opzione per iniziare senza finestre. Questa impostazione è Marked specifica e indipendente dall'opzione Dock **Chiudi le finestre quando esci da un'applicazione**.

Riporta lo stato attivo sull'app precedente
: se abilitato, se un'azione di aumento/avvio dell'aggiornamento fa sì che Marked venga messo a fuoco in primo piano, lo stato attivo della tastiera viene restituito all'app che era in primo piano prima dell'aggiornamento (ad esempio l'editor di testo). Quando disabilitato, Marked non esegue mai questo trasferimento del focus. Se Marked non diventa in primo piano, questa opzione non ha effetto.

Porta in primo piano il documento aggiornato
: quando un'anteprima viene aggiornata, seleziona la sua scheda o ordina la sua finestra in primo piano **all'interno di Solo contrassegnati**. Se un'altra applicazione è in primo piano (ad esempio il tuo editor di testo), Marked rimane in background: viene selezionata la scheda corretta in modo che sia pronta quando torni a Marked. Per visualizzare l'anteprima sopra tutte le applicazioni senza attivare Contrassegnate, utilizza invece **Porta in primo piano finestra durante l'aggiornamento**.

Porta in primo piano finestra durante l'aggiornamento
: quando viene rilevata una modifica in un file controllato, la finestra di anteprima per quel documento si alzerà sopra le altre finestre sul desktop senza attivare Contrassegnato.

Traslucido sullo sfondo
: dissolve la finestra quando non è a fuoco. Utilizza il cursore **Window opacity** per impostare l'opacità.

Disattiva le funzionalità ad uso intensivo di memoria sui documenti di grandi dimensioni
: disabilita alcune funzionalità che richiedono un utilizzo intensivo del processore, come i titoli comprimibili quando i documenti superano i 100.000.

Nuovi documenti aperti in
: Scegli **Separate windows**, **Follow system** (l'impostazione delle schede di macOS) o **Tab in current window**. Quando utilizzi le schede, naviga con {% kbd cmd shift [/] %} e il [pannello di apertura rapida](Quick_Open.html).

Usa ⌘1–⌘9 per selezionare gli stili
: Selezionata per impostazione predefinita, così {% kbd cmd 1 %} fino a {% kbd cmd 9 %} selezionano gli stili. Deselezionala per usare invece {% kbd cmd 1 %} fino a {% kbd cmd 8 %} per passare a quella scheda (e {% kbd cmd 9 %} per l'ultima scheda). Le scorciatoie degli stili iniziano allora da {% kbd opt cmd 1 %}. Vedi [Usare ⌘1–⌘9 per i pannelli](Style_Manager.html#cmd-number-tabs).

File aperti dal Finder
: Scegli cosa succede quando apri un singolo file Markdown dal Finder, dal Dock o con Apri con. **Segui «Nuovi documenti aperti in»** (impostazione predefinita) lo apre in una nuova finestra o scheda, come sopra. **Sostituisci il documento in primo piano** inserisce invece il file nella finestra Marked in primo piano, così rivedere molti file dal Finder non accumula finestre o schede. La sostituzione compare comunque nel menu Cronologia e puoi tornare indietro con {% kbd cmd [ %}. Aprire più file insieme, aprire un file già aperto e aprire file dall'interno di Marked (ad esempio con [Apertura rapida](Quick_Open.html)) si comportano come al solito. Vedi anche [Sfogliare i file di una cartella](Document_Navigation.html#browsing-a-folder-of-files).
