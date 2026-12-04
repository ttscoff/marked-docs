# <%= @title %>

Arrastre un proyecto de Finis a Marked para previsualizar el libro compilado. Un proyecto de Finis es un paquete `.finis`. Cada capítulo es un archivo Markdown, y `.finis/project.json` guarda el orden de lectura y las reglas de compilación.

## Abrir un proyecto [opening-a-project]

Abra el propio paquete `.finis`. Marked compila el libro y lo muestra en una sola vista previa. El título de la ventana es el título del proyecto, o el nombre del paquete si el proyecto no tiene título.

Pulse **⌘E** para abrir el proyecto en Finis.

Guardar `project.json` o un capítulo que forme parte del libro actualiza la vista previa.

## Lo que Marked deja fuera [what-marked-leaves-out]

Marked sigue las reglas de compilación que Finis usa para el libro:

- Los documentos y las carpetas que no están incluidos se omiten. Dejar fuera una carpeta también omite todo lo que hay dentro.
- Las notas y los documentos guía se omiten.
- Los estados de la lista de exclusión del proyecto se omiten.
- Los elementos de la papelera de Finis se omiten.

Marked no ofrece un panel para elegir capítulos a mano, y no aplica el tamaño de página, la portada ni los ajustes de medios de Finis. La vista previa es el Markdown compilado.

## Partes y capítulos [parts-and-chapters]

Cuando el proyecto compila las carpetas como partes, cada carpeta de primer nivel es una parte. Su título es de nivel 1, y cada documento dentro de ella empieza en una página nueva.

Cuando el proyecto compila las carpetas como capítulos, cada carpeta de primer nivel es un capítulo. Los documentos dentro de ella son escenas y se quedan en la misma página.

Si el proyecto no define un modo de carpetas, Marked usa partes cuando una carpeta de primer nivel contiene otra carpeta que a su vez contiene documentos incluidos. En caso contrario usa capítulos. Un libro hecho solo de documentos, sin carpetas, no tiene títulos de parte ni de capítulo, ni saltos de página entre esos documentos.

## Saltos de página [page-breaks]

Un documento configurado en su propia página empieza y termina con un salto de página. Marked quita el primer título Markdown de ese documento para que no se repita bajo el título generado. Los títulos setext se dejan como están.

Los saltos de página contiguos se reducen a uno.

## Títulos [headings]

Los títulos de carpeta usan el nombre de la carpeta, o el texto de título que el proyecto define para esa carpeta. El nivel empieza en 1 y aumenta en uno por cada carpeta anidada, y se detiene en el nivel 6. Si el proyecto pide un aviso cuando un título es más profundo que el nivel 6, la vista previa sigue usando el nivel 6 y muestra una nota de una línea.

Un documento recibe un título generado solo cuando el proyecto pide títulos de documento, o cuando ese documento pide un título y el proyecto no desactiva los títulos de documento. Marked quita un `.md` final solo cuando usa el nombre del archivo como título. Si el archivo ya empieza con el mismo título, Marked no lo añade otra vez.

La numeración se aplica solo a los títulos que inserta Marked. El estilo sigue el ajuste de numeración del proyecto: ninguna, arábiga, romana o en palabras. Las etiquetas siguen el idioma del proyecto para inglés, italiano, francés, alemán, español y portugués. Los demás idiomas usan etiquetas en inglés y números arábigos.

## Portadilla [front-matter]

Cuando el proyecto incluye una portadilla, Marked añade un bloque MultiMarkdown con el título, el subtítulo, el autor y el idioma que tengan valor. Si el primer documento incluido ya empieza con metadatos YAML o MultiMarkdown, Marked deja ese bloque como está y no añade otro.

## Imágenes [images]

Las rutas relativas de imágenes y enlaces se reescriben desde la carpeta del capítulo al paquete del proyecto, así que las imágenes guardadas en el proyecto siguen apareciendo en la vista previa unida. Las direcciones web, los enlaces de correo y los enlaces que empiezan por `#` no cambian. Una ruta que saldría del paquete no cambia.
