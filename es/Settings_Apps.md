<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Opciones en el {% prefspane Apps %}:

(Consulte [Soporte adicional para aplicaciones](Additional_Application_Support.html))

![Configuración: Aplicaciones][1]

[1]: images/screenshots/preferences-Apps.jpg @2x width=689px height=1031px class=preferencepane-scroll

### External Editors [external-editors]

Editor de texto
: seleccione un editor de texto para recibir el documento actual cuando escriba {% kbd cmd E %}.

Los enlaces a archivos de texto deben abrirse en
: determina el comportamiento de Marked cuando se hace clic en un enlace en una ventana de vista previa que conduce a un archivo de texto local.

Editar nuevos archivos automáticamente
: Al utilizar el comando "Nuevo archivo", esta opción abrirá automáticamente el archivo creado en el editor externo elegido.

Editor de imágenes
: Seleccione una aplicación para abrir cuando se haga clic derecho en una imagen local y se seleccione "Editar imagen".

Editor de anotaciones/marcas de imágenes
: Seleccione una aplicación para abrir cuando se haga clic derecho en una imagen local y se seleccione "Anotar imagen".

Si no se elige ningún editor, Marked presenta un menú de aplicaciones instaladas cuando edita o anota. El menú incluye herramientas comunes de Markdown, imágenes y anotaciones que se encuentran en su Mac, una opción **Otro...** para elegir cualquier aplicación de `/Applications` y **Usar siempre esta aplicación** (habilitada de forma predeterminada) para guardar su elección como predeterminada. Utilice el botón de borrar (círculo con una X) al lado de cada control Elija la aplicación en {% prefspane Apps %} para eliminar una selección y volver al selector.

### Configuraciones específicas de la aplicación [application-specific-settings]

Mostrar comentarios y anotaciones de forma predeterminada
: Si está marcada, las anotaciones realizadas en documentos de Scrivener, Fountain, Word y CriticMarkup aparecerán resaltadas en la vista previa. Desmarque para ocultar completamente. También se pueden alternar mientras se lee un documento desde el menú {% appmenu Gear, Proofing ({{ctrl}}{{cmd}}C)%}.
: Cuando los comentarios están habilitados, los comentarios y las notas al pie aparecerán en una barra lateral. Al pasar el cursor sobre un comentario, se indicará dónde aparece en el documento.

#### Hookmark [hookmark]

Resolver URL hook:// en imágenes/enlaces
: Marked puede leer las URL creadas por Hookmark y resolverlas en su ruta en el disco.

#### Leanpub/GitBook [leanpubgitbook]

Habilitar el soporte Leanpub
: Interprete los archivos denominados `Book.txt` como archivos de índice y maneje la sintaxis especial de Leanpub.

Habilitar la compatibilidad con GitBook
: Interprete los archivos denominados `SUMMARY.md` como archivos de índice para la documentación de GitBook.

#### DocC [docc]

[(Información sobre soporte DocC)](DocC_Support.html)

Resolver referencias de imágenes DocC
: Dentro de un catálogo de documentación `.docc`, resuelva referencias `![](ImageName)` sin extensión a imágenes en la carpeta del catálogo `Resources`, incluidas las variantes `~dark` y `@2x`.

Resolver variantes de imagen oscura y @2x
: Para imágenes locales con una extensión de archivo (`images/icon.png`), detecta archivos complementarios `~dark` y `@2x` en la misma carpeta y emite un marcado `<picture>` responsivo. Funciona en cualquier documento Markdown o HTML, no solo en catálogos DocC. Consulte [Variantes de imagen](Image_Variants.html).

#### MarsEdit [marsedit]

Incluir el título de la publicación como título H1
: utilice el título de la publicación seleccionada como encabezado de Markdown.

Mostrar metadatos como tabla
: Cuando está habilitado, los metadatos como categorías y títulos se mostrarán como una tabla Markdown en la vista previa.

#### Carpetas [folders]

Solo obtenga una vista previa de estas extensiones
: Al abrir una carpeta, Marked buscará el documento modificado más recientemente, y de forma predeterminada utilizará extensiones como `md`, `mmd` y `html`.

Folder preview extensions
: Las extensiones que Marked busca al abrir una carpeta. Disponible cuando **Solo obtenga una vista previa de estas extensiones** está activado. La lista aquí anula la predeterminada.

#### Scrivener [scrivener]

[(Información sobre soporte de Scrivener)](Scrivener_Support.html)

