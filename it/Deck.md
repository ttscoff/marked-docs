<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Deck trasforma un documento Markdown in diapositive nell'anteprima. Interruzioni, note del relatore e sequenze di comparsa usano la stessa sintassi di Deckset e Pandoc. Marked continua a eseguire il processore corrente del documento, compreso un processore personalizzato. Il tema del deck appartiene alla modalità: non è nel menu degli stili e, quando esci, torna lo stile del documento.

## Entrare in Deck [entering-deck]

Scegli {% appmenu Anteprima, Deck %}. Se un file inizia con `deck: true` e per quel documento non c'è nessuna scelta salvata, si apre in Deck. Una scelta già fatta per il documento ha la precedenza sul file. `deck: false` mantiene Deck disattivato solo quando non c'è nessuna scelta salvata.

Per ogni documento, Marked ricorda se Deck era attivo, su quale diapositiva ti trovavi e se hai attivato [Scorri fino a Modifica](#deck-scroll-to-edit) per il deck. La diapositiva viene ricordata in base alla riga in cui inizia. Se esci da Marked durante Present, al successivo avvio si apre in prova, non in Present.

Deck non è disponibile per un'anteprima HTML. Se non è possibile caricare il tema del deck, Deck resta disattivato e la barra di stato indica che il tema del deck non è stato caricato.

Scegli di nuovo **Deck**, oppure fai clic su **Exit** nella barra, per uscire. Se Present è in esecuzione, termina per primo. All'uscita viene ripristinato lo stile del documento e il menu degli stili torna attivo.

## Prova [rehearsal]

L'anteprima mostra una diapositiva in un riquadro 16:9, oppure 4:3 quando il file indica `ratio: 4:3`. Il riquadro è inserito con bande su un palco scuro e scalato per adattarsi. Una barra lungo il bordo inferiore mostra **Deck**, il numero di diapositive (`3 / 12`), le frecce per precedente e successiva, un pulsante di panoramica, i menu del tema e dell'aspetto, un pulsante di riproduzione per **Present** e **Exit**. Passa il puntatore su un pulsante per vederne il nome. Le note del relatore per la diapositiva corrente si trovano in quella barra e scorrono. Se la diapositiva è più alta del riquadro, la barra mostra **Overflow**. La vista del pubblico no.

Il menu degli stili è disattivato mentre Deck è attivo e le modifiche di stile vengono ignorate. Lo stile salvato del documento non cambia.

Quando l'anteprima è il first responder:

- {% kbd right %}, {% kbd down %}, {% kbd space %} o {% kbd pgdn %}: passo successivo, poi diapositiva successiva.
- {% kbd left %}, {% kbd up %} o {% kbd pgup %}: passo precedente. Dal primo passo di una diapositiva, mostra la diapositiva precedente completamente costruita.
- {% kbd cmd left %} o {% kbd home %}: prima diapositiva.
- {% kbd cmd right %} o {% kbd end %}: ultima diapositiva, completamente costruita.
- {% kbd o %}: apre la [panoramica delle diapositive](#overview). {% kbd o %} o {% kbd esc %} la chiude di nuovo.
- {% kbd e %} e {% kbd shift E %}: diapositiva successiva e precedente con una modifica, quando [Scorri fino a Modifica](#deck-scroll-to-edit) è attivo per il deck.
- {% kbd esc %} non esce da Deck.

Questi tasti mantengono il loro significato abituale mentre scrivi nell'editor del sorgente o in un altro campo di testo.

Se [CriticMarkup](CriticMarkup.html) è attivo, Deck mostra il testo accettato per tutto il tempo in cui la modalità è attiva. All'uscita viene ripristinata la vista che stavi usando. Questa scelta temporanea non viene salvata come impostazione di CriticMarkup.

Un salvataggio durante la prova ricostruisce il deck e resta sulla diapositiva che contiene la riga memorizzata.

### Panoramica delle diapositive [overview]

Premi {% kbd o %} o fai clic sul pulsante di panoramica nella barra per vedere tutte le diapositive come riquadri, nel tema e nell'aspetto correnti. La diapositiva in cui ti trovi ha il numero evidenziato. I tasti freccia spostano il contorno, {% kbd home %} e {% kbd end %} passano al primo e all'ultimo riquadro, e {% kbd return %} o {% kbd space %} vanno alla diapositiva evidenziata. Puoi anche fare clic su un riquadro. Premi {% kbd o %} o {% kbd esc %}, oppure fai clic fuori dai riquadri, per chiudere la panoramica senza spostarti.

Se almeno due diapositive iniziano con un titolo di livello 1 (`# Title`), la panoramica raggruppa i riquadri in sezioni. Ogni sezione ha un'intestazione con il testo del titolo e il numero di diapositive, e inizia su una nuova riga. Le diapositive che precedono la prima diapositiva `# ` si trovano in un gruppo senza etichetta in alto. Fai clic su un'intestazione per andare alla prima diapositiva di quella sezione. Premi {% kbd [ %} o {% kbd ] %} per spostare il contorno alla sezione precedente o successiva; le frecce su e giù proseguono nella sezione adiacente. Per ottenere sezioni utili, usa un titolo `#` nella diapositiva che apre ogni parte del tuo intervento e usa `##` o inferiore nelle diapositive al suo interno. Un deck che mette `#` su ogni diapositiva ottiene un'intestazione per ogni diapositiva.

La panoramica funziona in prova e nella vista del relatore, che ha un proprio pulsante di panoramica. Nella vista del relatore, scegliere una diapositiva sposta anche lo schermo del pubblico. Lo schermo del pubblico non la mostra mai.

### Scorri fino a Modifica in un deck [deck-scroll-to-edit]

Scegli **Scorri fino a Modifica** dal menu contestuale dell'anteprima (clic destro) o dalla barra dei menu mentre Deck è attivo, per attivarlo per il deck. Dopo ogni salvataggio, il deck passa quindi alla diapositiva con la prima modifica, oppure con l'ultima modifica se nelle Impostazioni è invertito l'ordine delle differenze. Premi {% kbd e %} per passare alla diapositiva successiva con una modifica e {% kbd shift E %} per tornare indietro. Entrambi proseguono ciclicamente agli estremi. La diapositiva su cui arrivi viene mostrata completamente costruita.

Il deck usa gli stessi indicatori di modifica dell'anteprima normale. Attiva **Mostra tutti gli indicatori di differenza** in {% prefspane Preview %} per avere un indicatore, e quindi una tappa per {% kbd e %}, su ogni diapositiva modificata. Questa scelta è separata da Scorri fino a Modifica per l'anteprima normale ed è disattivata per impostazione predefinita. Viene salvata con il documento, quindi resta attiva quando riapri il file. Gli indicatori di modifica non vengono mai disegnati su una diapositiva. In Present, il deck non salta e {% kbd e %} non fa nulla.

## Present [present]

**Present** è il pulsante di riproduzione nella barra e, nel menu Anteprima, la voce **Present Deck**. La voce di menu è disponibile solo mentre Deck è attivo.

Con due o più display, il pubblico vede il riquadro sull'altro display, senza note e senza barra. La finestra del documento resta dov'è e mostra le note, la diapositiva successiva, un timer e il numero di diapositiva. Nell'ultima diapositiva l'area della diapositiva successiva indica **End**. Il timer parte all'inizio di Present. Fai clic sul timer per azzerarlo. Fai clic sul riquadro del pubblico o sulla miniatura della diapositiva successiva per avanzare. Fare clic sulle note non fa avanzare.

Con un solo display, la finestra del documento riempie lo schermo con il riquadro del pubblico. Note, barra e timer sono nascosti. {% kbd esc %} esce da Present e torna alla prova. Non esce da Deck. {% kbd esc %} non fa nulla mentre un campo di testo è attivo.

Se il display del pubblico si disconnette, la finestra del pubblico si chiude e la presentazione continua sull'unico display rimasto.

Un salvataggio durante Present non cambia ciò che vede il pubblico. Il relatore vede **Updated** quando è pronta una nuova versione. Accettala per ricostruire entrambe le viste e restare sulla diapositiva che contiene la riga memorizzata. Uscendo da Present, una ricostruzione in sospeso viene applicata mentre torni alla prova.

## Temi e aspetto [themes]

Deck ha sei temi: **Standard**, **League**, **Night**, **Solarized**, **Paper** e **Dracula**. Ognuno ha un aspetto chiaro e uno scuro, e li scegli separatamente. **Automatic** segue il tuo Mac e cambia con esso, anche durante una presentazione.

Puoi impostarli in quattro posti. Dal più forte al più debole:

1. {% appmenu Anteprima, Deck Theme %} e {% appmenu Anteprima, Deck Appearance %}, oppure i due menu a comparsa nella barra durante la prova. Marked ricorda la scelta per quel documento. Scegli **Document Default** per cancellarla.
2. `theme:` e `appearance:` nel file.
3. **Default deck theme** e **Default deck appearance** in {% prefspane Preview %}.
4. Standard, con l'aspetto che segue il tuo Mac.

Tema e aspetto vengono risolti separatamente, quindi scegliere un aspetto scuro lascia invariato il tema indicato nel file. I vecchi `theme: light` e `theme: dark` funzionano ancora e significano Standard in quell'aspetto. Una riga `appearance:` nello stesso file ha la precedenza su di essi. Una modifica si applica subito all'anteprima e allo schermo del pubblico e ti lascia sulla stessa diapositiva.

## Scrivere le diapositive [writing-slides]

Un'interruzione di diapositiva è una riga che contiene solo `---`, con una riga vuota sopra e sotto, fuori da un blocco di codice delimitato. Un `---` senza quelle righe vuote resta una linea orizzontale. Il codice delimitato non è mai un'interruzione, una nota o un comando. Un documento senza interruzioni è una sola diapositiva. Una diapositiva vuota viene scartata.

I comandi stanno in cima al file, uno per riga, senza righe vuote fra loro. Una riga vuota termina il blocco. Le stesse chiavi vengono lette dal front matter YAML quando Marked ha già rimosso quel blocco.

| Comando | Valori |
|---|---|
| `deck` | `true` o `false` |
| `build-lists` | `true`, `false`, `all` (come `true`) o `notFirst` |
| `ratio` | `16:9` o `4:3` |
| `theme` | `standard`, `league`, `night`, `solarized`, `paper` o `dracula` |
| `appearance` | `light`, `dark` o `auto` |
| `transition` | `none`, `fade`, `push`, `cover`, `zoom`, `star` o `cube` |

I valori vengono confrontati senza distinzione tra maiuscole e minuscole. Un valore sconosciuto viene ignorato. I valori predefiniti sono: deck disattivato a meno che il menu non lo abbia attivato, elenchi senza costruzione progressiva, 16:9, tema Standard, un aspetto che segue il sistema e nessuna transizione. Una riga con qualsiasi altra chiave termina il blocco dei comandi e resta nella diapositiva.

```markdown
deck: true
build-lists: true
ratio: 16:9
theme: league
appearance: dark
transition: fade

# Quarterly review

Ship status, then the ask.

^ Open by thanking the support crew.

---

## Where we are

- Preview is solid
- Export profiles need a pass

^ Pause after the first bullet.
```

Un paragrafo che inizia con `^` è una nota del relatore. Il simbolo ^ e un eventuale spazio successivo vengono rimossi. Le note possono trovarsi ovunque nella diapositiva e compaiono in quell'ordine. Non fanno parte della diapositiva.

Una riga che contiene solo `. . .` crea una pausa prima del blocco successivo. Una riga che contiene solo `[.build-lists: notFirst]` (oppure `true`, `false` o `all`) imposta la costruzione progressiva degli elenchi per quella diapositiva. Vale l'ultima riga di questo tipo nella diapositiva e la riga non viene mostrata. Una riga che inizia con `[fit]` seguito da uno spazio scala quella riga alla larghezza della colonna del contenuto.

## Colori della diapositiva [slide-colors]

Una diapositiva può impostare colori propri con righe che contengono solo un comando tra parentesi quadre. Le righe non vengono mostrate e, per ogni chiave, vale l'ultima.

| Riga | Effetto |
| --- | --- |
| `[.alt]` | Usa la tavolozza alternativa del tema corrente, così la diapositiva si distingue dal resto del deck. Ogni tema ha la propria, in chiaro e in scuro. |
| `[.background: #102030]` | Imposta lo sfondo della diapositiva. |
| `[.color: #ffffff]` | Imposta il colore del testo. |
| `[.accent: #ff8800]` | Imposta l'accento usato per la linea sotto un titolo, gli elenchi puntati, i link e la barra delle citazioni. |

I colori sono `#rgb` o `#rrggbb`. Un valore che non è un colore viene ignorato. Se imposti uno sfondo senza colore del testo, il testo diventa bianco o quasi nero, a seconda di quale si legge meglio. L'accento non viene mai dedotto, quindi una diapositiva con solo uno sfondo personalizzato mantiene l'accento del tema, che potrebbe non leggersi bene su di esso. Le righe esplicite sostituiscono la tavolozza alternativa, quindi `[.alt]` con `[.accent: #00ff00]` dà i colori alternativi con un accento verde.

I colori valgono solo per quella diapositiva, compresa la sua miniatura nella panoramica e la sua anteprima nella finestra del relatore. Le righe all'interno di un blocco di codice delimitato non vengono toccate.

## Transizioni [transitions]

Una transizione anima il passaggio da una diapositiva alla successiva. Impostane una per l'intero deck con `transition:` nel blocco dei comandi o nel front matter, e sostituiscila per una singola diapositiva con una riga che contiene solo `[.transition: push]`. La riga non viene mostrata e vale l'ultima nella diapositiva. `[.transition: none]` disattiva le transizioni per quella diapositiva.

| Nome | Movimento |
|---|---|
| `fade` | La vecchia diapositiva svanisce per mostrare la nuova. |
| `push` | La nuova diapositiva spinge fuori la vecchia verso sinistra. |
| `cover` | La nuova diapositiva scorre sopra la vecchia. |
| `zoom` | La vecchia diapositiva si ingrandisce e svanisce mentre la nuova si assesta. |
| `star` | Una tendina a stella. La nuova diapositiva si apre attraverso una stella a cinque punte che cresce. Tornando indietro, la stella si chiude sulla diapositiva che lasci. Uno scherzo, ma funziona. |
| `cube` | La diapositiva ruota verso la successiva come la faccia di un cubo. Il riquadro si allontana perché il giro ci stia, poi torna. |

La transizione di una diapositiva è quella usata quando ci arrivi. Tornando indietro, il movimento viene riprodotto al contrario, usando la transizione della diapositiva che lasci. Ciascuna dura circa 0,4 secondi. Le costruzioni degli elenchi e le pause non sono animate, e non lo sono nemmeno l'ingresso in Deck, una ricostruzione dopo un salvataggio o il salto a una riga. Durante Present si animano entrambi gli schermi. Con Riduci movimento attivo in Impostazioni di Sistema, le diapositive cambiano all'istante.

## Layout [layout]

Le diapositive di tipo titolo sono centrate: un solo titolo, oppure un titolo più un paragrafo di 240 caratteri o meno, una singola citazione o una singola immagine. Ogni altra diapositiva è allineata in alto, con elenchi, codice e tabelle allineati a sinistra.

Immagini e video restano all'interno della slide. Un'immagine o una clip da sola riempie l'inquadratura senza essere ritagliata, mentre una sotto un titolo o accanto a una riga di testo occupa lo spazio rimasto. Per un'immagine usa un tag immagine Markdown. Con i video funziona allo stesso modo: quando il file è di un tipo video noto (`mp4`, `m4v`, `mov`, `webm` o `ogv`), `![](clip.mp4)` diventa un lettore video in Deck e il tuo Markdown resta invariato. Funziona anche un tag HTML `<video>`. Un video è un passaggio di costruzione: avanza una volta per riprodurlo, e il passaggio successivo lo interrompe e va avanti, così non devi mai fare clic sul lettore. Se torni indietro, la clip si riavvolge; inoltre la clip si interrompe quando lasci la sua slide. Nella vista presentatore la clip viene riprodotta senza audio e, prima dell'avvio, l'area della slide successiva mostra «Play video». Tieni i file in una cartella accanto al documento e collegali con percorsi relativi.

Quando la costruzione progressiva degli elenchi è attiva, le voci compaiono nell'ordine del sorgente. `notFirst` lascia visibile la prima voce e costruisce le altre. Una pausa `. . .` è un passo a sé, e un elenco dopo quella pausa continua a costruirsi voce per voce.

## Altre modalità [other-modes]

Avviare Deck disattiva Book Mode, Teleprompter, Reading Mode e Speed Read. Attivarne una qualsiasi fa uscire prima da Deck.
