<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Opciones en {% prefspane Export %}:

(Consulte [Exportación](Exporting.html) para más información)

![Ajustes: Exportación][1]

[1]: images/screenshots/preferences-Export.jpg @2x width=920px height=1031px class=preferencepane-scroll

### Export Profiles [export-profile]

Perfil de exportación
: Elija un perfil guardado en el menú. Los perfiles guardan un conjunto completo de preferencias de exportación para cambiar de flujo de trabajo (por ejemplo, PDF de impresión frente a HTML web). El perfil actual se actualiza cuando cambian los ajustes. Consulte [Perfiles de exportación](Exporting.html#export-profiles).

Nuevo
: Crea un perfil nuevo a partir de los ajustes actuales.

Administrar
: Abre el gestor de perfiles para renombrar, duplicar o eliminar perfiles.

### Print and PDF [printpdf]

Deshabilitar enlaces/resaltados para PDF/Imprimir
: Quita el formato (subrayado y color) de los enlaces al imprimir.

Incluir URL como anotación de texto
: Al imprimir o exportar a PDF, la URL de un enlace aparece después del texto enlazado.

Incrustar imágenes al copiar HTML
: Si está activado, al copiar HTML al portapapeles se buscan las imágenes locales y se codifican en Base64 como URL de datos en el código.

Imprimir colores e imágenes de fondo
: De forma predeterminada, Marked imprime o exporta con fondo blanco. Active esta opción para incluir los colores e imágenes de fondo de los estilos personalizados.

Incluir resaltados del modo de lectura
: Incluir por defecto los resaltados de lectura guardados al imprimir o guardar como PDF.

Mostrar comentarios en Print/PDF
: Incluye los comentarios de CriticMarkup, Scrivener, Word y Fountain como texto resaltado al imprimir o exportar a PDF. Las notas al pie ya aparecen en el documento y no cambian.

Evite titulares huérfanos
: Evita que el titular de la sección siguiente quede al final de una página sin el contenido que le sigue.

Utilice el primer H1 como título alternativo
: En apps como Bear o en la vista previa en streaming, esta opción permite sustituir el nombre de archivo por el contenido del primer H1. Si hay metadatos de "title", esos tienen siempre prioridad.

Añadir título a la sección de citas
: Inserta este título antes de la lista de referencias cuando el documento aún no tiene uno.

Título
: Texto del título de la lista de referencias. El valor predeterminado es Referencias. Este campo está disponible cuando **Añadir título a la sección de citas** está activado.

Notas antes de las citas
: Mantén las notas encima de la lista de referencias. Si lo desactivas, la lista va primero y las notas después. Se aplica cuando Apex coloca la lista automáticamente. La opción no está disponible mientras **Notas a pie de página al final de la página** está activada.

Notas a pie de página al final de la página
: Coloque las notas a pie de página en la parte inferior de la página en la que aparecen, en lugar de al final del documento. El PDF paginado y el modo libro usan esta colocación. Mientras está activada, **Notas antes de las citas** y **Antes de las notas a pie de página** no están disponibles.

Custom tamaño de fuente para exportar/imprimir
: Si está activado, todo el texto se escala según el tamaño en puntos elegido (la base predeterminada es 10 puntos).

Custom tamaño de fuente para exportar/imprimir
: Tamaño en puntos usado cuando **Custom tamaño de fuente para exportar/imprimir** está activado. El rango es de 8 a 24.

### Tabla de contenido [table-of-contents]

Imprimir tabla de contenidos
: Incluye un índice automático en la impresión o el PDF.

Salto de página después
: Salta a una página nueva después de un índice insertado. Disponible cuando **Imprimir tabla de contenidos** está activado.

TOC level H1 marker
: Elige el marcador de lista de las entradas H1 del índice. **TOC level H2 marker** hasta **TOC level H6 marker** fijan el marcador de cada nivel más profundo. Los niveles posteriores a H6 usan el marcador de H6.

### Definir márgenes de impresión (especificados en puntos) [margins]

Top margin
: Margen superior de impresión, en puntos. **Bottom margin**, **Left margin** y **Right margin** fijan los otros tres lados.

### Encabezados y pies de página: [headers-and-footers]

Configure la fuente, el logotipo, los campos de encabezado y pie, los formatos de fecha y hora, la inclusión en la primera página, el desplazamiento de la numeración y los bordes. Los marcadores incluyen `%title`, `%logo`, `%page`, `%total`, `%date`, `%time`, `%h1`, `%h2` y otros.

Consulte [Encabezados y pies de página](Exporting.html#headers-and-footers) en [Exportación](Exporting.html) para la referencia de marcadores y ejemplos. Consulte [Formatos de fecha y hora](Exporting.html#dateandtimeformats) para los códigos de `%date` y `%time`.

Fuente:
: Fuente de los encabezados y pies de página.

Header/footer font size
: Tamaño en puntos del texto de encabezado y pie.

Encabezado izquierdo
: Texto o marcadores del lado izquierdo del encabezado. **Encabezado central** y **Encabezado derecho** fijan los otros campos del encabezado. **Pie de página izquierdo**, **Pie de página central** y **Pie de página derecho** fijan los campos del pie.

Formato de fecha
: Cadena de formato estilo strftime para `%date` en encabezados y pies. El valor predeterminado es `%m-%d-%Y`. Consulte [Formatos de fecha y hora](Exporting.html#dateandtimeformats).

Formato de hora
: Cadena de formato estilo strftime para `%time` en encabezados y pies. El valor predeterminado es `%I:%M %p`. Consulte [Formatos de fecha y hora](Exporting.html#dateandtimeformats).

Header on first page
: Si está desmarcado, la primera página no imprime encabezado.

Footer on first page
: Si está desmarcado, la primera página no imprime pie de página.

Desplazamiento de numeración de páginas:
: Ajusta el número con el que empieza la numeración. Por ejemplo, si el índice está en la primera página y quiere que la numeración empiece en la segunda, ponga el desplazamiento en -1. La página 2 pasa a ser la página 1 y el total de páginas se ajusta.

Border below header
: Imprime una línea horizontal debajo del encabezado.

Border above footer
: Imprime una línea horizontal encima del pie de página.

Logo:
: Ruta de la imagen usada para `%logo` en un encabezado o pie.

**Restaurar formatos predeterminados** está en la ventana de exportación PDF, en Encabezados y pies de página. Restablece las cadenas de fecha y hora a `%m-%d-%Y` y `%I:%M %p`.

### Saltos de página: [page-breaks]

Reemplazar reglas horizontales con saltos de página
: Convierte las reglas horizontales del documento en saltos de página. También fuerza las notas a una página nueva.

Antes de las notas a pie de página
: Coloque las notas a pie de página, si las hay, en su propia página al final del documento impreso. No está disponible mientras **Notas a pie de página al final de la página** está activada.

Antes de las citas
: Empieza la lista de referencias en una página nueva. Un título justo encima se queda con la lista.

Antes de los H1
: Usa los encabezados de nivel 1 como divisores de sección, empezándolos siempre en una página nueva.

Antes de los H2
: Usa los encabezados de nivel 2 como divisores de sección, empezándolos siempre en una página nueva.

Excluir el primer H1
: Ignore el primer título de nivel uno del documento cuando utilice H1 como saltos de página. Esta casilla aparece cuando **Antes de los H1** está activado.

Show page breaks in preview
: Muestra una línea discontinua clara donde se insertan saltos con la sintaxis &lt;!\--BREAK\--&gt; o al marcar las opciones de salto automático en los ajustes de Exportación.
