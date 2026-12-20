<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Opciones en el {% prefspane General %}:

![Configuración: General][1]

[1]: images/screenshots/preferences-General.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Barra de estado [status-bar]

Mostrar selector de estilo
: muestra el selector de estilo en la barra inferior de la ventana de vista previa.

Mostrar recuento de palabras
: muestra el recuento de palabras (y el botón de estadísticas) en la barra inferior de la ventana de vista previa.

Mostrar el recuento de caracteres en su lugar
: El contador de la barra de estado muestra caracteres en lugar de palabras. Esta opción está disponible cuando **Mostrar recuento de palabras** está activado.

El recuento de palabras excluye
: Los cálculos de recuento de palabras pueden ignorar cualquier combinación de:

- **Notas al pie/citas**
- **Citas en bloque**
- **Bloques de código sangrados** (los bloques de código delimitados siempre se excluyen)
- **Títulos de imagen**

### Atajos [shortcuts]

Haga clic en el campo de acceso directo para registrar una combinación de teclas de acceso rápido que desencadena un evento:

Activar Marked
: Cambie a Marcado cuando se presione esta tecla de acceso rápido en cualquier aplicación.

Levante la primera ventana
: eleva la ventana de vista previa marcada más frontal (la última activa) al primer plano sin salir de la aplicación actual.

Abrir paleta de acciones
: Abra la paleta de comandos [Acciones rápidas](Quick_Actions.html) mientras Marcado está activo. Este atajo se aplica a {% appmenu File, Quick Actions… %} y funciona solo dentro de Marked (no desde otras aplicaciones).

Restablecer alertas
: restaure cualquier cuadro de diálogo de alerta que haya descartado anteriormente para que pueda aparecer nuevamente.

### Ventana [window]

Restaurar documentos abiertos al iniciar Marked
: Cuando está habilitado, Marked vuelve a abrir los documentos que estaban abiertos la última vez que salió. Desactive esto para comenzar sin ventanas. Esta configuración es específica de Marked e independiente de la opción Dock **Cerrar ventanas al salir de una aplicación**.

Volver a centrarse en la aplicación anterior
: Cuando está habilitado, si una acción de aumento/activación de actualización hace que Marcado tome el foco en primer plano, el foco del teclado vuelve a la aplicación que estaba en primer plano antes de la actualización (como su editor de texto). Cuando está deshabilitado, Marked nunca realiza esta transferencia de enfoque. Si Marcado no pasa a estar al frente, esta opción no tiene ningún efecto.

Traer el documento actualizado al frente
: Cuando se actualiza una vista previa, seleccione su pestaña u ordene su ventana al frente **dentro de Solo marcado**. Si otra aplicación está en primer plano (por ejemplo, su editor de texto), Marked permanece en segundo plano: se selecciona la pestaña correcta para que esté lista cuando vuelva a Marked. Para mostrar la vista previa sobre todas las aplicaciones sin activar Marcado, use **Abrir ventana al actualizar** en su lugar.

Abrir ventana al actualizar
: Cuando se detecta un cambio en un archivo observado, la ventana de vista previa de ese documento se elevará sobre otras ventanas en su escritorio sin activar Marcado.

Translúcido en el fondo
: desvanece la ventana cuando no está enfocada. Utilice el control deslizante **Window opacity** para establecer la opacidad.

Deshabilite las funciones que consumen mucha memoria en documentos grandes
: deshabilite algunas funciones que requieren un uso intensivo del procesador, como titulares plegables, cuando los documentos superen los 100 000.

Nuevos documentos abiertos en
: Elija **Separate windows**, **Follow system** (la configuración de pestañas de macOS) o **Tab in current window**. Cuando use pestañas, navegue con {% kbd cmd shift [/] %} y el [Panel de apertura rápida](Quick_Open.html).

Usar ⌘1–⌘9 para seleccionar estilos
: Marcado de forma predeterminada, de modo que {% kbd cmd 1 %} a {% kbd cmd 9 %} seleccionan estilos. Desmárquela para usar {% kbd cmd 1 %} a {% kbd cmd 8 %} para cambiar a esa pestaña (y {% kbd cmd 9 %} para la última pestaña). Los atajos de estilo empiezan entonces en {% kbd opt cmd 1 %}. Consulte [Usar ⌘1–⌘9 para las pestañas](Style_Manager.html#cmd-number-tabs).

Archivos abiertos desde el Finder
: Elija qué ocurre al abrir un solo archivo Markdown desde el Finder, el Dock o Abrir con. **Seguir «Nuevos documentos abiertos en»** (el valor predeterminado) lo abre en una ventana o pestaña nueva, como arriba. **Reemplazar el documento frontal** sustituye el archivo en la ventana de Marked que está al frente, de modo que revisar muchos archivos desde el Finder no acumula ventanas ni pestañas. El reemplazo sigue apareciendo en el menú Historial, y puede volver atrás con {% kbd cmd [ %}. Abrir varios archivos a la vez, abrir un archivo que ya está abierto y abrir archivos desde Marked (como con [Panel de apertura rápida](Quick_Open.html)) se comportan como de costumbre. Consulte también [Recorrer los archivos de una carpeta](Document_Navigation.html#browsing-a-folder-of-files).
