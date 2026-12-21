<!-- MT-DRAFT: machine translation; human review required -->

#<%= @title %>

Opzioni in {% prefspane Advanced %}:

![Impostazioni: Avanzate][1]

[1]: images/screenshots/preferences-Advanced.jpg @2x width=689px height=1031px class=preferencepane-scroll

### YAML and Metadata [yaml-and-metadata]

YAML e metadati Pandoc
: - __Ignora:__ Lascia esattamente come esiste nel documento, utile se il tuo processore o preprocessore utilizza effettivamente YAML.
: - __Rimuovi prima del rendering__: il blocco YAML viene rimosso
: - __Converti in metadati MultiMarkdown:__ Converte il blocco di metadati YAML o Pandoc nel formato MultiMarkdown.

Elimina le intestazioni dei metadati MultiMarkdown
: Se abilitato, i metadati MultiMarkdown nella parte superiore del documento verranno rimossi prima del rendering.
: questo può essere utile se stai utilizzando un processore non MultiMarkdown che altrimenti visualizzerebbe i metadati nel documento renderizzato. I metadati vengono comunque letti prima della rimozione, quindi la sintassi specifica di Marked verrà comunque riconosciuta.

Memorizza nella cache le immagini esterne
: Marked non memorizza nella cache le immagini nell'anteprima per impostazione predefinita, poiché controlla le modifiche in quelle immagini e le aggiorna immediatamente. Se utilizzi immagini a cui viene fatto riferimento tramite un URL web, puoi attivare la memorizzazione nella cache di tali immagini per accelerare il rendering su connessioni più lente.

Analizza le statistiche di leggibilità
: Se preferisci non calcolare le [statistiche](Document_Statistics.html), l'elaborazione verrà disabilitata. Ciò può fornire alcuni miglioramenti delle prestazioni su documenti molto grandi. Il conteggio dei caratteri, delle parole e delle frasi continuerà a funzionare.

Usa Trova… di sistema
: questa opzione consentirà a Marked di riprendere qualsiasi termine di ricerca utilizzato più recentemente in un altro editor e qualsiasi cosa cercata in Marked diventerà la ricerca anche in altre applicazioni. Disabilitarlo rende la funzione di ricerca di Marked indipendente.

Usa ⌘E per Trova Con Selezione
: Per impostazione predefinita, {% kbd cmd E %} apre l'editor predefinito. Se questa opzione è abilitata, {% kbd cmd E %} funzionerà come nella maggior parte delle applicazioni di modifica del testo, utilizzando il testo selezionato per Trova e Apri nell'editor può essere attivato con {% kbd opt cmd E %}.

### Debug [debug]

Modalità di debug
: abilita la registrazione del debug. Utilizzalo per la risoluzione dei problemi e quando segnali un problema. Seleziona __Aiuto->Apri registro debug__ per visualizzare l'attività.

Debug output level
: Scegli **Tutto**, **Solo errori** o **Errori e avvertimenti**. **Tutto** mostra messaggi informativi, avvisi e messaggi di errore. Disponibile quando **Modalità di debug** è attiva.

### Settings Backup [settings-backup]

Import and export
: Esegui il backup o ripristina le Impostazioni di Marked come file `.markedprefs`. **Impostazioni di esportazione** scrive un file JSON che può essere usato per ripristinare le impostazioni o trasferirle su un nuovo computer. **Importa impostazioni** legge un file esportato in precedenza.
