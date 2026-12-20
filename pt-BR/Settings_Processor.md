<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Opções em {% prefspane Processor %}:

![Configurações: Processador][1]

[1]: images/screenshots/preferences-Processor.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Processe Markdown com [process-markdown-with]

Processe Markdown com
: O processador CommonMark é preferido para usuários do GitHub, MultiMarkdown é ideal para escritores e Discount e Kramdown têm finalidades especializadas. **Apex (beta)** cobre os recursos pelos quais as pessoas costumam escolher CommonMark, GitHub Flavored Markdown, MultiMarkdown ou Kramdown. Consulte [Apex (beta)](Apex.html). Marcado compensa algumas diferenças entre sintaxe. Consulte __Help->Referência de Markdown__ para obter informações adicionais.

Opções do Apex
: Quando **Apex (beta)** é o processador padrão, clique em **Configurar Apex** para definir sintaxe, arquivos de citação e opções de índice. Consulte [Configuração do Apex](Apex_Configuration.html).

Custom Regras
: clique no botão Regras Personalizadas para abrir o Editor de Regras, onde você pode especificar diferentes processadores e transformações de documentos para execução com base em critérios correspondentes. Consulte [Processador Personalizado](Custom_Processor.html) para obter detalhes.

Acesso total ao disco
: clique em **Conceder** para dar permissão ao Marked para ler arquivos fora de sua sandbox ao usar processadores personalizados ou outros recursos que precisam de acesso mais amplo aos arquivos.

Para explorar as diferenças entre os processadores, confira o [Markdown Dingus](Markdown_Dingus.html).

### HTML [html]

Gere IDs nas manchetes
: Gere IDs de cabeçalho com base no conteúdo da tag h1-h6.

Use IDs de notas de rodapé aleatórios
: gere IDs de notas de rodapé aleatórios para evitar conflitos quando vários documentos forem exibidos em uma página.

Processar Markdown dentro de HTML
: por padrão, o Markdown dentro das tags HTML geralmente é ignorado. Esta opção força Marked a continuar o processamento nos elementos do bloco. Observe que algumas marcações podem causar problemas.

### Renderização [rendering]

Manter quebras de linha em parágrafos
: Respeite as quebras de linha no texto do parágrafo, substituindo por quebras rígidas em vez de concatenar com a linha anterior.

Renderizar caixas de seleção GitHub
: Renderize `- [ ]` e `- [x]` para criar caixas de seleção em listas. As caixas de seleção são renderizadas para visualização, mas não funcionam em Marcado.

Renderizar GitHub :emoji:
: Renderize códigos de acesso `:name:` como emoji estilo GitHub na visualização.

\#Text é tag
: Permite que hashtags (`#` imediatamente seguidas de texto sem espaço) sejam interpretadas como tags, não como títulos. Esta funcionalidade é padrão para usuários do Bear.

Tags de estilo
: quando **#Text é tag** está ativado, exibe tags reconhecidas com estilo de cápsula. As tags podem ser mostradas ou ocultadas em {% appmenu {{gear}}, Proofing, Show Comments %}.

![#Text está com tag habilitada][textistag]

[textistag]: images/textistag.jpg @2x width=896px height=274px class=center

Renderizar ==destacar== e ~~excluir~~
: Se esta opção estiver habilitada, o texto `==highlight==` será renderizado como uma tag HTML `<mark>`, que aparecerá como um destaque amarelo, a menos que seja modificado de outra forma por um estilo. Além disso, a sintaxe `~~delete~~` será renderizada com uma tag `<del>`.

Renderizar como CriticMarkup
: Se esta opção estiver ativada, a sintaxe `==highlight==` e `~~delete~~` será convertida em CriticMarkup, que pode então ser exibida nas visualizações original, de marcação e editada. Disponível quando **Renderizar ==destacar== e ~~excluir~~** está ativado.

Renderize ~text~ como sublinhado
: Se esta opção estiver habilitada, `~text~` cercado por tis únicos será renderizado como sublinhado. Isso entra em conflito com a sintaxe MultiMarkdown para subscrito e está desabilitado por padrão.

Trate +++ como quebras de página
: Quando ativado, uma linha de três ou mais caracteres `+` é tratada como uma quebra de página (o mesmo que `<!--BREAK-->`). Compatível com iA Writer. Desativado por padrão.

Converter // linhas em comentários
: Quando ativado, as linhas que começam com `//` são convertidas em comentários CriticMarkup. Compatível com iA Writer. Desativado por padrão.

Remover anotações do iA Writer
: Quando ativado, o Marked remove o bloco de anotações do iA Writer no fim do arquivo antes da prévia. Esse bloco é uma linha `Annotations:` com um hash SHA-256, depois linhas de intervalos `@nome` e `&nome`, muitas vezes com um `---` sozinho logo acima. Desligado por padrão. Se houver prosa comum depois da linha `Annotations:`, o arquivo não é alterado.

Compatibilidade com o iA Writer
: Quando ativado, o Marked oferece suporte aos blocos de conteúdo do iA Writer. Uma linha que começa com `/` seguida de um caminho de arquivo (até três espaços iniciais permitidos) inclui esse arquivo: arquivos de texto e Markdown são inseridos, arquivos de código viram blocos de código e imagens são exibidas. Um título opcional pode seguir o caminho entre aspas ou parênteses. Uma linha que contém apenas a URL de uma imagem exibe a imagem. Linhas dentro de blocos de código cercados e blocos `<pre>` nunca são convertidas. Desative se linhas que começam com um caminho estiverem sendo substituídas inesperadamente. Ativado por padrão.
