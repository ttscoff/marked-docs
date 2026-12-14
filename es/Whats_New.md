<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Marked 3 es una aplicación distinta de Marked 2. Usted sigue escribiendo en otro sitio, y Marked sigue mostrando el documento al guardarlo. Lo que cambió es hasta dónde puede llevar la vista previa un texto: una lectura larga, un libro, un guion leído en voz alta o un archivo de Word.

Esta es la lista corta. El [registro de cambios completo](changelog.html) tiene cada versión desde la 3.0.

## Leer [read-it]

El [Modo libro](Book_Mode.html) dispone la vista previa como un libro que se puede pasar, con una portada, un índice y un lugar recordado. Usa la misma paginación que un PDF paginado, así que la vista previa coincide con la exportación.

El [Modo de lectura](Reading_Mode.html) es para un documento largo. Recuerda el lugar, enfoca el bloque actual y guarda resaltados que se pueden comentar y exportar.

El [Teleprónter](Teleprompter.html) es para leer en voz alta. Cambia a un tema de letra grande y una barra de control, con reproducción, pausa y rebobinado. [Seguir la voz](Teleprompter.html#follow-voice) se desplaza mientras usted habla, y la [Grabación](Teleprompter.html#recording) guarda la toma como M4A.

[Deck](Deck.html) presenta la vista previa como diapositivas, con notas del orador, construcciones de listas, transiciones, seis estilos y Presentar en una segunda pantalla. Una vista general de diapositivas, agrupada por tus encabezados `#`, te permite saltar a cualquier punto. Desplazar para editar puede seguir tus cambios a lo largo de la presentación.

## Entregar [hand-it-off]

La compatibilidad con [Word](Working_With_DOCX.html) se reescribió. Abra un DOCX y Marked lo convierte en Markdown limpio, con el control de cambios como CriticMarkup. La exportación escribe un DOCX con estilos de Word reales, encabezados y pies de página.

Marked compila los proyectos de [Scrivener 3](Scrivener_Support.html) y actualiza la vista previa al guardar. Hace ese trabajo por sí mismo, sin los scripts externos de los que dependía Marked 2.

[CriticMarkup](CriticMarkup.html) se reescribió del mismo modo. La vista previa puede mostrar el marcado, el original y el texto editado, y el procesamiento ya no depende de scripts externos.

## Poner en uso [put-it-to-work]

Las [reglas personalizadas](Custom_Processor.html) ejecutan un procesador, un comando de shell o una transformación de texto cuando un archivo coincide con un nombre, una ruta o algo del texto.

[Revisar una carpeta](Folder_Watching.html#review-a-folder) recorre los archivos de una carpeta en orden, con una barra lateral y el progreso en el título de la ventana, y marca cada uno a medida que usted lee.

[Preguntar sobre el documento](AI_Ask_About_Document.html) resume un documento y responde preguntas sobre él con Apple Intelligence, en su Mac.

La [exportación EPUB](EPUB_Export.html#designing-a-cover) puede diseñar una portada a partir de un color, un degradado, un logotipo o una imagen completa, con cualquier tipo de letra instalado en el Mac.
