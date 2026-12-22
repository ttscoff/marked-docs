# <%= @title %>

O Teleprompter é um modo de visualização para ler um documento em voz alta. Ele carrega um tema integrado com letras grandes, mantém a linha atual em uma faixa mais clara no meio da tela e coloca os controles de reprodução sobre a visualização. O tema pertence ao modo. Ele não aparece no menu de estilos, e um estilo personalizado que você tenha instalado com o mesmo nome não é alterado.

## Entrando no Teleprompter [entering-teleprompter]

Escolha {% appmenu Preview, Teleprompter %}, ou clique com o botão direito na visualização e escolha **Teleprompter**. O Marked muda para o tema do teleprompter e mostra a barra de controles, pausado no ponto em que você já estava lendo. Play ou Follow Voice inicia o movimento. Entrar no modo não volta ao topo nem entra em tela cheia.

Escolha Teleprompter novamente, clique no **X** da barra de controles ou pressione {% kbd esc %} para sair. Se você estiver digitando em um campo de texto, {% kbd esc %} continua nesse campo. Ao sair, o estilo que você estava usando é restaurado. O Marked não mantém o Teleprompter ativo depois que você fecha o aplicativo.

O Teleprompter precisa de uma visualização com rolagem vertical. Ele não está disponível para documentos HTML nem para layouts horizontais.

## Controles [controls]

A barra permanece sobre a visualização, inclusive quando a barra de ferramentas da janela está oculta.

- **Play / Pause** inicia ou pausa tudo o que estiver ativo: a rolagem, o Follow Voice e uma gravação. {% kbd space %} faz o mesmo. Manter a tecla pressionada não fica alternando. Play retoma o que estava em execução antes da pausa. Se nada estava em execução, Play inicia a rolagem.
- **Rewind** pausa a rolagem, o Follow Voice e uma gravação, e volta ao topo. A gravação continua pausada para você poder começar a tomada novamente do início. Você permanece no Teleprompter.
- **Record** captura sua voz em um arquivo M4A. Veja [Gravação](#recording).
- **Follow Voice** rola a tela conforme você lê. Veja [Follow Voice](#follow-voice).
- **−** e **+** diminuem ou aumentam a velocidade da rolagem. A barra mostra a velocidade em palavras por minuto e um cronômetro. Enquanto uma tomada estiver aberta, o relógio acompanha a gravação. Caso contrário, acompanha a rolagem e o Follow Voice. Rewind volta o relógio a zero quando você não está gravando. As teclas de [Rolagem automática](Autoscroll.html) alteram a mesma velocidade.
- **X** sai do Teleprompter.

## Follow Voice [follow-voice]

O Follow Voice rola a visualização conforme você lê. Ele fica na barra do Teleprompter. Clique no microfone e ele fica vermelho enquanto o Marked está ouvindo. Leia mais rápido e a visualização acompanha. Diminua o ritmo, tropece ou pare, e ela espera.

Play e Follow Voice não funcionam ao mesmo tempo. Iniciar um para o outro. Clique no microfone novamente para parar de ouvir. Isso não para uma gravação. {% kbd space %} pausa juntos a rolagem, o Follow Voice e uma gravação.

Na primeira vez, o macOS pede acesso ao reconhecimento de fala e ao microfone. O reconhecimento permanece neste Mac. Se o reconhecimento no dispositivo não estiver disponível para o idioma atual, ou se nenhum microfone estiver conectado, o Marked avisa e mantém o Follow Voice desligado.

As pausas programadas no código-fonte em Markdown são para a rolagem constante. O Follow Voice não as utiliza.

## Gravação [recording]

O círculo ao lado de Rewind grava sua voz enquanto você lê. O arquivo contém apenas áudio, salvo como M4A.

Record abre as configurações antes do início da tomada:

- **Microphone** é o padrão do sistema, ou um que você escolha.
- **Start with** é Autoscroll, Follow Voice ou nada mais. Nada mais espera até você pressionar Play ou ativar o Follow Voice.
- **Countdown** é nenhum, 3, 5 ou 10 segundos. A contagem aparece na visualização e depois a tomada começa.
- **Save recording** pergunta onde colocar o arquivo quando você termina, ou salva em uma pasta que você escolher.
- **Stop recording at the end of the script** encerra a tomada quando a rolagem ou o Follow Voice chega ao fim. Essa opção vem ativada, a menos que você a desative.

Enquanto o áudio está sendo gravado, o botão é um quadrado vermelho. Pause, e ele se torna um círculo vermelho apagado. Play, ou {% kbd space %}, pausa juntos a rolagem, o Follow Voice e a gravação, e depois os retoma. Desativar apenas o Follow Voice mantém a gravação em andamento. Rewind pausa a tomada e volta ao topo, para você poder ler novamente sem descartar o áudio.

Clique no botão de gravação novamente para terminar. Se você pediu para ser perguntado, escolha onde salvar o M4A. Cancele isso e o Marked mantém o arquivo e o mostra no Finder. Uma tomada sem áudio é descartada, e o Marked avisa que nada foi gravado.

O cronômetro acompanha a gravação enquanto uma tomada estiver aberta. Ele só avança enquanto o áudio está sendo gravado, e Rewind não o volta a zero. Quando você não está gravando, o relógio acompanha a rolagem e o Follow Voice, e Rewind o volta a zero.

Na primeira vez que você grava, o macOS pede acesso ao microfone. Gravar não precisa de reconhecimento de fala. Quem precisa dele é o Follow Voice.

## Estilo e outros modos [style-and-other-modes]

O menu de estilos fica esmaecido enquanto o Teleprompter está ativo, e as alterações de estilo são ignoradas. O estilo salvo do documento não muda, então a exportação usa esse estilo novamente depois que você sai. Imprimir com o Teleprompter ativo usa o tema do teleprompter, porque é a visualização na tela. Saia do modo antes quando quiser o estilo habitual na página.

Iniciar o Teleprompter desativa Book Mode, Reading Mode, Speed Read e Deck. Ativar qualquer um deles sai do Teleprompter.

Se o [CriticMarkup](CriticMarkup.html) estiver ativado, o Teleprompter mostra a visualização Edited e oculta a barra Markup, Original e Edited. Ao sair, a visualização que você estava usando é restaurada. Essa escolha temporária não é salva como sua configuração do CriticMarkup.

## Pausas no roteiro [pauses-in-the-script]

Você ainda pode inserir pausas programadas no código-fonte em Markdown. Quando esse ponto chega ao meio da tela, a rolagem espera pelo número de segundos que você definiu. Veja [Pausas da rolagem automática](Special_Syntax.html#pauses).
