<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

O teleprompter é um modo de pré-visualização para ler um documento em voz alta. Ele carrega um tema embutido em tipo grande, mantém a linha atual numa faixa mais clara no meio e coloca os controles de reprodução na pré-visualização. O tema pertence ao modo. Ele não aparece no menu de estilos, e um estilo próprio instalado com o mesmo nome fica intacto.

## Entrar no teleprompter [entering-teleprompter]

Escolha {% appmenu Pré-visualização, Teleprompter %}, ou clique com o botão direito na pré-visualização e escolha **Teleprompter**. O Marked muda para o tema do teleprompter e mostra a barra de controles, pausada no ponto em que você já estava lendo. Reproduzir ou Seguir a voz põe o movimento em marcha. Entrar no modo não salta para o início e não vai para tela cheia.

Escolha Teleprompter de novo, clique no **X** da barra ou pressione {% kbd esc %} para sair. Se você estiver digitando num campo de texto, {% kbd esc %} fica nesse campo. Ao sair, o Marked restaura o estilo que você usava. O Marked não lembra o teleprompter depois que você encerra o app.

O teleprompter precisa de uma pré-visualização que role na vertical. Ele não está disponível para documentos HTML nem para layouts horizontais.

## Controles [controls]

A barra fica na pré-visualização, inclusive quando a barra de ferramentas da janela está oculta.

- **Reproduzir / Pausar** inicia ou segura tudo o que está ativo: a rolagem, Seguir a voz e uma gravação. {% kbd space %} faz o mesmo. Manter a tecla pressionada não continua alternando. Reproduzir traz de volta o que estava em andamento antes da pausa. Se nada estava, Reproduzir inicia a rolagem.
- **Retroceder** pausa a rolagem, Seguir a voz e uma gravação, e salta para o início. A gravação fica pausada para você recomeçar a tomada do começo. Você continua no teleprompter.
- **Gravar** captura a sua voz como M4A. Veja [Gravação](#recording).
- **Seguir a voz** rola a pré-visualização enquanto você lê. Veja [Seguir a voz](#follow-voice).
- **−** e **+** diminuem ou aumentam a velocidade da rolagem. A barra mostra a velocidade em palavras por minuto e um cronômetro. Enquanto uma tomada está aberta, o relógio segue a gravação. Caso contrário, segue a rolagem e Seguir a voz. Retroceder zera o relógio quando você não está gravando. As teclas de [Rolagem automática](Autoscroll.html) mudam a mesma velocidade.
- **X** sai do teleprompter.

## Seguir a voz [follow-voice]

Seguir a voz rola a pré-visualização enquanto você lê. O controle fica na barra do teleprompter. Clique no microfone e ele fica vermelho enquanto o Marked escuta. Leia mais rápido e a pré-visualização acompanha. Diminua o ritmo, tropece ou pare, e ela espera.

Reproduzir e Seguir a voz não funcionam ao mesmo tempo. Iniciar um interrompe o outro. Clique de novo no microfone para parar de escutar. Isso não para uma gravação. {% kbd space %} pausa a rolagem, Seguir a voz e uma gravação juntas.

Na primeira vez, o macOS pede o reconhecimento de fala e o microfone. O reconhecimento fica neste Mac. Se o reconhecimento no aparelho não estiver disponível para o idioma atual, ou se não houver microfone conectado, o Marked avisa e deixa Seguir a voz desligado.

As pausas cronometradas no Markdown servem para a rolagem constante. Seguir a voz não as usa.

## Gravação [recording]

O círculo ao lado de retroceder grava a sua voz enquanto você lê. O arquivo é só áudio, salvo como M4A.

Gravar abre os ajustes antes de a tomada começar:

- **Microfone** é o padrão do sistema, ou um que você escolha.
- **Começar com** é Rolagem automática, Seguir a voz ou nada mais. Nada mais espera até você pressionar Reproduzir ou ligar Seguir a voz.
- **Contagem regressiva** é nenhuma, 3, 5 ou 10 segundos. A contagem aparece na pré-visualização e depois a tomada começa.
- **Salvar gravação** pergunta onde colocar o arquivo ao terminar, ou salva numa pasta que você escolha.
- **Parar a gravação no fim do script** encerra a tomada quando a rolagem ou Seguir a voz chega ao fim. Essa opção fica ligada até você desligá-la.

Enquanto o áudio está sendo gravado, o botão é um quadrado vermelho. Na pausa, vira um círculo vermelho fosco. Reproduzir, ou {% kbd space %}, segura a rolagem, Seguir a voz e a gravação juntas e depois as traz de volta. Desligar Seguir a voz sozinho deixa a gravação continuar. Retroceder pausa a tomada e salta para o início, para você ler de novo sem descartar o áudio.

Clique de novo no botão de gravar para terminar. Se você pediu para ser perguntado, escolha onde salvar o M4A. Se cancelar, o Marked guarda o arquivo e o mostra no Finder. Uma tomada sem áudio é descartada, e o Marked diz que nada foi gravado.

O cronômetro segue a gravação enquanto uma tomada está aberta. Ele só corre enquanto o áudio está sendo gravado, e retroceder não o zera. Quando você não está gravando, o relógio segue a rolagem e Seguir a voz, e retroceder o zera.

Na primeira gravação, o macOS pede o microfone. Gravar não precisa de reconhecimento de fala. Quem precisa é Seguir a voz.

## Estilo e outros modos [style-and-other-modes]

O menu de estilos fica esmaecido enquanto o teleprompter está ligado, e as mudanças de estilo são ignoradas. O estilo salvo do documento não muda, então a exportação volta a usar esse estilo depois que você sai. Imprimir com o teleprompter ligado usa o tema do teleprompter, porque essa é a pré-visualização na tela. Saia do modo primeiro quando quiser o estilo habitual na impressão.

Iniciar o teleprompter desliga o modo livro, o modo de leitura e a leitura rápida. Ligar qualquer um desses sai do teleprompter.

Se o [CriticMarkup](CriticMarkup.html) estiver ativado, o teleprompter mostra a vista editada e oculta a barra Marcação, Original e Editado. Ao sair, o Marked restaura a vista que você usava. Essa escolha temporária não é salva como ajuste do CriticMarkup.

## Pausas no script [pauses-in-the-script]

Você ainda pode inserir pausas cronometradas na fonte Markdown. Quando esse ponto chega ao meio da tela, a rolagem espera o número de segundos que você definiu. Veja [Pausas de rolagem automática](Special_Syntax.html#pauses).