Incluir títulos de documentos como titulares
: analiza el título de las páginas y las páginas anidadas para crear encabezados jerárquicos de Markdown.

Add compile metadata when missing
: Cuando un proyecto de Scrivener no tiene ningún documento `metadata` o un encabezado MultiMarkdown existente, anteponga Título y Autor desde la configuración de compilación del proyecto (`Settings/compile.xml`).

Abra archivos .scriv en Scrivener cuando se abran en Marked
: Cuando se abre un documento de Scrivener en Marked, también se abre automáticamente en Scrivener.

Asumir formato Markdown
: Trate los documentos de carpeta como Markdown escritos en Scrivener (listas escritas, tablas, vallas, líneas en blanco entre párrafos) en lugar de Scrivener estructura de texto enriquecido únicamente.

Tratar los retornos de Scrivener como
: Cómo interpretar el retorno en Scrivener al convertir a Markdown. **Automático** sigue **Asumir formato Markdown**: saltos de línea suaves cuando se asume Markdown, saltos de párrafo cuando no. **Saltos de línea suaves (unir líneas)** fusionan retornos consecutivos en saltos suaves dentro de un párrafo (una línea en blanco comienza un nuevo párrafo; sujeto a **Conservar saltos de línea en los párrafos**). **Saltos de párrafo (mantener separados)** mantienen cada retorno como un párrafo Markdown. Las tablas con barras verticales y los bloques de código delimitados no se ven afectados.

#### Word [word]

[(Información sobre Microsoft Word)](Microsoft_Word.html)

Convert change tracking ↔ CriticMarkup
: Si está habilitado, el seguimiento de cambios en documentos de Word se convertirá a CriticMarkup cuando se importen, y CriticMarkup se convertirá a seguimiento de cambios de Word al exportar archivos DOCX.

Custom Word Styles folder
: Haga clic en **Open Custom Word Styles Folder…** para abrir la carpeta donde Marked busca estilos personalizados de exportación DOCX (`~/Library/Application Support/Marked/Custom Word Styles/` en las compilaciones Direct y Setapp). En la compilación de Mac App Store, Marked puede pedir acceso primero y luego recuerda esa carpeta. Consulte [Trabajar con DOCX](Working_With_DOCX.html#adding-custom-export-styles).

#### Tree Outliner [tree-outliner]

[(Información sobre Tree Outliner)](Tree_Outliner.html)

Encabezados hasta el nivel
: El título del documento es el título 1. Los niveles del esquema siguen como títulos hasta este nivel, y los nodos más profundos pasan a ser listas anidadas. Las notas pasan a ser párrafos. Se usa cuando **esquemas de Tree Outliner** está desactivado en **Insertar como mapas mentales de sirena**.

#### Mapas mentales y esquemas [MindMapsOutlines]

Insertar como mapas mentales de sirena
: Cada casilla controla un formato incluido. Cuando está **activado**, el archivo incluido se convierte en un diagrama de mapa mental de Sirena (diseño de árbol ordenado). Cuando está **desactivado**, Marked usa la alternativa para ese formato.
: **Mind maps (iThoughts)** — iThoughts X (.itmz), MindManager (.mmap), FreeMind (.mm). Si está activado: mapa mental de sirena. Si está desactivado: iThoughts incorpora su imagen de vista previa; MindManager y FreeMind se convierten en listas Markdown anidadas.
: **Archivos de FerventMind** (.fvmd). Si está activado: mapa mental Mermaid. Si está desactivado: el `preview.png` del mapa. Consulte [FerventMind](FerventMind.html).
: **OPML archivos** (.opml). Si está activado: mapa mental de sirena. Si está desactivado: lista Markdown anidada.
: **Esquemas de OmniOutliner** (.ooutline). Si está activado: mapa mental de sirena. Si está desactivado: lista Markdown anidada (o lista de verificación cuando corresponda).
: **contornos de bicicletas**. Si está activado: mapa mental Mermaid. Si está desactivado: lista Markdown anidada. Consulte [Bike](Bike.html).
: **esquemas de Tree Outliner** (.treeoutline). Si está activado: mapa mental Mermaid. Si está desactivado: títulos y listas Markdown. Consulte [Tree Outliner](Tree_Outliner.html).

#### Markdownifier [markdownifier]

Utilice enlaces en línea
: Los documentos de Markdown creados por Markdownifier utilizarán enlaces en línea en lugar de enlaces de referencia.
