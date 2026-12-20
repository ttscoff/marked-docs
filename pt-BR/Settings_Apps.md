<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Opções em {% prefspane Apps %}:

(Consulte [Suporte adicional para aplicativos](Additional_Application_Support.html))

![Configurações: Aplicativos][1]

[1]: images/screenshots/preferences-Apps.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Editores externos [external-editors]

Editor de texto
: selecione um editor de texto para receber o documento atual ao digitar {% kbd cmd E %}.

Links para arquivos de texto devem abrir em
: determine o comportamento de Marked quando um link clicado em uma janela de visualização leva a um arquivo de texto local.

Edite novos arquivos automaticamente
: Ao utilizar o comando "Novo Arquivo", esta opção abrirá automaticamente o arquivo criado no editor externo de sua escolha.

Editor de imagens
: Selecione um aplicativo para abrir quando uma imagem local for clicada com o botão direito e "Editar imagem" for selecionado.

Editor de anotação/marcação de imagem
: selecione um aplicativo para abrir quando uma imagem local for clicada com o botão direito e "Anotar imagem" estiver selecionado.

Se nenhum editor for escolhido, Marcado apresenta um menu de aplicativos instalados quando você edita ou anota. O menu inclui ferramentas comuns de Markdown, imagem e anotação encontradas no seu Mac, uma opção **Outros…** para escolher qualquer aplicativo de `/Applications` e **Sempre usar este aplicativo** (ativado por padrão) para salvar sua escolha como padrão. Use o botão Limpar (círculo com um X) próximo a cada controle Escolher em {% prefspane Apps %} para remover uma seleção e retornar ao seletor.

### Configurações específicas do aplicativo [application-specific-settings]

Mostrar comentários e anotações por padrão
: Se marcada, as anotações feitas nos documentos Scrivener, Fountain, Word e CriticMarkup aparecerão destacadas na visualização. Desmarque para ocultar completamente. Eles também podem ser alternados durante a leitura de um documento no menu {% appmenu Gear, Proofing ({{ctrl}}{{cmd}}C)%}.
: quando os comentários estão ativados, comentários e notas de rodapé aparecerão em uma barra lateral. Passar o mouse sobre um comentário apontará para onde ele ocorre no documento.

#### Hookmark [hookmark]

Resolva URLs hook:// em imagens/links
: Marked pode ler URLs criados pelo Hookmark, resolvendo-os para seu caminho no disco.

#### Leanpub/GitBook [leanpubgitbook]

Habilitar suporte Leanpub
: Interpreta arquivos nomeados `Book.txt` como arquivos de índice e manipula a sintaxe Leanpub especial.

Habilite o suporte GitBook
: Interpreta arquivos nomeados `SUMMARY.md` como arquivos de índice para documentação do GitBook.

#### DocC [docc]

[(Informações sobre suporte DocC)](DocC_Support.html)

Resolver referências de imagem DocC
: Dentro de um catálogo de documentação `.docc`, resolva referências `![](ImageName)` sem extensão para imagens na pasta `Resources` do catálogo, incluindo variantes `~dark` e `@2x`.

Resolver variantes de imagem escura e @2x
: Para imagens locais com extensão de arquivo (`images/icon.png`), detecte os arquivos complementares `~dark` e `@2x` na mesma pasta e emita a marcação `<picture>` responsiva. Funciona em qualquer documento Markdown ou HTML, não apenas em catálogos DocC. Consulte [Variantes de imagem](Image_Variants.html).

#### MarsEdit [marsedit]

Incluir o título da postagem como título H1
: use o título da postagem selecionada como cabeçalho Markdown.

Mostrar metadados como tabela
: Quando ativado, metadados como categorias e títulos serão exibidos como uma tabela Markdown na visualização.

#### Pastas [folders]

Visualize apenas estas extensões
: Ao abrir uma pasta, Marcado procurará o documento alterado mais recentemente, padronizando extensões como `md`, `mmd` e `html`.

Extensões de pré-visualização de pastas
: As extensões que o Marked procura ao abrir uma pasta. Disponível quando **Visualize apenas estas extensões** está ativado. A lista aqui substitui o padrão.

#### Scrivener [scrivener]

[(Informações sobre suporte do Scrivener)](Scrivener_Support.html)

