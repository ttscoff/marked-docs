<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

O Deck transforma um documento Markdown em slides na prévia. Quebras, notas do apresentador e construções usam a mesma sintaxe do Deckset e do Pandoc. O Marked continua executando o processador atual do documento, inclusive um processador personalizado. O tema do deck pertence ao modo. Ele não fica no menu de estilo, e o estilo do documento volta quando você sai.

## Entrando no Deck [entering-deck]

Escolha {% appmenu Pré-visualização, Deck %}. Se um arquivo começa com `deck: true` e o documento não tem nenhuma escolha salva, ele abre no Deck. Uma escolha que você já fez para o documento tem prioridade sobre o arquivo. `deck: false` mantém o Deck desativado apenas quando não há escolha salva.

O Marked lembra, para cada documento, se o Deck estava ativado, em qual slide você estava e se você ativou o [Role para Editar](#deck-scroll-to-edit) para o deck. O slide é lembrado pela linha em que ele começa. Se você encerrar o app durante a apresentação (Present), a próxima abertura será no ensaio, não na apresentação.

O Deck não está disponível para uma prévia em HTML. Se o tema do deck não puder ser carregado, o Deck permanece desativado e a barra de status informa que não foi possível carregar o tema do deck.

Escolha **Deck** novamente, ou clique em **Exit** na faixa, para sair. Se a apresentação (Present) estiver em andamento, ela termina primeiro. Ao sair, o estilo do documento é restaurado e o menu de estilo é reativado.

## Ensaio [rehearsal]

A prévia mostra um slide em um quadro 16:9, ou 4:3 quando o arquivo diz `ratio: 4:3`. O quadro fica centralizado com barras sobre um palco escuro e é redimensionado para caber. Uma faixa na parte inferior mostra **Deck**, a contagem de slides (`3 / 12`), setas para o slide anterior e o próximo, um botão de visão geral, os menus de tema e aparência, um botão de reprodução para **Present** e **Exit**. Passe o cursor sobre um botão para ver o nome dele. As notas do apresentador do slide atual ficam nessa faixa e podem ser roladas. Se o slide for mais alto que o quadro, a faixa mostra **Overflow**. A visão do público não mostra isso.

O menu de estilo fica esmaecido enquanto o Deck está ativado, e as mudanças de estilo são ignoradas. O estilo salvo do documento não é alterado.

Quando a prévia é o primeiro respondedor:

- {% kbd right %}, {% kbd down %}, {% kbd space %} ou {% kbd pgdn %}: próxima etapa e, depois, o próximo slide.
- {% kbd left %}, {% kbd up %} ou {% kbd pgup %}: etapa anterior. Na primeira etapa de um slide, isso mostra o slide anterior totalmente construído.
- {% kbd cmd left %} ou {% kbd home %}: primeiro slide.
- {% kbd cmd right %} ou {% kbd end %}: último slide, totalmente construído.
- {% kbd o %}: abre a [visão geral dos slides](#overview). {% kbd o %} ou {% kbd esc %} a fecha novamente.
- {% kbd e %} e {% kbd shift E %}: próximo slide e slide anterior com uma edição, quando o [Role para Editar](#deck-scroll-to-edit) está ativado para o deck.
- {% kbd esc %} não sai do Deck.

Essas teclas mantêm o significado habitual enquanto você digita no editor de código-fonte ou em outro campo de texto.

Se o [CriticMarkup](CriticMarkup.html) estiver ativado, o Deck mostra o texto aceito durante todo o tempo em que o modo está ativado. Ao sair, a visualização que você estava usando é restaurada. Essa escolha temporária não é salva como sua configuração do CriticMarkup.

Um salvamento durante o ensaio reconstrói o deck e mantém você no slide que contém a linha armazenada.

### Visão geral dos slides [overview]

Pressione {% kbd o %} ou clique no botão de visão geral na faixa para ver todos os slides como blocos, no tema e na aparência atuais. O slide em que você está tem o número destacado. As setas movem o contorno, {% kbd home %} e {% kbd end %} pulam para o primeiro e o último bloco, e {% kbd return %} ou {% kbd space %} vai para o slide contornado. Você também pode clicar em um bloco. Pressione {% kbd o %} ou {% kbd esc %}, ou clique fora dos blocos, para fechar a visão geral sem mudar de slide.

Se pelo menos dois slides começam com um título de nível 1 (`# Title`), a visão geral agrupa os blocos em seções. Cada seção tem um cabeçalho com o texto do título e a quantidade de slides, e começa em uma nova linha. Os slides anteriores ao primeiro slide `# ` ficam em um grupo sem rótulo no topo. Clique em um cabeçalho para ir ao primeiro slide dessa seção. Pressione {% kbd [ %} ou {% kbd ] %} para mover o contorno para a seção anterior ou seguinte, e as setas para cima e para baixo continuam na seção vizinha. Para obter seções úteis, use um título `#` no slide que abre cada parte da sua apresentação e use `##` ou menor nos slides dentro dela. Um deck que usa `#` em todos os slides ganha um cabeçalho para cada slide.

A visão geral funciona no ensaio e na visão do apresentador, que tem seu próprio botão de visão geral. Na visão do apresentador, escolher um slide também move a tela do público. A tela do público nunca mostra a visão geral.

### Role para Editar em um deck [deck-scroll-to-edit]

Escolha **Role para Editar** no menu de contexto da prévia (clique com o botão direito) ou na barra de menus enquanto o Deck está ativado para ativá-lo no deck. Depois de cada salvamento, o deck passa a pular para o slide com a primeira edição, ou a última edição se os Ajustes (Settings) inverterem a ordem do diff. Pressione {% kbd e %} para ir ao próximo slide com uma edição e {% kbd shift E %} para voltar. Ambos voltam ao início ou ao fim quando chegam às extremidades. O slide em que você chega é mostrado totalmente construído.

O deck usa os mesmos marcadores de edição da prévia normal. Ative **Mostrar todos os marcadores de comparação** em {% prefspane Preview %} para ter um marcador, e portanto uma parada para {% kbd e %}, em todos os slides que mudaram. Essa escolha é independente do Role para Editar da prévia normal e vem desativada por padrão. Ela é salva com o documento, portanto continua ativada quando você abre o arquivo novamente. Os marcadores de edição nunca são desenhados em um slide. Durante a apresentação (Present), o deck não pula e {% kbd e %} não faz nada.

## Apresentar [present]

**Present** é o botão de reprodução na faixa e, no menu Preview, o item **Present Deck**. O item de menu só fica disponível enquanto o Deck está ativado.

Com dois ou mais monitores, o público vê o quadro no outro monitor, sem notas e sem faixa. A janela do seu documento permanece onde está e mostra as notas, o próximo slide, um cronômetro e a contagem de slides. No último slide, a área do próximo slide diz **End**. O cronômetro começa quando a apresentação começa. Clique no cronômetro para zerá-lo. Clique no quadro do público ou na miniatura do próximo slide para avançar. Clicar nas notas não avança.

Com um único monitor, a janela do documento ocupa a tela inteira com o quadro do público. Notas, faixa e cronômetro ficam ocultos. {% kbd esc %} sai da apresentação e volta ao ensaio. Isso não sai do Deck. {% kbd esc %} não faz nada enquanto um campo de texto está em foco.

Se o monitor do público for desconectado, a janela do público é fechada e a apresentação continua no único monitor que restou.

Um salvamento durante a apresentação não altera o que o público vê. O apresentador vê **Updated** quando uma nova versão está pronta. Aceite-a para reconstruir as duas visões e continuar no slide que contém a linha armazenada. Ao sair da apresentação, uma reconstrução pendente é aplicada ao voltar para o ensaio.

## Temas e aparência [themes]

O Deck tem seis temas: **Standard**, **League**, **Night**, **Solarized**, **Paper** e **Dracula**. Cada um tem uma aparência clara e uma escura, e você escolhe as duas separadamente. **Automatic** segue o seu Mac e muda junto com ele, até durante uma apresentação.

Você pode defini-los em quatro lugares. Do mais forte ao mais fraco:

1. {% appmenu Pré-visualização, Deck Theme %} e {% appmenu Pré-visualização, Deck Appearance %}, ou os dois menus pop-up na faixa durante o ensaio. O Marked lembra a escolha para aquele documento. Escolha **Document Default** para limpá-la.
2. `theme:` e `appearance:` no arquivo.
3. **Default deck theme** e **Default deck appearance** em {% prefspane Preview %}.
4. Standard, com a aparência que segue o seu Mac.

O tema e a aparência são resolvidos separadamente, então escolher uma aparência escura não altera o tema definido no arquivo. Os antigos `theme: light` e `theme: dark` continuam funcionando e significam Standard nessa aparência. Uma linha `appearance:` no mesmo arquivo tem prioridade sobre eles. Uma mudança é aplicada imediatamente à prévia e à tela do público, e mantém você no mesmo slide.

## Escrevendo slides [writing-slides]

Uma quebra de slide é uma linha que contém apenas `---`, com uma linha em branco acima e outra abaixo, fora de um bloco de código delimitado. Um `---` sem essas linhas em branco continua sendo uma linha horizontal. Código delimitado nunca é uma quebra, uma nota ou um comando. Um documento sem quebras é um único slide. Um slide vazio é descartado.

Os comandos ficam no topo do arquivo, um por linha, sem linha em branco entre eles. Uma linha em branco encerra o bloco. As mesmas chaves são lidas do YAML front matter quando o Marked já removeu esse bloco.

| Comando | Valores |
|---|---|
| `deck` | `true` ou `false` |
| `build-lists` | `true`, `false`, `all` (igual a `true`) ou `notFirst` |
| `ratio` | `16:9` ou `4:3` |
| `theme` | `standard`, `league`, `night`, `solarized`, `paper` ou `dracula` |
| `appearance` | `light`, `dark` ou `auto` |
| `transition` | `none`, `fade`, `push`, `cover`, `zoom`, `star` ou `cube` |

Os valores são comparados sem diferenciar maiúsculas de minúsculas. Um valor desconhecido é ignorado. Os padrões são: deck desativado, a menos que o menu o tenha ativado; listas sem construção; 16:9; tema Standard; uma aparência que segue o sistema; e nenhuma transição. Uma linha com qualquer outra chave encerra o bloco de comandos e permanece no slide.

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

Um parágrafo que começa com `^` é uma nota do apresentador. O acento circunflexo e o espaço seguinte são removidos. As notas podem ficar em qualquer lugar do slide e aparecem nessa ordem. Elas não fazem parte do slide.

Uma linha que contém apenas `. . .` faz uma pausa antes do próximo bloco. Uma linha que contém apenas `[.build-lists: notFirst]` (ou `true`, `false` ou `all`) define a construção de listas para aquele slide. A última linha desse tipo no slide prevalece, e a linha não é exibida. Uma linha que começa com `[fit]` seguido de um espaço ajusta essa linha à largura da coluna de conteúdo.

## Cores do slide [slide-colors]

Um slide pode definir suas próprias cores com linhas que contêm apenas um comando entre colchetes. As linhas não são exibidas, e a última linha de cada chave prevalece.

| Linha | Efeito |
| --- | --- |
| `[.alt]` | Usa a paleta alternativa do tema atual, para que o slide se destaque do resto do deck. Cada tema tem a sua, em claro e escuro. |
| `[.background: #102030]` | Define o fundo do slide. |
| `[.color: #ffffff]` | Define a cor do texto. |
| `[.accent: #ff8800]` | Define o destaque usado na linha sob um título, nos marcadores, nos links e na barra das citações. |

As cores são `#rgb` ou `#rrggbb`. Um valor que não seja uma cor é ignorado. Se você definir um fundo sem cor de texto, o texto fica branco ou quase preto, o que for mais legível. O destaque nunca é deduzido, então um slide com apenas um fundo personalizado mantém o destaque do tema, que pode não ser legível sobre ele. Linhas explícitas substituem a paleta alternativa, então `[.alt]` com `[.accent: #00ff00]` dá as cores alternativas com destaque verde.

As cores valem apenas para aquele slide, inclusive para sua miniatura na visão geral e sua prévia na janela do apresentador. Linhas dentro de um bloco de código delimitado ficam como estão.

## Transições [transitions]

Uma transição anima a passagem de um slide para o seguinte. Defina uma para o deck inteiro com `transition:` no bloco de comandos ou no front matter, e substitua-a em um slide com uma linha que contém apenas `[.transition: push]`. A linha não é exibida, e a última no slide prevalece. `[.transition: none]` desativa as transições naquele slide.

| Nome | Movimento |
|---|---|
| `fade` | O slide antigo se dissolve para revelar o novo. |
| `push` | O novo slide empurra o antigo para a esquerda. |
| `cover` | O novo slide desliza para dentro, sobre o antigo. |
| `zoom` | O slide antigo cresce e se dissolve enquanto o novo se acomoda. |
| `star` | Uma cortina em estrela. O novo slide se abre por uma estrela de cinco pontas que cresce. Ao voltar, a estrela se fecha sobre o slide que você está deixando. Uma brincadeira, mas funciona. |
| `cube` | O slide gira até o próximo como uma face de um cubo. O quadro recua para a volta caber e depois volta ao tamanho. |

A transição de um slide é a usada quando você chega a ele. Voltar reproduz o movimento ao contrário, usando a transição do slide que você está deixando. Cada uma dura cerca de 0,4 segundo. Construções de lista e pausas não são animadas, e o mesmo vale para entrar no Deck, reconstruir após um salvamento ou pular para uma linha. As duas telas são animadas durante a apresentação (Present). Com Reduzir movimento ativado em Ajustes do Sistema, os slides mudam instantaneamente.

## Layout [layout]

Slides do tipo título são centralizados: um título, ou um título mais um parágrafo de até 240 caracteres, uma única citação em bloco ou uma única imagem. Todos os outros slides ficam alinhados ao topo, com listas, código e tabelas alinhados à esquerda.

Imagens e vídeos ficam dentro do slide. Uma imagem ou um clipe sozinho preenche o quadro sem cortes, e um que apareça sob um título ou ao lado de uma linha de texto ocupa o espaço que sobrar. Use uma tag de imagem do Markdown para uma figura. Um vídeo funciona da mesma forma: quando o arquivo é de um tipo de vídeo conhecido (`mp4`, `m4v`, `mov`, `webm` ou `ogv`), `![](clip.mp4)` se torna um reprodutor de vídeo no Deck, e o seu Markdown continua como está. Uma tag `<video>` em HTML também funciona. Um vídeo é uma etapa de construção. Avance uma vez para reproduzi-lo, e o próximo avanço o interrompe e passa adiante, então você nunca precisa clicar no reprodutor. Voltar rebobina o clipe, e o clipe também para quando você sai do slide dele. Na visualização do apresentador, o clipe é reproduzido sem som, e a área do próximo slide mostra "Reproduzir vídeo" antes de ele começar. Mantenha os arquivos em uma pasta ao lado do documento e vincule-os com caminhos relativos.

Quando a construção de listas está ativada, os itens aparecem na ordem do código-fonte. `notFirst` deixa o primeiro item visível e constrói o restante. Uma pausa `. . .` é uma etapa própria, e uma lista depois dessa pausa continua sendo construída item por item.

## Outros modos [other-modes]

Iniciar o Deck desativa o Book Mode, o Teleprompter, o Reading Mode e o Speed Read. Ativar qualquer um deles faz você sair do Deck primeiro.
