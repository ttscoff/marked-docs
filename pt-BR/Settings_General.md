<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Opções em {% prefspane General %}:

![Configurações: Geral][1]

[1]: images/screenshots/preferences-General.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Barra de status [status-bar]

Mostrar seletor de estilo
: mostra o seletor de estilo na barra inferior da janela de visualização.

Mostrar contagem de palavras
: mostra a contagem de palavras (e o botão de estatísticas) na barra inferior da janela de visualização.

Mostrar contagem de caracteres
: O contador na barra de status mostra caracteres em vez de palavras. Esta opção fica disponível quando **Mostrar contagem de palavras** está ativada.

A contagem de palavras exclui
: os cálculos de contagem de palavras podem ignorar qualquer combinação de:

- **Notas de rodapé/citações**
- **Citações em bloco**
- **Blocos de código recuados** (blocos de código protegidos são sempre excluídos)
- **Legendas de imagens**

### Atalhos [shortcuts]

Clique no campo de atalho para registrar uma combinação de teclas de atalho que aciona um evento:

Ative Marked
: Mude para Marked quando esta tecla de atalho for pressionada em qualquer aplicativo.

Levante a primeira janela
: eleva a janela de visualização marcada mais à frente (última ativa) para o primeiro plano sem sair do aplicativo atual.

Abrir paleta de ações
: Abra a paleta de comandos [Ações Rápidas](Quick_Actions.html) enquanto Marcado estiver ativo. Este atalho se aplica a {% appmenu File, Quick Actions… %} e funciona apenas em Marcado (não em outros aplicativos).

Redefinir alertas
: restaure quaisquer caixas de diálogo de alerta que você tenha descartado anteriormente para que possam aparecer novamente.

### Janela [window]

Restaurar documentos abertos ao iniciar Marked
: Quando ativado, Marked reabre os documentos que estavam abertos quando você saiu pela última vez. Desligue isso para começar sem janelas. Esta configuração é específica de Marked e independente da opção Dock **Fechar janelas ao sair de um aplicativo**.

Retornar o foco ao aplicativo anterior
: quando ativado, se uma ação aumentar/trazer atualização fizer com que Marcado fique em primeiro plano, o foco do teclado será retornado ao aplicativo que estava em primeiro lugar antes da atualização (como seu editor de texto). Quando desativado, Marcado nunca executa essa transferência de foco. Se Marcado não ficar na frente, esta opção não terá efeito.

Traga o documento atualizado para frente
: quando uma visualização for atualizada, selecione sua guia ou ordene sua janela para a frente **dentro de Marcado apenas**. Se outro aplicativo estiver na frente (por exemplo, seu editor de texto), Marcado permanecerá em segundo plano — a guia correta será selecionada para que esteja pronta quando você voltar para Marcado. Para exibir a visualização acima de todos os aplicativos sem ativar Marcado, use **Aumentar janela na atualização**.

Aumentar janela na atualização
: quando uma alteração é detectada em um arquivo monitorado, a janela de visualização desse documento ficará acima das outras janelas da sua área de trabalho sem ativar Marcado.

Translúcido no fundo
: esmaece a janela quando ela não está focada. Use o controle deslizante **Opacidade da janela** para definir a opacidade.

Desative recursos que consomem muita memória em documentos grandes
: desative alguns recursos que fazem uso intensivo do processador, como títulos recolhíveis, quando os documentos tiverem mais de 100k.

Novos documentos são abertos em
: escolha **Janelas separadas**, **Seguir o sistema** (a configuração de tabulação do macOS) ou **Guia na janela atual**. Ao usar guias, navegue com {% kbd cmd shift [/] %} e o [painel Quick Open](Quick_Open.html).

Usar ⌘1–⌘9 para selecionar estilos
: Ativado por padrão, de modo que {% kbd cmd 1 %} a {% kbd cmd 9 %} selecionam estilos. Desmarque para usar {% kbd cmd 1 %} a {% kbd cmd 8 %} para alternar para essa aba (e {% kbd cmd 9 %} para a última aba). Os atalhos de estilo passam então a começar em {% kbd opt cmd 1 %}. Consulte [Usar ⌘1–⌘9 para abas](Style_Manager.html#cmd-number-tabs).

Arquivos abertos pelo Finder
: Escolha o que acontece quando você abre um único arquivo Markdown pelo Finder, pelo Dock ou por Abrir com. **Seguir “Novos documentos são abertos em”** (o padrão) abre o arquivo em uma nova janela ou aba, como acima. **Substituir o documento em primeiro plano** troca o arquivo na janela do Marked em primeiro plano, de modo que revisar muitos arquivos pelo Finder não acumula janelas ou abas. A substituição ainda aparece no menu Histórico, e você pode voltar com {% kbd cmd [ %}. Abrir vários arquivos de uma vez, abrir um arquivo que já está aberto e abrir arquivos de dentro do Marked (como com [Quick Open](Quick_Open.html)) se comportam como de costume. Consulte também [Navegar por uma pasta de arquivos](Document_Navigation.html#browsing-a-folder-of-files).
