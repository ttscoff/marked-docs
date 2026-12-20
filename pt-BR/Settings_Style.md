# <%= @title %>

Opções em {% prefspane Style %}:

![Settings: Style][1]

[1]: images/screenshots/preferences-Style.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Estilos [styles]

Estilo padrão
: O estilo selecionado aqui será carregado em todas as novas janelas, a menos que um [estilo específico do documento seja indicado nos metadados](Per-Document_Settings.html) (por exemplo, "Marked Style: Grump").

Default preview font size (px)
: Em branco usa o tamanho do próprio estilo. Um número positivo define o tamanho da fonte raiz da visualização em pixels CSS. As imagens permanecem do mesmo tamanho. Exportação e impressão não usam este tamanho.

Gerenciar estilos
: Abre a janela do [Gerenciador de Estilos](Style_Manager.html). Adicione arquivos CSS do seu disco para que apareçam nos menus de seleção de Estilo. Use o botão `Add New Style` ou arraste arquivos CSS para esta janela. Arraste para reordenar e use as caixas de seleção para ativar ou desativar Estilos.

Mais temas
: Abre a galeria de temas on-line para procurar e instalar estilos adicionais.

Rastreie alterações de CSS
: Quando ativado, o Marked observa o Estilo atual em busca de alterações no disco, o que ajuda na edição de estilos personalizados e no desenvolvimento web.

CSS adicional
: O CSS adicionado aqui é anexado após a folha de estilo normal de cada tema. É uma sobreposição parcial, não um substituto completo do tema.
: O Marked reescreve os seletores neste campo (por exemplo, regras de impressão devem usar `body.mkprinting #wrapper …`). Não há limite de tamanho nem verificação de validade --- veja [Criando CSS Personalizado](Writing_Custom_CSS.html#additional-css-settings).
: Isso se aplica a todos os documentos e todos os estilos, incluindo exportação em HTML quando os estilos estão incluídos. Se quiser aplicar CSS personalizado a documentos com base em condições, use Regras Personalizadas em {% prefspane Processor %}.

### Matemática e código [math-and-code]

Destaque de sintaxe
: Ativa o [destaque de sintaxe](Syntax_Highlighting.html) do highlight.js para blocos de código.

Tema de sintaxe
: O tema usado para blocos de código com destaque de sintaxe. Disponível quando **Destaque de sintaxe** está ativado.

Somente se o idioma for especificado
: O destaque de sintaxe só será aplicado a blocos de código delimitados por cercas com uma linguagem especificada.

Mostrar números de linha em blocos de código
: Quando o realce de sintaxe está ativado, exibe os números das linhas nos blocos destacados (com substituições `linenums` / `nolinenums` por bloco).

MathJax
: Carrega o [MathJax](MathJax.html) para exibir equações MathML.

Fonte do MathJax
: Escolha **Local** (incluído) ou **CDN**. Disponível quando **MathJax** está ativado.

KaTeX
: Carrega o [KaTeX](MathJax.html#katex) como alternativa ao MathJax. Apenas um dos dois pode ser selecionado.

Numerar equações
: Quando aplicável, o Marked adiciona numeração às equações renderizadas.

Equações numéricas ativadas
: Escolha **Esquerda** ou **Direita** para a numeração. Disponível quando **Numerar equações** está ativado.

Somente AMS
: Se estiver usando o MathJax, numere apenas as equações AMS. Disponível quando **Numerar equações** está ativado.

Configuração avançada do MathJax (JSON)
: Clique em **Configuração avançada** para abrir uma folha de configuração personalizada do MathJax. Consulte [MathJax](MathJax.html).

Diagramas de panorâmica e zoom
: Quando há diagramas Mermaid presentes, ative o zoom com {% kbd cmd %}-scroll e a movimentação (pan) clicando e arrastando.

Renderizar SVG em bloco de código
: Desenha blocos ```svg como imagens. Desative para mostrar o código SVG.

### Layout e tipografia [layout-and-typography]

Estilize blocos textuais (código) como poesia
: Se marcado, código com indentação por tabulação, delimitado por cercas ou incluído é exibido como poesia em vez de bloco de código (sem destaque de sintaxe, com estilo especial dependendo do tema).

Permitir que os temas envolvam texto dentro de blocos de código
: Se marcado, os temas podem causar quebra de linha dentro de blocos `pre>code`. Se desmarcado, o excesso horizontal sempre será rolável.

Sempre quebrar o código
: Força a quebra de linha nos blocos de código independentemente das configurações do tema (substitui o comportamento de quebra definido pelo tema).

Detectar e estilizar texto RTL
: Detecta o idioma de cada elemento do documento e aplica o estilo da direita para a esquerda (RTL) conforme necessário.

Ative o Outline para extensões
: Ativa automaticamente o modo Estrutura de Tópicos para arquivos com as extensões listadas.

Use o estilo APA
: Usa estruturas de tópicos no estilo APA em vez do formato Decimal padrão.

Coloque marcadores de notas de rodapé com colchetes
: Se marcado, usa a formatação padrão do MultiMarkdown para marcadores de notas de rodapé ([1]). Desmarque para remover os colchetes.

Gere citações e pontuação tipograficamente corretas
: Usa o SmartyPants para aspas inteligentes, conversão de reticências e outros recursos tipográficos (MultiMarkdown).

Evite viúvas em manchetes e parágrafos
: Força um espaço inseparável entre as duas últimas palavras de títulos e parágrafos para impedir que uma palavra isolada passe para a linha seguinte.

Hifenização automática em parágrafos
: Permite que as palavras sejam divididas automaticamente com hifenização.

Limite a largura do texto na visualização para
: Define uma largura máxima para o corpo da visualização.

Largura máxima do texto (pixels)
: A largura do corpo da visualização, em pixels, quando **Limite a largura do texto na visualização para** está ativada.
