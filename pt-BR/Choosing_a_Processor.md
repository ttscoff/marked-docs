<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

O Marked pode visualizar o mesmo arquivo com vários processadores Markdown integrados. Cada um faz trocas diferentes entre o **fluxo de escrita** (livros, blogs, READMEs do GitHub) e o **controle da saída** (IDs, classes, metadados). Você escolhe o padrão em {% prefspane Processor %}; também pode substituir o processador em cada documento.

Se você quiser um único processador que cubra os recursos pelos quais as pessoas costumam escolher os outros, comece pelo **Apex**. No Marked ele funciona em modo unificado, então um mesmo documento pode usar os hábitos do CommonMark e do GitHub Flavored Markdown junto com recursos do MultiMarkdown e do Kramdown. O Apex também tem opções de configuração amplas para sintaxe, citações, índices e a saída relacionada.

Esta página resume como os processadores integrados diferem. Para os detalhes de sintaxe, veja [Apex (beta)](Apex.html) e as páginas de referência em **Ajuda → Referência de Markdown** (por exemplo, [Especificação MultiMarkdown v5](MultiMarkdown_v5_Spec.html), [Especificação Kramdown](Kramdown_Spec.html), [Especificação CommonMark](CommonMark_Spec.html), [Especificação Discount GFM](Discount_GFM_Spec.html)).

---

## Apex (beta) [apex]

**Melhor para:** a maioria dos documentos. O Apex é a primeira escolha quando você não quer abrir mão da sintaxe de um processador para usar a de outro.

W> **O suporte ao Apex no Marked está em beta.** O comportamento pode mudar conforme a integração evolui.

O Apex é um **processador de Markdown unificado**. No Marked ele faz praticamente tudo o que os outros processadores fazem, ao mesmo tempo: CommonMark e GitHub Flavored Markdown, MultiMarkdown e os recursos do Kramdown ficam disponíveis juntos. Dentro do Marked você não muda o Apex para um modo CommonMark ou um modo Kramdown separado.

