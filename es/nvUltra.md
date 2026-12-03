<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

[nvUltra][nvu] indexa cuadernos de texto sin formato en el disco y puede entregar las notas seleccionadas a Marked con un acceso directo integrado.

## Vista previa de archivo(s) en marcado [preview-files-in-marked]

En el **Navegador de carpetas** de nvUltra (o dondequiera que busque notas), haga clic con la tecla Control y haga clic en los archivos para abrir el menú contextual y elija **Vista previa de archivos en Marcados**.

![][nvultramenu]

Marked abre vistas previas normales respaldadas por archivos para que MultiMarkdown se procese con estilos, marcadores, alternancia de minimapas y opciones de exportación de Marked. Utilízalo cuando quieras saltar directamente desde nvUltra sin arrastrar archivos al Dock.

## Vista previa en streaming [streaming-preview]

nvUltra también puede enviar a Marked la nota que está editando, mientras escribe.

1. En nvUltra, elija **Enable Marked Streaming&nbsp;Preview** en el menú **Vista**.
2. En Marked, elija {% appmenu Archivo, Nuevo, Vista previa de corrido %}.

![Activar la vista previa en streaming de Marked en el menú Vista de nvUltra][nvultrastream]

La vista previa se actualiza mientras edita la nota actual.

## Alternativa: observación de carpetas [alternative-folder-watching]

¿Necesitas que Marked siga **cualquier nota que hayas tocado más recientemente** en una carpeta completa? En su lugar, suelte esa carpeta del cuaderno en Marcado; consulte **[Visualización de carpetas](Folder_Watching.html)** para ver el estilo nvALT, desplazarse a las ediciones y en qué se diferencia ese flujo de trabajo de abrir archivos explícitos.


[nvultramenu]: images/nvUltra_preview_in_marked_menu.png width=854px height=264px class=center

[nvultrastream]: images/nvUltra_enable_marked_streaming_preview.jpg @2x width=455px height=205px class=center

[nvu]: https://nvultra.com/