<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Coloque una **carpeta** de notas de texto sin formato en Marcado. Marked abre una ventana de vista previa que siempre rastrea el archivo elegible **editado más recientemente** dentro de esa carpeta (.md, .txt, .markdown, etc., que coincida con los filtros de tipo de archivo de Marked).

Las actualizaciones se ejecutan cada vez que se guarda un archivo observado: si el archivo más nuevo coincide con el anterior, Marcado se desplaza hacia la región de edición detectada; cuando cambia de documento, toda la vista previa cambia al archivo activo.

## Funciona bien con nvUltra, nvALT y herramientas similares [works-well-with-nvultra-nvalt-and-similar-tools]

Las aplicaciones de Notebook que dejan archivos individuales en el disco (las clásicas **nvALT**, **nvUltra**, bibliotecas de estilo **Notational Velocity**, carpetas Git sincronizadas, carpetas temporales de Dropbox, etc.) se combinan naturalmente con la observación de carpetas: escribes en una ventana y mantienes Marcado fijado junto a ella sin volver a abrir manualmente las vistas previas.

**nvUltra** también ofrece **[Vista previa de archivo(s) en Marked](nvUltra.html)** en su menú contextual cuando quiere abrir notas concretas en Marked directamente, y **[Enable Marked Streaming Preview](nvUltra.html#streaming-preview)** en el menú Vista para una vista previa en vivo mientras escribe. **nvALT** transmite automáticamente mientras está abierto; consulte [nvALT](nvALT.html).

Marked también expone el mismo comportamiento del observador en otros nombres de menú cuando consolidas muchos capítulos pequeños en lo que parece una experiencia de lectura; consulte también [Documentos de archivos múltiples](Multi-File_Documents.html) para manuscritos que combinan intencionalmente múltiples fuentes de Markdown.

## Revisar una carpeta [review-a-folder]

Cuando necesite leer un lote de archivos en orden, como un conjunto de prompts generados o borradores de capítulos, active el modo de revisión de la carpeta. En una ventana de carpeta, elija **Historia > Revisar esta carpeta**. Si está viendo un solo archivo, el mismo comando abre su carpeta en modo de revisión.

![Barra lateral de revisión y progreso][folder-review]

En el modo de revisión:

- Marked abre el primer archivo que aún no ha revisado, en el orden de nombres del Finder (`file2.md` va antes de `file10.md`).
- **Historia > Marcar como revisado y siguiente** (⌃⌘↩) marca el archivo actual y abre el siguiente sin revisar.
- El título de la ventana y la barra lateral de revisión muestran el progreso, por ejemplo «42 / 118».
- Haga clic en un archivo de la barra lateral para abrirlo, o en su casilla para marcarlo como revisado o sin revisar. Un guion en la casilla significa que el archivo cambió después de revisarlo, así que vuelve a contar como sin revisar.
- El menú emergente de la barra lateral muestra todos los archivos, solo los sin revisar o solo los revisados. **Historia > Mostrar barra lateral de revisión** oculta o muestra la barra lateral.
- Guardar otros archivos de la carpeta actualiza el recuento sin apartarle del archivo que está leyendo.

Marked recuerda el progreso de cada carpeta, y una carpeta que estaba revisando se vuelve a abrir en modo de revisión. El modo de revisión lista solo los archivos que están directamente en la carpeta, no los de las subcarpetas. Además de los archivos Markdown y de texto, incluye documentos de Word (`.docx`), OPML, Bike (`.bike` y `.biked`), esquemas de Tree Outliner y paquetes TextBundle. Se excluyen las imágenes, los PDF, HTML y los demás archivos. Elija de nuevo **Revisar esta carpeta** para desactivar el modo; el progreso se conserva.

También puede activar la revisión haciendo clic con el botón derecho en la vista previa (fuera de un enlace o imagen) y eligiendo **Revisar esta carpeta**.

[folder-review]: images/Folder_Review.jpg @2x width=512px height=415px class=center