<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

O Marked 3 é um aplicativo diferente do Marked 2. Você continua escrevendo em outro lugar, e o Marked continua mostrando o documento quando você salva. O que mudou é até onde a visualização pode levar um texto: uma leitura longa, um livro, um script lido em voz alta ou um arquivo do Word.

Esta é a lista curta. O [registro completo de alterações](changelog.html) tem cada versão desde a 3.0.

## Ler [read-it]

O [Modo livro](Book_Mode.html) dispõe a visualização como um livro que se folheia, com uma capa, um sumário e um lugar lembrado. Ele usa a mesma paginação de um PDF paginado, então a visualização corresponde à exportação.

O [Modo de leitura](Reading_Mode.html) é para um documento longo. Ele guarda o seu lugar, destaca o bloco atual e salva realces que você pode comentar e exportar.

O [Teleprompter](Teleprompter.html) é para ler em voz alta. Ele muda para um tema de letras grandes e uma barra de controle, com reproduzir, pausar e voltar ao início. [Seguir a voz](Teleprompter.html#follow-voice) rola enquanto você fala, e a [Gravação](Teleprompter.html#recording) salva a tomada como M4A.

O [Deck](Deck.html) apresenta o preview como slides, com notas do apresentador, builds de lista, transições, seis temas e o modo Apresentar em uma segunda tela. Uma visão geral dos slides, agrupada pelos seus títulos `#`, permite ir a qualquer ponto. O Role para Editar pode acompanhar suas edições ao longo do deck.

## Entregar [hand-it-off]

O suporte a [Word](Working_With_DOCX.html) foi reescrito. Abra um DOCX e o Marked o transforma em Markdown limpo, com o controle de alterações como CriticMarkup. A exportação grava um DOCX com estilos reais do Word, cabeçalhos e rodapés.

O Marked compila projetos do [Scrivener 3](Scrivener_Support.html) e atualiza a visualização ao salvar. Ele faz esse trabalho sozinho, sem os scripts externos dos quais o Marked 2 dependia.

O [CriticMarkup](CriticMarkup.html) foi reescrito do mesmo modo. A visualização pode mostrar a marcação, o original e o texto editado, e o processamento não depende mais de scripts externos.

## Colocar para trabalhar [put-it-to-work]

As [regras personalizadas](Custom_Processor.html) executam um processador, um comando de shell ou uma transformação de texto quando um arquivo corresponde a um nome, um caminho ou algo no texto.

[Revisar uma pasta](Folder_Watching.html#review-a-folder) percorre os arquivos de uma pasta em ordem, com uma barra lateral e o progresso no título da janela, e marca cada um conforme você lê.

[Pergunte sobre o documento](AI_Ask_About_Document.html) resume um documento e responde a perguntas sobre ele com a Apple Intelligence, no seu Mac.

A [exportação de EPUB](EPUB_Export.html#designing-a-cover) pode desenhar uma capa a partir de uma cor, um degradê, um logotipo ou uma imagem inteira, em qualquer fonte instalada no Mac.