Veja [Apex (beta)](Apex.html) para a sintaxe que o Marked usa no dia a dia, e a [wiki do Apex](https://github.com/ApexMarkdown/apex/wiki) para a documentação completa do projeto original.

### Pontos fortes [strengths-apex]

- **Um documento, várias variantes:** código cercado, listas de tarefas, tachado e tabelas GFM ficam ao lado de notas de rodapé, abreviações, metadados, listas de definições, matemática e listas de atributos.
- **Metadados e citações:** o front matter YAML, os cabeçalhos MultiMarkdown `Key: Value` e os blocos de título do Pandoc são reconhecidos. Os valores podem ser inseridos com `[%key]`. Citações e bibliografias são suportadas, incluindo os estilos Pandoc `[@key]` e MultiMarkdown `[#key]`.
- **Controle da saída:** listas de atributos em linha no estilo Kramdown (`{: #id .class}`), atributos no estilo Pandoc (`{#id .class}`), spans entre colchetes e divs cercados.
- **Conveniências do Marked:** callouts, Critic Markup e marcadores de sumário funcionam na pré-visualização.

### Configuração [apex-configuration]

O Apex tem **opções de configuração amplas**. Quando o Apex é o processador padrão, abra **Configurar Apex** em {% prefspane Processor %} para ligar ou desligar recursos de sintaxe e para definir arquivos de citação, o estilo da bibliografia, índices, tabelas, callouts e opções de acessibilidade. Essas configurações valem só para o Apex. Consulte [Configuração do Apex](Apex_Configuration.html).

Você também pode substituir o processador em cada documento com metadados como `Processor: apex`.

### IDs e títulos manuais [apex-ids]

- Os IDs de título gerados automaticamente são, por padrão, palavras **em minúsculas e separadas por hífen**, o mesmo estilo geral do GitHub. Outros formatos de ID estão documentados na página da wiki do Apex sobre [Header IDs](https://github.com/ApexMarkdown/apex/wiki/Header-IDs).
- Os IDs manuais de título podem usar a forma final do MultiMarkdown, `## Headline Text [my-id]`, ou formas de atributo como `## Headline Text {#my-id}` e `## Headline Text {: #my-id}`.

### Quando escolher outra coisa [when-to-pick-something-else-apex]

Escolha um processador de uma única variante quando você precisar do comportamento mais restrito dele e não quiser o conjunto combinado de recursos do Apex. Para a correspondência mais próxima só com o analisador atual do GitHub, use **CommonMark (GFM)**. Para um motor Markdown clássico com um conjunto menor de extensões, use **Discount**.

---

## MultiMarkdown (v5) [multimarkdown-v5]

**Melhor para:** prosa longa, redação acadêmica ou técnica, e qualquer coisa que dependa de **metadados**, **citações** e recursos **específicos do MultiMarkdown**.

O Marked inclui o **MultiMarkdown 5** (consulte o [guia do usuário do MultiMarkdown](https://fletcher.github.io/MultiMarkdown-5/) para a documentação original). Para recursos do v6 e v7, use o Apex.

### Pontos fortes [strengths]

- **Documentos narrativos e com muitas referências:** notas de rodapé, bibliografia e citações, e tabelas são de primeira classe.
- **Metadados:** blocos de metadados MultiMarkdown padrão (cabeçalhos `Key: Value`), além de **transclusão** e outras conveniências do MMD descritas no guia v5.
- **Substituição de metadados:** as chaves dos metadados podem ser inseridas no corpo com uma substituição no estilo `[%key]`, para que títulos, nomes de autor e valores semelhantes permaneçam sincronizados com o cabeçalho.
- **Tabelas, imagens e referências cruzadas:** alinhadas com os recursos documentados para o MultiMarkdown 5.

### IDs e títulos manuais [ids-and-manual-headings]

- Os IDs de título são **normalizados** de um modo que costuma produzir slugs **em minúsculas e concatenados** (sem espaços: as palavras ficam juntas).
- Para **IDs manuais de título**, o MultiMarkdown usa a forma `## Headline Text [my-id]` (o identificador entre colchetes depois do texto do título).

### Quando escolher outra coisa [when-to-pick-something-else]

Se você quiser recursos do MultiMarkdown **e** listas de tarefas no estilo GitHub ou listas de atributos do Kramdown no mesmo documento, comece pelo **Apex**. Se precisar de listas de tarefas **no estilo GitHub** e do comportamento exato do analisador atual do GitHub, prefira **CommonMark (GFM)**. Se precisar de **classes e IDs HTML detalhados** em elementos arbitrários, considere o **Kramdown**.

---

## Kramdown [kramdown]

**Ideal para:** documentos em que você quer **controle preciso sobre a saída HTML**: **classes**, **IDs** e atributos personalizados, para que o CSS possa mirar blocos e spans específicos.

A [referência de sintaxe do kramdown](https://kramdown.gettalong.org/syntax.html) é o guia oficial.

### Pontos fortes [strengths-2]

- **Principalmente compatível** com os hábitos no estilo MultiMarkdown para o Markdown do dia a dia, e adiciona as próprias extensões.
- **Listas de atributos em linha e de bloco (IALs):** anexe `{: #id .class key="value"}` a parágrafos, títulos, blocos de código, links, imagens e muito mais. Ideal para sites no estilo Jekyll e folhas de estilo personalizadas.
- **IDs de título:** o kramdown normaliza os IDs de título gerados automaticamente para palavras **em minúsculas e separadas por hífen** (por exemplo, `my-section-title`). Para **IDs manuais**, use a forma `{#id}` depois do texto do título; por exemplo, em Setext: `My Section {#my-section}` e depois o sublinhado, ou em ATX: `# My Section {#my-section}` (veja os [headers](https://kramdown.gettalong.org/syntax.html#headers) do kramdown para o posicionamento exato e as regras de IAL).
- **Listas de definições, notas de rodapé, tipografia inteligente, blocos de matemática:** um conjunto rico de recursos para fluxos de publicação que precisam de mais do que Markdown «simples».

### Quando escolher outra coisa [when-to-pick-something-else-2]

Se você quiser as listas de atributos do Kramdown **e** listas de tarefas do GitHub ou metadados do MultiMarkdown no mesmo documento, comece pelo **Apex**. Se você depende da substituição de metadados **somente do MultiMarkdown** (`[%key]`) ou de fluxos de citação específicos do MMD, o **MultiMarkdown** pode ser uma opção melhor. Para **READMEs e documentação de repositório** que precisam corresponder ao GitHub online, o **CommonMark (GFM)** costuma ficar mais perto.

---

## CommonMark (GitHub Flavored Markdown / cmark-gfm) [commonmark-github-flavored-markdown-cmark-gfm]

**Melhor para:** **arquivos README**, **descrições de issues ou PRs** e **documentação de projeto** que devem corresponder o mais de perto possível ao **comportamento atual do Markdown do GitHub**.

O Marked usa um motor orientado a **GFM** (cmark-gfm). A especificação formal é a [GitHub Flavored Markdown Spec](https://github.github.com/gfm/), construída sobre o [CommonMark](https://commonmark.org/).

### Pontos fortes [strengths-3]

- **Correspondência mais próxima do GitHub:** tabelas, tachados, itens de lista de tarefas, blocos de código cercados com tags de linguagem e links automáticos se comportam como a renderização moderna do GitHub.
- **Análise inequívoca:** o CommonMark define com precisão a precedência de bloco e inline e as regras de lista. Em alguns casos extremos é mais rigoroso do que o comportamento «clássico» do Markdown.pl, mas **mais previsível** depois que você aprende as regras.
- **Prático para texto com quebra forçada:** as regras de parágrafo e lista foram feitas para funcionar bem com prosa quebrada de forma rígida (veja as seções da especificação sobre continuações preguiçosas e listas).

### IDs de título [header-ids]

As âncoras de título geradas automaticamente costumam ser **minúsculas e separadas por hífen**, de acordo com o slugging comum no estilo GitHub.

### Quando escolher outra coisa [when-to-pick-something-else-3]

Se você quiser Markdown no estilo GitHub **e** metadados do MultiMarkdown, citações ou listas de atributos do Kramdown, comece pelo **Apex**. O GFM sozinho não reproduz esses fluxos. Para livros, teses ou metadados extensos, use **MultiMarkdown** ou **Kramdown**, conforme o caso.

---

## Discount [discount]

**Ideal para:** um processador **rápido, escrito em C**, que segue o **Markdown clássico** e um conjunto de recursos **GitHub mais antigo**. Útil quando você quer um comportamento mais próximo do **Markdown original**, além de tabelas, notas de rodapé e extensões relacionadas, sem o livro de regras completo do CommonMark.

Site do projeto: [Discount](https://www.pell.portland.or.us/~orc/Code/discount/).

### Pontos fortes [strengths-4]

- **Tabelas no estilo PHP Markdown Extra** e muitas extensões (notas de rodapé, código cercado quando ativado, etc.; consulte a [especificação Discount GFM](Discount_GFM_Spec.html) do Marked para ver o que o Marked ativa).
- **Extras opcionais do «GitHub»** no Discount original (por exemplo, listas de caixas de seleção quando compiladas com as opções certas); o Marked documenta a combinação que inclui na página de especificação do Discount.
- **Tipografia no estilo SmartyPants** e outras conveniências descritas no site do Discount (embora todos os processadores incluídos ofereçam recursos de tipografia).
- Filosoficamente próximo do **Markdown de John Gruber** mais extensões práticas, em vez do conjunto completo de testes do CommonMark.

### Quando escolher outra coisa [when-to-pick-something-else-4]

Se você quiser Markdown clássico mais o conjunto mais amplo de recursos dos outros processadores, comece pelo **Apex**. Para **paridade exata com o github.com de hoje**, prefira **CommonMark (GFM)**. Para **metadados e citações do MultiMarkdown**, use **MultiMarkdown**.

---

## Comparação rápida [quick-comparison]

| Critério | Apex | MultiMarkdown | Kramdown | CommonMark (GFM) | Discount |
|--------|------|---------------|--------|------------------|----------|
| **Uso principal** | Um processador para documentos mistos | Prosa, artigos, livros | HTML estilizado, sites no estilo Jekyll | READMEs, documentos no estilo GitHub | MD clássico + extensões |
| **Citações / metadados** | Fortes, incluindo os estilos MMD e Pandoc | Fortes | Com outra sintaxe | Não | Não |
| **Estilo de ID de título manual** | `## Title [id]`, `{#id}`, `{: #id }` | `## Title [id]` | `## Title {: #id }` (IAL) | Regras de slug da especificação e do GitHub | Nenhum |
| **IDs de título automáticos** | Minúsculas com hífen, por padrão | Minúsculas concatenadas | Minúsculas com hífen | Minúsculas com hífen | Minúsculas com hífen |
| **Atributos extras (classes/IDs)** | IALs, spans e divs cercados | Mecanismos MMD limitados | **IALs**, muito fortes | Limitados | Limitados |
| **Configuração** | Opções amplas do Apex | Configurações do processador do Marked | Configurações do processador do Marked | Configurações do processador do Marked | Configurações do processador do Marked |

---

## Veja também [see-also]

- [Apex (beta)](Apex.html): sintaxe do processador unificado usado no Marked
- [Configuração do Apex](Apex_Configuration.html): opções de sintaxe, citação, índice e outras do Apex
- [Configurações: Processador](Settings_Processor.html): processador padrão e opções relacionadas
- [Markdown Dingus](Markdown_Dingus.html): experimente os processadores lado a lado no Marked
- [Processador personalizado](Custom_Processor.html): conecte seu próprio conjunto de ferramentas quando precisar
