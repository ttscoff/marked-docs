<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Marked può mostrare l'anteprima dello stesso file con diversi processori Markdown integrati. Ognuno fa compromessi diversi tra il **flusso di scrittura** (libri, blog, README di GitHub) e il **controllo dell'output** (ID, classi, metadati). Scegli il valore predefinito in {% prefspane Processor %}; puoi anche sovrascrivere il processore per ogni documento.

Se vuoi un solo processore che copra le funzioni per cui di solito si scelgono gli altri, parti da **Apex**. In Marked funziona in modalità unificata, quindi un unico documento può usare le abitudini di CommonMark e GitHub Flavored Markdown insieme alle funzioni di MultiMarkdown e Kramdown. Apex ha anche opzioni di configurazione ampie per sintassi, citazioni, indici e output correlato.

Questa pagina riassume le differenze tra i processori integrati. Per i dettagli di sintassi, vedi [Apex (beta)](Apex.html) e le pagine di riferimento in **Aiuto → Markdown Riferimento** (ad esempio [Specifica MultiMarkdown v5](MultiMarkdown_v5_Spec.html), [Specifica Kramdown](Kramdown_Spec.html), [Specifica CommonMark](CommonMark_Spec.html), [Specifica Discount GFM](Discount_GFM_Spec.html)).

---

## Apex (beta) [apex]

**Ideale per:** la maggior parte dei documenti. Apex è la prima scelta quando non vuoi rinunciare alla sintassi di un processore per usarne un'altra.

W> **Il supporto di Apex in Marked è in beta.** Il comportamento potrebbe cambiare con la maturazione dell'integrazione.

Apex è un **processore Markdown unificato**. In Marked fa praticamente tutto ciò che fanno gli altri processori, insieme: CommonMark e GitHub Flavored Markdown, MultiMarkdown e le funzioni di Kramdown sono disponibili contemporaneamente. In Marked non passi Apex a una modalità CommonMark o a una modalità Kramdown separata.

