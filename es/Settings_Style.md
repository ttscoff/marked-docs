Opciones en {% prefspane Style %}:

![Ajustes: Estilo][1]

[1]: images/screenshots/preferences-Style.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Estilos [styles]

Estilo predeterminado
: El estilo seleccionado aquí se cargará para todas las ventanas nuevas, a menos que se [indique un estilo específico del documento en los metadatos](Per-Document_Settings.html) (por ejemplo, "Marked Style: Grump").

Default preview font size (px)
: Si está en blanco, se usa el tamaño del propio estilo. Un número positivo establece el tamaño de fuente raíz de la vista previa en píxeles CSS. Las imágenes conservan el mismo tamaño. La exportación y la impresión no usan este tamaño.

Administrar estilos
: Abre la ventana del [Gestor de estilos](Style_Manager.html). Añade archivos CSS desde tu disco para que aparezcan en los menús del selector de estilos. Usa el botón `Add New Style` o arrastra archivos CSS a esta ventana. Arrastra para reordenar y usa las casillas para activar o desactivar los estilos.

Más temas
: Abre la galería de estilos en línea para explorar e instalar estilos adicionales.

Seguimiento de cambios CSS
: Cuando está activado, Marked vigilará el estilo actual en busca de cambios en el disco, lo que facilita la edición de estilos personalizados y el desarrollo web.

CSS adicional
: El CSS añadido aquí se agrega después de la hoja de estilos normal de cada estilo. Es una superposición parcial, no un sustituto completo del estilo.
: Marked reescribe los selectores en este campo (por ejemplo, las reglas de impresión deben usar `body.mkprinting #wrapper …`). No hay ninguna comprobación de tamaño o validez; consulta [Crear CSS personalizado](Writing_Custom_CSS.html#additional-css-settings).
: Esto se aplica a todos los documentos y todos los estilos, incluida la exportación a HTML cuando se incluyen los estilos. Si quieres aplicar CSS personalizado a documentos según ciertas condiciones, usa Custom Reglas en {% prefspane Processor %}.

### Math and Code [math-and-code]

Resaltado de sintaxis
: Activa el [resaltado de sintaxis](Syntax_Highlighting.html) de highlight.js para los bloques de código.

Syntax theme
: El tema usado para los bloques de código con resaltado de sintaxis. Disponible cuando **Resaltado de sintaxis** está activado.

Sólo si se especifica el idioma
: El resaltado de sintaxis solo se aplicará a los bloques de código delimitados con un idioma especificado.

Mostrar números de línea en bloques de código
: Cuando el resaltado de sintaxis está activado, muestra los números de línea en los bloques resaltados (con anulaciones por bloque `linenums` / `nolinenums`).

MathJax
: Carga [MathJax](MathJax.html) para mostrar ecuaciones MathML.

MathJax source
: Elige **Local** (incluido) o **CDN**. Disponible cuando **MathJax** está activado.

KaTeX
: Carga [KaTeX](MathJax.html#katex) como alternativa a MathJax. Solo se puede seleccionar uno de los dos.

Number equations
: Cuando corresponda, Marked añadirá números de figura a las ecuaciones renderizadas.

Ecuaciones numéricas en
: Elige **Left** o **Right** para la numeración. Disponible cuando **Number equations** está activado.

Sólo AMS
: Si usas MathJax, numera solo las ecuaciones AMS. Disponible cuando **Number equations** está activado.

Advanced MathJax configuration (JSON)
: Haz clic en **Configuración avanzada** para abrir una hoja de configuración personalizada de MathJax. Consulta [MathJax](MathJax.html).

Diagramas de panorámica y zoom
: Cuando hay diagramas de Mermaid presentes, activa el zoom con {% kbd cmd %}-desplazamiento y desplázate haciendo clic y arrastrando.

Renderizar SVG en bloques de código
: Dibuja los bloques ```svg como imágenes. Desactívalo para mostrar el código SVG.

### Diseño y tipografía [layout-and-typography]

Diseñe bloques textuales (código) como poesía
: Si está activado, el código con sangría de tabulación, en bloques delimitados o incluido se muestra como poesía en lugar de como bloque de código (sin resaltado de sintaxis, y con un estilo especial según el tema).

Permitir que los temas ajusten texto dentro de bloques de código
: Si está activado, los estilos pueden hacer que el texto se ajuste dentro de los bloques `pre>code`. Si está desactivado, el desbordamiento horizontal siempre se desplazará.

Siempre envuelve el código
: Fuerza el ajuste de línea en los bloques de código independientemente de la configuración del estilo (anula el comportamiento de ajuste del estilo).

Detectar y aplicar estilo a texto RTL
: Detecta el idioma de cada elemento del documento y le aplica el estilo de derecha a izquierda correspondiente.

Habilite el esquema para extensiones
: Activa automáticamente el modo Esquema para archivos con las extensiones indicadas.

Utilice el estilo APA
: Usa esquemas con estilo APA en lugar del formato decimal predeterminado.

Rodear los marcadores de notas al pie con corchetes
: Si está activado, usa el formato predeterminado de MultiMarkdown para los marcadores de notas al pie ([1]). Desactívalo para eliminar los corchetes.

Genere comillas y puntuación tipográficamente correctas
: Usa SmartyPants para comillas tipográficas, conversión de puntos suspensivos y otras funciones tipográficas (MultiMarkdown).

Prevenir viudas en titulares y párrafos
: Fuerza un espacio irrompible entre las dos últimas palabras de titulares y párrafos para evitar que una sola palabra pase a una nueva línea.

Separación automática de guiones en párrafos
: Permite que las palabras se dividan automáticamente con guiones.

Limite el ancho del texto en Vista previa a
: Establece un ancho máximo para el cuerpo de la vista previa.

Maximum text width (pixels)
: El ancho del cuerpo de la vista previa, en píxeles, cuando **Limite el ancho del texto en Vista previa a** está activado.
