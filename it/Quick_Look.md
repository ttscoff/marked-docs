# <%= @title %>

**Marked Quick Look** è un'app separata del Mac App Store che aggiunge un'estensione di anteprima Quick Look per i file Markdown e di testo normale. Premi la barra spaziatrice nel Finder (o usa Quick Look ovunque macOS lo consenta) per vedere un'anteprima HTML con stile invece del sorgente grezzo.

Marked Quick Look **non è incluso in Marked 3**. È un acquisto separato (**9,99 $** sul Mac App Store). <!-- MAS link: add App Store URL here when available -->

I> Marked Quick Look e Marked 3 sono prodotti indipendenti. Acquistare Marked non installa l'estensione Quick Look, e acquistare Marked Quick Look non include una licenza di Marked. L'anteprima include un pulsante facoltativo **Apri in Marked** quando Marked è installato.

## Cosa ottieni [what-you-get]

Marked Quick Look registra un'**estensione di anteprima Quick Look** che mostra `.md`, `.markdown`, `.mmd` e molti file di testo normale con la stessa cura visiva di Marked:

- **Elaborazione Apex** — basata su [Apex](https://github.com/ApexMarkdown/apex), un processore Markdown open source che supporta CommonMark, GitHub Flavored Markdown, MultiMarkdown, Kramdown e una modalità **Unified** che unisce funzioni di più varianti
- **Stili di anteprima di Marked** — nove temi integrati (GitHub per impostazione predefinita) più l'importazione di CSS personalizzato
- **Evidenziazione della sintassi**, **MathJax** e diagrammi **Mermaid** (script inclusi; non serve la rete)
- **CriticMarkup** nella vista markup
- **Apri in Marked** — passa da Quick Look all'anteprima completa di Marked quando Marked è installato

W> Le anteprime Quick Look sono di sola lettura. Gli include di file (`<<[file]`, `{{file}}` e sintassi simili) **non vengono espansi** in Quick Look. Compaiono come segnaposto evidenziati (`Included file: path`), così vedi dove verrebbe inserito il contenuto. Apri il documento in Marked per il rendering completo di più file.

## Installazione [installation]

1. Installa **Marked Quick Look** dal Mac App Store.
2. **Avvia l'app una volta** da `/Applications`. Così l'estensione Quick Look viene registrata in macOS.
3. Premi la **barra spaziatrice** su un file Markdown nel Finder per vederlo in anteprima.

L'app contenitore include una finestra **Impostazioni** ({% kbd cmd %},{% kbd , %}) dove puoi scegliere la modalità del processore Apex, lo stile di anteprima, il tema di evidenziazione della sintassi e gli interruttori per MathJax e Mermaid.

## Apex e le varianti di Markdown [apex-and-markdown-flavors]

Marked Quick Look usa [Apex](https://github.com/ApexMarkdown/apex) per tutto il rendering. Apex è sviluppato come processore autonomo ed è anche incorporato in Marked 3.

In Impostazioni, scegli una **modalità Apex** adatta al tuo modo di scrivere:

| Modalità | Ideale per |
| --- | --- |
| **Unified** (predefinita) | Funzioni Markdown miste tra le varianti |
| **CommonMark** | CommonMark rigoroso |
| **GFM** | GitHub Flavored Markdown |
| **MultiMarkdown** | Metadati, transclusione, note |
| **Kramdown** | Estensioni in stile Kramdown |

La modalità Unified è la scelta predefinita migliore per la maggior parte dei documenti. Cambia modalità se un file è stato scritto per un processore preciso e qualcosa viene reso in modo inatteso.

## Apri in Marked [open-in-marked]

Quando Marked 3 è installato, l'anteprima Quick Look può mostrare un pulsante **Apri in Marked** nella barra degli strumenti. Fai clic per passare il file a Marked, per l'anteprima dal vivo, l'esportazione, la correzione e l'espansione completa degli include.

Se Marked non è installato, il pulsante appare disattivato.

## Risolvere i conflitti di Quick Look [troubleshooting-quick-look-conflicts]

macOS permette a più app di registrare estensioni di anteprima Quick Look per il Markdown. Una sola estensione gestisce ogni anteprima, e **il plugin di un'altra app può avere la precedenza** su Marked Quick Look.

### Capire quale estensione è attiva [how-to-tell-which-extension-is-active]

Le anteprime di Marked Quick Look includono una barra **Apri in Marked** quando quell'opzione è attiva. Se vedi un layout diverso, il sorgente a spaziatura fissa senza stile, o lo stile di un'altra app, probabilmente sta vincendo un altro gestore Quick Look.

### Ripristinare la precedenza di Marked Quick Look [restore-marked-quick-look-precedence]

Dopo l'installazione o un aggiornamento, o dopo aver azzerato la cache di Quick Look, esegui questi passi:

1. **Avvia Marked Quick Look** una volta da `/Applications` (oppure Esegui da Xcode se stai provando una build di sviluppo).
2. Nel Terminale, registra e preferisci l'estensione:

```bash
pluginkit -a "/Applications/Marked Quick Look.app/Contents/PlugIns/MarkedQuickLookPreview.appex"
pluginkit -e use -i com.brettterpstra.MarkedQuickLook.preview
```

3. Azzera i servizi Quick Look:

```bash
killall quicklookd QuickLookUIService 2>/dev/null
```

4. Premi di nuovo la **barra spaziatrice** su un file `.md`.

Per svuotare le anteprime in cache:

```bash
qlmanage -r cache
```

### Disattivare temporaneamente un'estensione in conflitto [temporarily-disable-a-conflicting-extension]

Per confermare che un'altra app sta prevalendo su Marked Quick Look, disattiva la sua estensione con `pluginkit -e ignore -i BUNDLE_ID`, guarda un file in anteprima, poi ripristina con `pluginkit -e default -i BUNDLE_ID`.

Esempio — disattiva l'estensione Markdown di **Folder Quick Look**:

```bash
pluginkit -e ignore -i studio.appahead.AA7.Markdown-Quick-Look-Extension
```

### App che entrano spesso in conflitto [common-conflicting-apps]

Queste app (e altre) registrano estensioni di anteprima Quick Look che possono gestire i file `.md`:

| App | Bundle ID (estensione di anteprima) |
| --- | --- |
| **Folder Quick Look** | `studio.appahead.AA7.Markdown-Quick-Look-Extension` |
| **QLMarkdown** | `org.sbarex.QLMarkdown.QLExtension` |
| **Peek** | `com.bigzlabs.peek.peekextension` |
| **Highland Pro** | `com.quoteunquoteapps.highland.pro.qlplugin` |
| **Bear** | `net.shinyfrog.bear.Bear-Quicklook-Extension` |
| **Ulysses** | `com.soulmen.ulysses-setapp.quicklookextension` (Setapp) / `com.soulmen.ulysses.quicklookextension` |
| **Drafts** | `com.agiletortoise.Drafts-OSX.Drafts-OSX-QuickLookPreview` |
| **Scrivener** | `com.literatureandlatte.scrivener3.ScrivQuickLook` |
| **Black Ink** | `com.red-sweater.blackink2.quicklook` |

W> **iA Writer** assegna un proprio UTI (`net.ia.markdown`) ai file `.md` quando è installato. Marked Quick Look 1.0.2 e successivi gestiscono quell'UTI. **Folder Quick Look**, **QLMarkdown** e **Peek** sono anche fonti frequenti di conflitti.

Elenca le estensioni di anteprima registrate:

```bash
pluginkit -m -D -p com.apple.quicklook.preview -A -v | grep -i MarkedQuickLook
```

W> Non cercare `markdown` per verificare Marked Quick Look. Il suo bundle ID è `com.brettterpstra.MarkedQuickLook.preview` e non contiene la parola "markdown". Un `grep -i markdown` può non restituire nulla anche quando Marked Quick Look è installato e attivo. Per elencare gli altri gestori Markdown, esegui il comando `pluginkit` completo senza grep, oppure cerca un bundle ID preciso della tabella sopra.

Le estensioni segnate con `+` sono attivate in modo esplicito; usa `pluginkit -e use -i com.brettterpstra.MarkedQuickLook.preview` per portare Marked Quick Look in prima posizione.

### Vedi ancora il testo normale? [still-seeing-plain-text]

Se l'anteprima mostra il **sorgente a spaziatura fissa senza stile**, macOS sta usando il **Text.qlgenerator** integrato perché nessuna estensione di anteprima corrisponde all'UTI del file.

1. Conferma la registrazione con `pluginkit ... | grep -i MarkedQuickLook` (non `markdown`).
2. Controlla l'UTI assegnato al file: `mdls -name kMDItemContentType -name kMDItemContentTypeTree /path/to/file.md`
3. Controlla **Console.app** per gli errori di `MarkedQuickLookPreview`.
4. Reinstalla Marked Quick Look in `/Applications` e avvialo una volta.

Vedi la [guida alla risoluzione dei problemi di Marked Quick Look](https://github.com/ttscoff/MarkedQuickLook/blob/main/TROUBLESHOOTING.md) per un elenco completo dei passi.

### Build di sviluppo [development-builds]

Le build di debug di Xcode stanno in DerivedData e **non si registrano da sole**. Esegui l'app contenitore **Marked Quick Look** da Xcode (Cmd+R) dopo ogni build pulita, poi rilancia i comandi `pluginkit -a` e `pluginkit -e use` con il percorso DerivedData del tuo `.appex`.

## Argomenti correlati [related-topics]

- [Aprire i file](Opening_Files.html) — come Marked apre e controlla i documenti
- [Documenti multi-file](Multi-File_Documents.html) — sintassi degli include ed espansione completa in Marked
- [Scegliere un processore](Choosing_a_Processor.html) — opzioni del processore dentro Marked 3
- [Estensione Condividi](Share_Extension.html) — inviare file a Marked dal menu Condividi di sistema