Vedi [Apex (beta)](Apex.html) per la sintassi che Marked usa ogni giorno, e la [wiki di Apex](https://github.com/ApexMarkdown/apex/wiki) per la documentazione completa del progetto originale.

### Punti di forza [strengths-apex]

- **Un documento, più varianti:** codice recintato, elenchi di attività, barrato e tabelle GFM stanno accanto a note a piè di pagina, abbreviazioni, metadati, elenchi di definizioni, matematica ed elenchi di attributi.
- **Metadati e citazioni:** vengono riconosciuti il front matter YAML, le intestazioni MultiMarkdown `Key: Value` e i blocchi titolo Pandoc. I valori si possono inserire con `[%key]`. Sono supportate citazioni e bibliografie, compresi gli stili Pandoc `[@key]` e MultiMarkdown `[#key]`.
- **Controllo dell'output:** elenchi di attributi in linea in stile Kramdown (`{: #id .class}`), attributi in stile Pandoc (`{#id .class}`), span tra parentesi e div recintati.
- **Comodità di Marked:** callout, Critic Markup e marcatori dell'indice funzionano nell'anteprima.

### Configurazione [apex-configuration]

Apex ha **opzioni di configurazione ampie**. Quando Apex è il processore predefinito, apri **Configura Apex** da {% prefspane Processor %} per attivare o disattivare funzioni di sintassi e per impostare file di citazione, stile della bibliografia, indici, tabelle, callout e opzioni di accessibilità. Queste impostazioni valgono solo per Apex. Vedi [Configurazione di Apex](Apex_Configuration.html).

Puoi anche sovrascrivere il processore per ogni documento con metadati come `Processor: apex`.

### ID e titoli manuali [apex-ids]

- Gli ID dei titoli generati automaticamente sono, per impostazione predefinita, parole **minuscole separate da trattini**, lo stesso stile generale di GitHub. Altri formati di ID sono documentati nella pagina wiki di Apex sugli [Header IDs](https://github.com/ApexMarkdown/apex/wiki/Header-IDs).
- Gli ID manuali dei titoli possono usare la forma finale di MultiMarkdown, `## Headline Text [my-id]`, oppure forme di attributo come `## Headline Text {#my-id}` e `## Headline Text {: #my-id}`.

### Quando scegliere qualcos'altro [when-to-pick-something-else-apex]

Scegli un processore a una sola variante quando ti serve il suo comportamento più ristretto e non vuoi l'insieme combinato di funzioni di Apex. Per la corrispondenza più vicina solo al parser attuale di GitHub, usa **CommonMark (GFM)**. Per un motore Markdown classico con un insieme di estensioni più piccolo, usa **Discount**.

---

## MultiMarkdown (v5) [multimarkdown-v5]

**Ideale per:** prosa lunga, scrittura accademica o tecnica, e tutto ciò che si basa su **metadati**, **citazioni** e funzioni **specifiche di MultiMarkdown**.

Marked include **MultiMarkdown 5** (vedi la [guida utente di MultiMarkdown](https://fletcher.github.io/MultiMarkdown-5/) per la documentazione originale). Per le funzioni di v6 e v7, usa Apex.

### Punti di forza [strengths]

- **Documenti narrativi e ricchi di riferimenti:** note a piè di pagina, bibliografia e citazioni, e tabelle sono di prima classe.
- **Metadati:** blocchi di metadati MultiMarkdown standard (intestazioni `Key: Value`), più la **transclusione** e altre comodità MMD descritte nella guida v5.
- **Sostituzione dei metadati:** le chiavi dei metadati si possono inserire nel corpo con una sostituzione in stile `[%key]`, così titoli, nomi dell'autore e valori simili restano sincronizzati con l'intestazione.
- **Tabelle, immagini e riferimenti incrociati:** allineati alle funzioni documentate per MultiMarkdown 5.

### ID e titoli manuali [ids-and-manual-headings]

- Gli ID dei titoli sono **normalizzati** in un modo che tende a produrre slug **minuscoli e concatenati** (senza spazi: le parole restano unite).
- Per gli **ID manuali dei titoli**, MultiMarkdown usa la forma `## Headline Text [my-id]` (l'identificatore tra parentesi dopo il testo del titolo).

### Quando scegliere qualcos'altro [when-to-pick-something-else]

Se vuoi le funzioni di MultiMarkdown **e** elenchi di attività in stile GitHub o elenchi di attributi Kramdown nello stesso documento, parti da **Apex**. Se ti servono elenchi di attività **in stile GitHub** e il comportamento esatto del parser attuale di GitHub, preferisci **CommonMark (GFM)**. Se ti servono **classi e ID HTML dettagliati** su elementi arbitrari, considera **Kramdown**.

---

## Kramdown [kramdown]

**Ideale per:** documenti in cui vuoi **un controllo preciso sull'output HTML**: **classi**, **ID** e attributi personalizzati, così il CSS può puntare a blocchi e span specifici.

Il [riferimento alla sintassi di kramdown](https://kramdown.gettalong.org/syntax.html) è la guida autorevole.

### Punti di forza [strengths-2]

- **Principalmente compatibile** con le abitudini in stile MultiMarkdown per il Markdown quotidiano, e aggiunge le proprie estensioni.
- **Elenchi di attributi in linea e di blocco (IAL):** allega `{: #id .class key="value"}` a paragrafi, titoli, blocchi di codice, link, immagini e altro. Ideale per siti in stile Jekyll e fogli di stile personalizzati.
- **ID dei titoli:** kramdown normalizza gli ID dei titoli generati automaticamente in parole **minuscole separate da trattino** (ad esempio `my-section-title`). Per gli **ID manuali**, usa la forma `{#id}` dopo il testo del titolo; ad esempio, in Setext: `My Section {#my-section}` e poi la sottolineatura, oppure in ATX: `# My Section {#my-section}` (vedi gli [headers](https://kramdown.gettalong.org/syntax.html#headers) di kramdown per il posizionamento esatto e le regole IAL).
- **Elenchi di definizioni, note a piè di pagina, tipografia intelligente, blocchi matematici:** un insieme ricco di funzioni per pipeline di pubblicazione che richiedono più del Markdown «semplice».

### Quando scegliere qualcos'altro [when-to-pick-something-else-2]

Se vuoi gli elenchi di attributi di Kramdown **e** elenchi di attività GitHub o metadati MultiMarkdown nello stesso documento, parti da **Apex**. Se dipendi dalla sostituzione dei metadati **solo di MultiMarkdown** (`[%key]`) o da flussi di citazione specifici di MMD, **MultiMarkdown** può essere più adatto. Per **README e documentazione di repository** che devono corrispondere a GitHub online, **CommonMark (GFM)** è di solito più vicino.

---

## CommonMark (GitHub Flavored Markdown / cmark-gfm) [commonmark-github-flavored-markdown-cmark-gfm]

**Ideale per:** **file README**, **descrizioni di issue o PR** e **documentazione di progetto** che devono corrispondere il più possibile all'**attuale comportamento Markdown di GitHub**.

Marked usa un motore orientato a **GFM** (cmark-gfm). La specifica formale è la [GitHub Flavored Markdown Spec](https://github.github.com/gfm/), basata su [CommonMark](https://commonmark.org/).

### Punti di forza [strengths-3]

- **Corrispondenza più vicina a GitHub:** tabelle, barrato, voci di elenco attività, blocchi di codice recintati con tag di lingua e autolink si comportano come il rendering moderno di GitHub.
- **Analisi non ambigua:** CommonMark definisce con precisione la precedenza di blocco e inline e le regole degli elenchi. In alcuni casi limite è più rigido del comportamento «classico» di Markdown.pl, ma **più prevedibile** una volta imparate le regole.
- **Pratico per il testo a capo forzato:** le regole di paragrafi ed elenchi sono pensate per funzionare bene con prosa a capo forzato (vedi le sezioni della specifica su continuazioni pigre ed elenchi).

### ID dei titoli [header-ids]

Le ancore dei titoli generate automaticamente sono in genere **minuscole e separate da trattini**, in linea con lo slugging comune in stile GitHub.

### Quando scegliere qualcos'altro [when-to-pick-something-else-3]

Se vuoi Markdown in stile GitHub **e** metadati MultiMarkdown, citazioni o elenchi di attributi Kramdown, parti da **Apex**. GFM da solo non replica quei flussi. Per libri, tesi o metadati estesi, usa **MultiMarkdown** o **Kramdown** a seconda dei casi.

---

## Discount [discount]

**Ideale per:** un processore **veloce, scritto in C**, che segue il **Markdown classico** e un insieme di funzioni **GitHub più vecchio**. Utile quando vuoi un comportamento più vicino al **Markdown originale**, più tabelle, note a piè di pagina ed estensioni correlate, senza il regolamento completo di CommonMark.

Sito del progetto: [Discount](https://www.pell.portland.or.us/~orc/Code/discount/).

### Punti di forza [strengths-4]

- **Tabelle in stile PHP Markdown Extra** e molte estensioni (note a piè di pagina, codice recintato quando è abilitato, ecc.; vedi la [specifica Discount GFM](Discount_GFM_Spec.html) di Marked per ciò che Marked abilita).
- **Extra «GitHub» facoltativi** in Discount originale (ad esempio elenchi con caselle quando è compilato con i flag giusti); Marked documenta la combinazione inclusa nella pagina della specifica Discount.
- **Tipografia in stile SmartyPants** e altre comodità descritte sul sito di Discount (anche se tutti i processori inclusi offrono funzioni tipografiche).
- Filosoficamente vicino al **Markdown di John Gruber** più estensioni pratiche, piuttosto che alla suite completa di test CommonMark.

### Quando scegliere qualcos'altro [when-to-pick-something-else-4]

Se vuoi Markdown classico più l'insieme di funzioni più ampio degli altri processori, parti da **Apex**. Per una **parità precisa con il github.com di oggi**, preferisci **CommonMark (GFM)**. Per **metadati e citazioni MultiMarkdown**, usa **MultiMarkdown**.

---

## Confronto rapido [quick-comparison]

| Criterio | Apex | MultiMarkdown | Kramdown | CommonMark (GFM) | Discount |
|--------|------|---------------|--------|------------------|----------|
| **Uso principale** | Un processore per documenti misti | Prosa, articoli, libri | HTML stilizzato, siti tipo Jekyll | README, documenti tipo GitHub | MD classico + estensioni |
| **Citazioni / metadati** | Forti, compresi gli stili MMD e Pandoc | Forti | Con un'altra sintassi | No | No |
| **Stile ID titolo manuale** | `## Title [id]`, `{#id}`, `{: #id }` | `## Title [id]` | `## Title {: #id }` (IAL) | Regole di slug della specifica e di GitHub | Nessuno |
| **ID titolo automatici** | Minuscolo con trattini, per impostazione predefinita | Minuscolo concatenato | Minuscolo con trattini | Minuscolo con trattini | Minuscolo con trattini |
| **Attributi extra (classi/ID)** | IAL, span e div recintati | Meccanismi MMD limitati | **IAL**, molto forti | Limitati | Limitati |
| **Configurazione** | Opzioni Apex ampie | Impostazioni del processore di Marked | Impostazioni del processore di Marked | Impostazioni del processore di Marked | Impostazioni del processore di Marked |

---

## Vedi anche [see-also]

- [Apex (beta)](Apex.html): sintassi del processore unificato usata in Marked
- [Configurazione di Apex](Apex_Configuration.html): opzioni di sintassi, citazioni, indici e altre opzioni Apex
- [Impostazioni: Processore](Settings_Processor.html): processore predefinito e opzioni correlate
- [Markdown Dingus](Markdown_Dingus.html): prova i processori fianco a fianco in Marked
- [Processore personalizzato](Custom_Processor.html): collega la tua toolchain quando serve
