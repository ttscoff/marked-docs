<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Opciones en el {% prefspane Processor %}:

![Configuración: Procesador][1]

[1]: images/screenshots/preferences-Processor.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Procese Markdown con [process-markdown-with]

Procese Markdown con
: El procesador CommonMark es el preferido por los usuarios de GitHub, MultiMarkdown es ideal para escritores y Discount y Kramdown tienen propósitos especializados. **Apex (beta)** cubre las funciones para las que la gente suele elegir CommonMark, GitHub Flavored Markdown, MultiMarkdown o Kramdown. Consulte [Apex (beta)](Apex.html). Marked compensa algunas diferencias entre la sintaxis. Consulte __Ayuda->Referencia de Markdown__ para obtener información adicional.

Opciones de Apex
: Cuando **Apex (beta)** es el procesador predeterminado, haga clic en **Configurar Apex** para establecer la sintaxis, los archivos de citas y las opciones de índice. Consulte [Configuración de Apex](Apex_Configuration.html).

Custom Reglas
: Haga clic en el botón Custom Reglas para abrir el Editor de reglas, donde puede especificar diferentes procesadores y transformaciones de documentos para ejecutar según criterios coincidentes. Consulte [Procesador personalizado](Custom_Processor.html) para obtener más detalles.

Acceso completo al disco
: Haga clic en **Conceder** para otorgar permiso a Marked para leer archivos fuera de su zona de pruebas cuando utilice procesadores personalizados u otras funciones que necesiten un acceso más amplio a los archivos.

Para explorar las diferencias entre los procesadores, consulte [Markdown Dingus](Markdown_Dingus.html).

### HTML [html]

Generar identificaciones en titulares
: genera ID de encabezado según el contenido de la etiqueta h1-h6.

Utilice ID de notas al pie aleatorias
: genere ID de notas al pie aleatorias para evitar conflictos cuando se muestran varios documentos en una página.

Proceso Markdown dentro de HTML
: De forma predeterminada, Markdown dentro de las etiquetas HTML generalmente se ignora. Esta opción obliga a Marked a continuar procesando dentro de los elementos del bloque. Tenga en cuenta que algunas marcas pueden causar problemas.

### Representación [rendering]

Conservar saltos de línea en los párrafos
: Respete los saltos de línea en el texto del párrafo, reemplazándolos con saltos duros en lugar de concatenar con la línea anterior.

Representar casillas de verificación GitHub
: Renderice `- [ ]` y `- [x]` para crear casillas de verificación en listas. Las casillas de verificación se muestran para vista previa pero no funcionan dentro de Marcado.

Representar GitHub :emoji:
: Representa los códigos cortos `:name:` como emoji estilo GitHub en la vista previa.

\#Texto es etiqueta
: permite que los hashtags (`#` seguidos inmediatamente por texto sin espacios) se interpreten como etiquetas, no como titulares. Esta funcionalidad es predeterminada para los usuarios de Bear.

Etiquetas de estilo
: Cuando **#Texto es etiqueta** está habilitado, muestra las etiquetas reconocidas con un estilo de cápsula. Las etiquetas se pueden mostrar u ocultar desde {% appmenu {{gear}}, Proofing, Show Comments %}.

![#Texto con etiqueta habilitada][textistag]

[textistag]: images/textistag.jpg @2x width=896px height=274px class=center

Renderizar ==resaltar== y ~~eliminar~~
: Si esta opción está habilitada, el texto `==highlight==` se representará como una etiqueta HTML `<mark>`, que aparecerá resaltada en amarillo a menos que un Estilo la modifique de otra manera. Además, la sintaxis `~~delete~~` se representará con una etiqueta `<del>`.

Representar como CriticMarkup
: Si esta opción está habilitada, entonces la sintaxis `==highlight==` y `~~delete~~` se convertirá a CriticMarkup, que luego se podrá mostrar en las vistas original, de marcado y editada. Disponible cuando **Renderizar ==resaltar== y ~~eliminar~~** está activado.

Representar ~texto~ como guión bajo
: Si esta opción está habilitada, `~text~` rodeado de tildes simples se mostrará subrayado. Esto entra en conflicto con la sintaxis de MultiMarkdown para el subíndice y está deshabilitado de forma predeterminada.

Tratar +++ como saltos de página
: Cuando está activado, una línea de tres o más caracteres `+` se trata como un salto de página (igual que `<!--BREAK-->`). Compatible con iA Writer. Desactivado de forma predeterminada.

Convertir // líneas en comentarios
: Cuando está habilitado, las líneas que comienzan con `//` se convierten en comentarios CriticMarkup. Compatible con iA Writer. Desactivado de forma predeterminada.

Eliminar anotaciones de iA Writer
: Si está activado, Marked quita el bloque de anotaciones de iA Writer al final del archivo antes de la vista previa. Ese bloque es una línea `Annotations:` con un hash SHA-256, y luego líneas de rangos `@nombre` y `&nombre`, a menudo con un `---` solo justo encima. Desactivado de forma predeterminada. Si después de la línea `Annotations:` hay prosa normal, el archivo no se modifica.

Compatibilidad con iA Writer
: Cuando está activado, Marked admite los bloques de contenido de iA Writer. Una línea que empieza por `/` seguido de una ruta de archivo (se permiten hasta tres espacios al inicio) incluye ese archivo: los archivos de texto y Markdown se insertan, los de código se convierten en bloques de código y las imágenes se muestran. Un título opcional puede seguir a la ruta entre comillas o paréntesis. Una línea que contiene solo la URL de una imagen muestra la imagen. Las líneas dentro de bloques de código delimitados y bloques `<pre>` no se convierten nunca. Desactive la opción si las líneas que empiezan por una ruta se sustituyen cuando no deberían. Activado de forma predeterminada.
