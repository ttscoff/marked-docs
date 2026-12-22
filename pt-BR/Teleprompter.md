# <%= @title %>

O Teleprompter é um modo de visualização para ler um documento em voz alta. Ele carrega um tema integrado com letras grandes, mantém a linha atual em uma faixa mais clara no meio da tela e coloca os controles de reprodução sobre a visualização. O tema pertence ao modo. Ele não aparece no menu de estilos, e um estilo personalizado que você tenha instalado com o mesmo nome não é alterado.

## Entrando no Teleprompter [entering-teleprompter]

Escolha {% appmenu Pré-visualização, Teleprompter %}, ou clique com o botão direito na visualização e escolha **Teleprompter**. O Marked muda para o tema do teleprompter e mostra a barra de controles, pausado no ponto em que você já estava lendo. Reproduzir ou Seguir a voz inicia o movimento. Entrar no modo não volta ao topo nem entra em tela cheia.

Escolha Teleprompter novamente, clique no **X** da barra de controles ou pressione {% kbd esc %} para sair. Se você estiver digitando em um campo de texto, {% kbd esc %} continua nesse campo. Ao sair, o estilo que você estava usando é restaurado. O Marked não mantém o Teleprompter ativo depois que você fecha o aplicativo.

O Teleprompter precisa de uma visualização com rolagem vertical. Ele não está disponível para documentos HTML nem para layouts horizontais.

## Controles [controls]

A barra permanece sobre a visualização, inclusive quando a barra de ferramentas da janela está oculta.

- **Reproduzir / Pausar** inicia ou pausa tudo o que estiver ativo: a rolagem, Seguir a voz e uma gravação. {% kbd space %} faz o mesmo. Manter a tecla pressionada não fica alternando. Reproduzir retoma o que estava em execução antes da pausa. Se nada estava em execução, Reproduzir inicia a rolagem.
- **Voltar ao início** pausa a rolagem, Seguir a voz e uma gravação, e volta ao topo. A gravação continua pausada para você poder começar a tomada novamente do início. Você permanece no Teleprompter.
- **Gravar** captura sua voz em um arquivo M4A. Veja [Gravação](#recording).
- **Seguir a voz** rola a tela conforme você lê. Veja [Seguir a voz](#follow-voice).
- **−** e **+** diminuem ou aumentam a velocidade da rolagem. A barra mostra a velocidade em palavras por minuto e um cronômetro. Enquanto uma tomada estiver aberta, o relógio acompanha a gravação. Caso contrário, acompanha a rolagem e Seguir a voz. Voltar ao início zera o relógio quando você não está gravando. As teclas de [Rolagem automática](Autoscroll.html) alteram a mesma velocidade.
- **X** sai do Teleprompter.

## Seguir a voz [follow-voice]

Seguir a voz rola a visualização conforme você lê. Ele fica na barra do Teleprompter. Clique no microfone e ele fica vermelho enquanto o Marked está ouvindo. Leia mais rápido e a visualização acompanha. Diminua o ritmo, tropece ou pare, e ela espera.

Reproduzir e Seguir a voz não funcionam ao mesmo tempo. Iniciar um para o outro. Clique no microfone novamente para parar de ouvir. Isso não para uma gravação. {% kbd space %} pausa juntos a rolagem, Seguir a voz e uma gravação.

Na primeira vez, o macOS pede acesso ao reconhecimento de fala e ao microfone. O reconhecimento permanece neste Mac. Se o reconhecimento no dispositivo não estiver disponível para o idioma atual, ou se nenhum microfone estiver conectado, o Marked avisa e mantém Seguir a voz desligado.

As pausas programadas no código-fonte em Markdown são para a rolagem constante. Seguir a voz não as utiliza.

## Gravação [recording]

O círculo ao lado de Voltar ao início grava sua voz enquanto você lê. O arquivo contém apenas áudio, salvo como M4A.

Gravar abre as configurações antes do início da tomada:

- **Microfone** é o padrão do sistema, ou um que você escolha.
- **Começar com** é Rolagem automática, Seguir a voz ou nada mais. Nada mais espera até você pressionar Reproduzir ou ativar Seguir a voz.
- **Contagem regressiva** é nenhum, 3, 5 ou 10 segundos. A contagem aparece na visualização e depois a tomada começa.
- **Salvar gravação** pergunta onde colocar o arquivo quando você termina, ou salva em uma pasta que você escolher.
- **Parar a gravação ao final do roteiro** encerra a tomada quando a rolagem ou Seguir a voz chega ao fim. Essa opção vem ativada, a menos que você a desative.

Enquanto o áudio está sendo gravado, o botão é um quadrado vermelho. Pause, e ele se torna um círculo vermelho apagado. Reproduzir, ou {% kbd space %}, pausa juntos a rolagem, Seguir a voz e a gravação, e depois os retoma. Desativar apenas Seguir a voz mantém a gravação em andamento. Voltar ao início pausa a tomada e volta ao topo, para você poder ler novamente sem descartar o áudio.

Clique no botão de gravação novamente para terminar. Se você pediu para ser perguntado, escolha onde salvar o M4A. Cancele isso e o Marked mantém o arquivo e o mostra no Finder. Uma tomada sem áudio é descartada, e o Marked avisa que nada foi gravado.

O cronômetro acompanha a gravação enquanto uma tomada estiver aberta. Ele só avança enquanto o áudio está sendo gravado, e Voltar ao início não o volta a zero. Quando você não está gravando, o relógio acompanha a rolagem e Seguir a voz, e Voltar ao início o volta a zero.

Na primeira vez que você grava, o macOS pede acesso ao microfone. Gravar não precisa de reconhecimento de fala. Quem precisa dele é Seguir a voz.

## Estilo e outros modos [style-and-other-modes]

O menu de estilos fica esmaecido enquanto o Teleprompter está ativo, e as alterações de estilo são ignoradas. O estilo salvo do documento não muda, então a exportação usa esse estilo novamente depois que você sai. Imprimir com o Teleprompter ativo usa o tema do teleprompter, porque é a visualização na tela. Saia do modo antes quando quiser o estilo habitual na página.

Iniciar o Teleprompter desativa o Modo livro, o Modo de leitura, a Leitura rápida e o Deck. Ativar qualquer um deles sai do Teleprompter.

Se o [CriticMarkup](CriticMarkup.html) estiver ativado, o Teleprompter mostra a visualização Editado e oculta a barra Markup, Original e Editado. Ao sair, a visualização que você estava usando é restaurada. Essa escolha temporária não é salva como sua configuração do CriticMarkup.

## Pausas no roteiro [pauses-in-the-script]

Você ainda pode inserir pausas programadas no código-fonte em Markdown. Quando esse ponto chega ao meio da tela, a rolagem espera pelo número de segundos que você definiu. Veja [Pausas da rolagem automática](Special_Syntax.html#pauses).
