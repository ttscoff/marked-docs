<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Opções em {% prefspane Export %}:

(Veja [Exportando](Exporting.html) para mais informações)

![Configurações: Exportar][1]

[1]: images/screenshots/preferences-Export.jpg @2x width=920px height=1031px class=preferencepane-scroll

### Perfis de exportação [export-profile]

Perfil de exportação
: Escolha um perfil salvo no menu. Os perfis guardam um conjunto completo de preferências de exportação para alternar entre fluxos (por exemplo, PDF de impressão ou HTML da web). O perfil atual é atualizado quando as configurações mudam. Consulte [Perfis de exportação](Exporting.html#export-profiles).

Novo
: Cria um novo perfil a partir das configurações atuais.

Gerenciar
: Abre o gerenciador de perfis para renomear, duplicar ou excluir perfis.

### Impressão e PDF [printpdf]

Desativar links/destaques para PDF/Print
: Remove a formatação (sublinhado e cor) dos links ao imprimir.

Incluir URL como anotação de texto
: Ao imprimir ou exportar PDF, o URL de um link aparece depois do texto vinculado.

Incorporar imagens ao copiar HTML
: Quando ativado, copiar HTML para a área de transferência procura imagens locais e as codifica em Base64 como URLs de dados no código.

Imprimir cores e imagens de fundo
: Por padrão, o Marked imprime ou exporta com fundo branco. Ative esta opção para incluir cores e imagens de fundo dos estilos personalizados.

Incluir destaques do modo de leitura
: Incluir por padrão os destaques de leitura salvos ao imprimir ou salvar como PDF.

Mostrar comentários em Print/PDF
: Inclui comentários de CriticMarkup, Scrivener, Word e Fountain como texto destacado ao imprimir ou exportar PDF. As notas de rodapé já estão no documento e não mudam.

Evite manchetes órfãs
: Impede que o título da seção seguinte fique no fim da página sem o conteúdo que o segue.

Use o primeiro H1 como título substituto
: Em apps como o Bear ou na pré-visualização em streaming, esta opção permite substituir o nome do arquivo pelo conteúdo do primeiro H1. Se houver metadados de "title", eles sempre têm prioridade.

Adicionar título à seção de citações
: Insere este título antes da lista de referências quando o documento ainda não tem um.

Título
: Texto do título da lista de referências. O padrão é Referências. Este campo fica disponível quando **Adicionar título à seção de citações** está ativado.

Notas de rodapé antes das citações
: Mantém as notas acima da lista de referências. Desativado, a lista vem primeiro e as notas depois. Isso vale quando o Apex coloca a lista automaticamente. A opção fica indisponível enquanto **Notas de rodapé no final da página** estiver ativada.

Notas de rodapé no final da página
: Coloca as notas no final da página em que aparecem, em vez do final do documento. O PDF paginado e o modo livro usam essa colocação. Enquanto estiver ativada, **Notas de rodapé antes das citações** e **Antes das notas de rodapé** ficam indisponíveis.

Custom tamanho da fonte para exportação/impressão
: Se estiver ativado, todo o texto é dimensionado conforme o tamanho em pontos escolhido (a base padrão é 10 pontos).

Custom tamanho da fonte para exportação/impressão
: Tamanho em pontos usado quando **Custom tamanho da fonte para exportação/impressão** está ativado. O intervalo vai de 8 a 24.

### Índice [table-of-contents]

Imprimir índice
: Inclui um índice automático na impressão ou no PDF.

Quebra de página depois
: Passa para uma nova página depois de um índice inserido. Disponível quando **Imprimir índice** está ativado.

Marcador do nível H1 do sumário
: Escolhe o marcador de lista das entradas H1 do índice. **Marcador do nível H2 do sumário** até **Marcador do nível H6 do sumário** definem o marcador de cada nível mais profundo. Os níveis depois de H6 usam o marcador de H6.

### Definir margens de impressão (especificadas em pontos) [margins]

Margem superior
: Margem superior de impressão, em pontos. **Margem inferior**, **Margem esquerda** e **Margem direita** definem os outros três lados.

### Cabeçalhos e rodapés: [headers-and-footers]

Configure a fonte, o logotipo, os campos de cabeçalho e rodapé, os formatos de data e hora, a inclusão na primeira página, o deslocamento da numeração e as bordas. Os marcadores incluem `%title`, `%logo`, `%page`, `%total`, `%date`, `%time`, `%h1`, `%h2` e outros.

Consulte [Cabeçalhos e Rodapés](Exporting.html#headers-and-footers) em [Exportando](Exporting.html) para a referência dos marcadores e exemplos. Consulte [Formatos de data e hora](Exporting.html#dateandtimeformats) para os códigos de `%date` e `%time`.

Fonte:
: Fonte dos cabeçalhos e rodapés.

Tamanho da fonte do cabeçalho/rodapé
: Tamanho em pontos do texto de cabeçalho e rodapé.

Cabeçalho esquerdo
: Texto ou marcadores do lado esquerdo do cabeçalho. **Cabeçalho central** e **Cabeçalho direito** definem os outros campos do cabeçalho. **Rodapé esquerdo**, **Rodapé central** e **Rodapé direito** definem os campos do rodapé.

Formato de data
: Cadeia de formato no estilo strftime para `%date` em cabeçalhos e rodapés. O padrão é `%m-%d-%Y`. Consulte [Formatos de data e hora](Exporting.html#dateandtimeformats).

Formato de hora
: Cadeia de formato no estilo strftime para `%time` em cabeçalhos e rodapés. O padrão é `%I:%M %p`. Consulte [Formatos de data e hora](Exporting.html#dateandtimeformats).

Cabeçalho na primeira página
: Se estiver desmarcado, a primeira página não imprime cabeçalho.

Rodapé na primeira página
: Se estiver desmarcado, a primeira página não imprime rodapé.

Deslocamento da numeração de páginas:
: Ajusta o número em que a numeração começa. Por exemplo, se o índice estiver na primeira página e você quiser que a numeração comece na segunda, defina o deslocamento como -1. A página 2 passa a ser a página 1 e o total de páginas é ajustado.

Borda abaixo do cabeçalho
: Imprime uma linha horizontal abaixo do cabeçalho.

Borda acima do rodapé
: Imprime uma linha horizontal acima do rodapé.

Logotipo:
: Caminho da imagem usada para `%logo` em um cabeçalho ou rodapé.

**Restaurar formatos padrão** fica na janela de exportação de PDF, em Cabeçalhos e rodapés. O botão redefine as cadeias de data e hora para `%m-%d-%Y` e `%I:%M %p`.

### Quebras de página: [page-breaks]

Substitua regras horizontais por quebras de página
: Transforma as regras horizontais do documento em quebras de página. Isso também força as notas para uma nova página.

Antes das notas de rodapé
: Coloca as notas de rodapé, se houver, em uma página própria no final do documento impresso. Indisponível enquanto **Notas de rodapé no final da página** estiver ativada.

Antes das citações
: Começa a lista de referências em uma nova página. Um título logo acima permanece com a lista.

Antes do primeiro semestre
: Usa os títulos de nível 1 como divisores de seção, sempre começando-os em uma nova página.

Antes do H2
: Usa os títulos de nível 2 como divisores de seção, sempre começando-os em uma nova página.

Excluir primeiro H1
: Ignora o primeiro título de nível um do documento quando os H1 servem como quebras de página. Esta caixa aparece quando **Antes do primeiro semestre** está ativado.

Mostrar quebras de página na pré-visualização
: Mostra uma linha tracejada clara onde as quebras são inseridas com a sintaxe &lt;!\--BREAK\--&gt; ou ao marcar as opções de quebra automática nas configurações de exportação.
