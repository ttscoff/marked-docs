<!-- MT-DRAFT: machine translation; human review required -->

#<%= @title %>

Opzioni in {% prefspane Processor %}:

![Impostazioni: Processore][1]

[1]: images/screenshots/preferences-Processor.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Elabora Markdown con [process-markdown-with]

Elabora Markdown con
: Il processore CommonMark è preferito per gli utenti GitHub, MultiMarkdown è ideale per gli scrittori e Discount e Kramdown hanno scopi specializzati. **Apex (beta)** copre le funzioni per cui di solito si sceglie CommonMark, GitHub Flavored Markdown, MultiMarkdown o Kramdown. Vedi [Apex (beta)](Apex.html). Marked compensa alcune differenze tra la sintassi. Vedi __Aiuto->Riferimento Markdown__ per ulteriori informazioni.

Opzioni Apex
: Quando **Apex (beta)** è il processore predefinito, fai clic su **Configure Apex** per impostare sintassi, file di citazione e opzioni di indice. Vedi [Configurazione di Apex](Apex_Configuration.html).

Custom Regole
: fare clic sul pulsante Regole personalizzate per aprire l'Editor delle regole, in cui è possibile specificare diversi processori e trasformazioni di documenti da eseguire in base ai criteri di corrispondenza. Vedi [Processore personalizzato](Custom_Processor.html) per i dettagli.

Accesso completo al disco
: fare clic su **Concessione** per concedere a Marked l'autorizzazione a leggere i file all'esterno della sandbox quando si utilizzano processori personalizzati o altre funzionalità che richiedono un accesso ai file più ampio.

Per esplorare le differenze tra i processori, dai un'occhiata al [Markdown Dingus](Markdown_Dingus.html).

### HTML [html]

Genera ID sui titoli
: genera ID di intestazione in base al contenuto del tag h1-h6.

Utilizza ID note a piè di pagina casuali
: genera ID di note a piè di pagina casuali per evitare conflitti quando più documenti vengono visualizzati su una pagina.

Elabora Markdown all'interno di HTML
: per impostazione predefinita, il Markdown all'interno dei tag HTML viene solitamente ignorato. Questa opzione forza Marked a continuare l'elaborazione all'interno degli elementi del blocco. Tieni presente che alcuni markup potrebbero causare problemi.

### Rappresentazione [rendering]

Conserva le interruzioni di riga nei paragrafi
: Rispetta le interruzioni di riga nel testo del paragrafo, sostituendole con interruzioni rigide invece di concatenarle con la riga precedente.

Visualizza le caselle di controllo GitHub
: Render `- [ ]` e `- [x]` per creare caselle di controllo negli elenchi. Le caselle di controllo vengono visualizzate per l'anteprima ma non funzionano all'interno di Marked.

Usa GitHub :emoji:
: visualizza gli shortcode `:name:` come emoji in stile GitHub nell'anteprima.

\#Il testo è un tag
: consente agli hashtag (`#` immediatamente seguiti da testo senza spazi) di essere interpretati come tag, non come titoli. Questa funzionalità è predefinita per gli utenti Bear.

Tag di stile
: quando **#Il testo è un tag** è abilitato, visualizza i tag riconosciuti con lo stile capsula. I tag possono essere mostrati o nascosti da {% appmenu {{gear}}, Proofing, Show Comments %}.

![#Il testo è tag abilitato][textistag]

[textistag]: images/textistag.jpg @2x width=896px height=274px class=center

Incapsula ==evidenzia== e ~~elimina~~
: Se questa opzione è abilitata, il testo `==highlight==` verrà visualizzato come tag HTML `<mark>`, che apparirà come evidenziato in giallo a meno che non venga modificato diversamente da uno Stile. Inoltre, la sintassi `~~delete~~` verrà visualizzata con un tag `<del>`.

Visualizza come CriticMarkup
: Se questa opzione è abilitata, la sintassi `==highlight==` e `~~delete~~` verrà convertita in CriticMarkup, che potrà quindi essere visualizzato nelle visualizzazioni originale, markup e modificata. Disponibile quando **Incapsula ==evidenzia== e ~~elimina~~** è attivo.

Trasforma ~testo~ in sottolineatura
: Se questa opzione è abilitata, `~text~` circondato da singole tilde verrà visualizzato come sottolineato. Ciò è in conflitto con la sintassi MultiMarkdown per il pedice ed è disabilitato per impostazione predefinita.

Tratta +++ come interruzioni di pagina
: Se è attivo, una riga di tre o più caratteri `+` viene trattata come un'interruzione di pagina (come `<!--BREAK-->`). Compatibile con iA Writer. Disattivo per impostazione predefinita.

Converti // righe in commenti
: Se abilitato, le righe che iniziano con `//` vengono convertite in commenti CriticMarkup. Compatibile con iA Writer. Disattivato per impostazione predefinita.

Rimuovi le annotazioni di iA Writer
: Se è attivo, Marked rimuove il blocco di annotazioni di iA Writer alla fine del file prima dell'anteprima. Quel blocco è una riga `Annotations:` con un hash SHA-256, poi righe di intervalli `@nome` e `&nome`, spesso con un `---` da solo subito sopra. Disattivo per impostazione predefinita. Se dopo la riga `Annotations:` c'è prosa normale, il file non viene modificato.

Compatibilità con iA Writer
: Se è attivo, Marked supporta i blocchi di contenuto di iA Writer. Una riga che inizia con `/` seguito da un percorso di file (sono consentiti fino a tre spazi iniziali) include quel file: i file di testo e Markdown vengono inseriti, i file di codice diventano blocchi di codice e le immagini vengono mostrate. Un titolo facoltativo può seguire il percorso tra virgolette o parentesi. Una riga che contiene solo l'URL di un'immagine mostra l'immagine. Le righe dentro i blocchi di codice recintati e i blocchi `<pre>` non vengono mai convertite. Disattiva l'opzione se delle righe che iniziano con un percorso vengono sostituite quando non dovrebbero. Attivo per impostazione predefinita.