Incluir títulos de documentos como manchetes
: analisa o título das páginas e páginas aninhadas para criar cabeçalhos Markdown hierárquicos.

Adicionar metadados de compilação quando ausentes
: Quando um projeto Scrivener não possui documento `metadata` ou cabeçalho MultiMarkdown existente, acrescente Título e Autor nas configurações de compilação do projeto (`Settings/compile.xml`).

Abra arquivos .scriv em Scrivener quando abertos em Marked
: quando um documento do Scrivener é aberto no Marked, abra-o automaticamente também no Scrivener.

Assumir formatação Markdown
: Trate os documentos fichários como Markdown criados em Scrivener (listas digitadas, tabelas, limites, linhas em branco entre parágrafos) em vez de apenas na estrutura de rich text Scrivener.

Tratar retornos do Scrivener como
: Como interpretar Return em Scrivener ao converter para Markdown. **Automático** segue **Assumir formatação Markdown**: quebras de linha suaves quando Markdown é assumido, quebras de parágrafo quando não é. **Quebras de linha suaves (unir linhas)** mesclam retornos consecutivos em quebras suaves dentro de um parágrafo (uma linha em branco inicia um novo parágrafo; sujeita a **Manter quebras de linha em parágrafos**). **Quebras de parágrafo (manter separados)** mantêm cada Return como um parágrafo Markdown. Tabelas de tubos e blocos de código protegidos não são afetados.

#### Word [word]

[(Informações sobre o Microsoft Word)](Microsoft_Word.html)

Converter controle de alterações ↔ CriticMarkup
: se ativado, o controle de alterações em documentos do Word será convertido em CriticMarkup quando importado, e o CriticMarkup será convertido em controle de alterações do Word ao exportar arquivos DOCX.

Custom Word Styles folder
: Clique em **Open Custom Word Styles Folder…** para abrir a pasta em que o Marked procura estilos personalizados de exportação DOCX (`~/Library/Application Support/Marked/Custom Word Styles/` nas versões Direct e Setapp). Na versão da Mac App Store, o Marked pode pedir acesso primeiro e depois lembra essa pasta. Consulte [Trabalhando com DOCX](Working_With_DOCX.html#adding-custom-export-styles).

#### Tree Outliner [tree-outliner]

[(Informações sobre o Tree Outliner)](Tree_Outliner.html)

Títulos até o nível
: O título do documento é o título 1. Os níveis do esboço continuam como títulos até este nível, e os nós mais profundos viram listas aninhadas. Notas viram parágrafos. Usado quando **contornos do Tree Outliner** está desativado em **Incorporar como mapas mentais da sereia**.

#### Mapas mentais e contornos [MindMapsOutlines]

Incorporar como mapas mentais da sereia:
: cada caixa de seleção controla um formato incluído. Quando **ativado**, o arquivo incluído é convertido em um diagrama de mapa mental Mermaid (layout de árvore organizada). Quando **desativado**, Marcado usa a alternativa para esse formato.
: **Mapas mentais (iThoughts)** — iThoughts X (.itmz), MindManager (.mmap), FreeMind (.mm). Se estiver ativado: mapa mental da sereia. Se desativado: o iThoughts incorpora sua imagem de visualização; MindManager e FreeMind são convertidos em listas Markdown aninhadas.
: **Arquivos do FerventMind** (.fvmd). Se estiver ativado: mapa mental Mermaid. Se desativado: o `preview.png` do mapa. Consulte [FerventMind](FerventMind.html).
: **OPML arquivos** (.opml). Se estiver ativado: mapa mental da sereia. Se desativado: lista Markdown aninhada.
: **Contornos do OmniOutliner** (.ooutline). Se estiver ativado: mapa mental da sereia. Se desativado: lista Markdown aninhada (ou lista de verificação quando aplicável).
: **Contornos de bicicleta**. Se estiver ativado: mapa mental Mermaid. Se desativado: lista Markdown aninhada. Consulte [Bike](Bike.html).
: **contornos do Tree Outliner** (.treeoutline). Se estiver ativado: mapa mental Mermaid. Se desativado: títulos e listas Markdown. Consulte [Tree Outliner](Tree_Outliner.html).

#### Markdownifier [markdownifier]

Use links embutidos
: Depois de converter uma página da web para Markdown, converta links de estilo de referência para o formato inline `[texto](url)`.
