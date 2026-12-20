<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Opciones en el {% prefspane Preview %}:

![Configuración: Vista previa][1]

[1]: images/screenshots/preferences-Preview.jpg @2x width=714px height=1031px class=preferencepane-scroll

### Comportamiento de vista previa [preview-behavior]

Los titulares colapsan secciones
: Al hacer clic en un elemento de título, se contrae la sección entre este y el siguiente título.

Requerir ⌘-clic
: Si esto está marcado, los titulares solo se contraerán/expandirán cuando se haga clic con la tecla Comando presionada.

Habilitar la navegación del minimapa
: Genera un mapa visual del documento que aparece cuando se presiona "0". Puede causar breves retrasos al procesar documentos grandes.

Sincronización de vista previa y desplazamiento de fuente
: Cuando su editor lo admita, mantenga la vista previa desplazada para que coincida con la ubicación correspondiente en el documento fuente.

Sincronización de lectura rápida con posición de desplazamiento
: Mantenga la superposición [Lectura rápida](Speed_Reading.html) alineada con la posición de desplazamiento de vista previa. También puede alternar esto desde la superposición de Lectura rápida.

### Características adicionales [additional-features]

La tabla de contenido rastrea la posición de desplazamiento
: La tabla de contenido destaca la sección actual.

Mostrar el encabezado actual en la parte superior de la vista previa
: Muestra una pequeña ruta de navegación de encabezado encima de la vista previa. Se actualiza a medida que te desplazas. Haga clic en un encabezado en la ruta para saltar a él.

Display header link icons
: Muestra un icono de enlace junto a los encabezados al pasar el cursor. Haga clic para copiar un enlace profundo de Marked a ese encabezado.

Mostrar resaltados cuando el modo de lectura está desactivado
: Mantener visibles los resaltados de lectura guardados fuera del modo de lectura.

Firma de resaltado
: Nombre usado para atribuir los resaltados de lectura exportados.

Habilitar enlaces emergentes
: Muestra un menú emergente cuando se hace clic y se mantiene presionado en enlaces externos antes de liberarlos.

Always open links in the background
: Abre los enlaces web en el navegador predeterminado sin salir de Marked. Un clic con Comando abre el enlace en segundo plano.

Estadísticas emergentes para selección de texto
: muestra una ventana emergente de recuento de palabras para el texto seleccionado cada vez que se realiza una selección.

Validar automáticamente las URL al actualizar
: Valide las URL al cargar y actualizar el documento. Sólo muestra resultados si hay errores.
: Esto ejecuta [validación de enlaces](Link_Validation.html) cada vez que se actualiza el documento (si tiene una cantidad significativa de enlaces, esto puede ser un proceso lento y debe evitarse).

### Desplácese para editar [scroll-to-edit]

Desplázate para editar
: Al actualizar la vista previa, Marked puede determinar el primer punto donde cambió el documento y desplazarse automáticamente hasta él. Esto mantiene la vista previa sincronizada con su ubicación actual en el documento que está editando. El marcador de edición más reciente es la primera diferencia en el documento desde la última actualización. Al habilitar el "Orden de diferencias inverso", se considerará la última diferencia en el documento (de arriba a abajo) como la edición más reciente.

Mostrar todos los marcadores de diferencias
: Si esto está habilitado, todas las diferencias entre la última actualización y el contenido actual se resaltarán en el margen. Puede navegar a través de las ediciones, desplazándolas hasta el centro de la vista, usando <kbd>e</kbd> (hacia adelante) y {% kbd shift E %} (hacia atrás).

Mostrar marcador de edición más reciente
: Aparece un pequeño marcador rojo en el punto de la primera edición detectada. Desactiva esto para hacerlo invisible. (Requiere **Mostrar todos los marcadores de diferencias**.)

Orden de diferenciación inverso
: Si esto está habilitado, las diferencias se marcarán en orden inverso (de abajo hacia arriba). Esto afecta la navegación, por lo que <kbd>e</kbd> navegará hacia arriba y {% kbd shift E %} navegará hacia abajo. La "edición más reciente" se convertirá en la última diferencia en el documento.

Desplazarse para editar (desplazar para editar) se aplica a la vista previa normal. Mientras [Deck](Deck.html) está activado, la misma opción de menú es un ajuste independiente para el deck: viene desactivada por defecto y se guarda con el documento. Consulta [Desplazarse para editar en un deck](Deck.html#deck-scroll-to-edit).

### Enlace Wiki [wiki-linking]

Convertir [[Enlaces Wiki]]
: Habilite la [navegación wiki](Wiki_Navigation.html) de Marked para la sintaxis `[[wiki link]]`.

Extensión predeterminada
: La extensión de nombre de archivo que Marked utiliza al resolver enlaces wiki que no incluyen una extensión (por ejemplo, `md`).

### Deck [deck]

Tema predeterminado de Deck
: El tema que [Deck](Deck.html) usa cuando un documento no elige ninguno. Estándar, League, Noche, Solarized, Papel o Dracula.

Apariencia predeterminada de Deck
: Si Deck usa por defecto un aspecto Claro u Oscuro, o si sigue el de macOS (Automática). Los metadatos iniciales (front matter) de un documento o tu elección en el menú Deck tienen prioridad sobre este ajuste.

### Apariencia [appearance]

Modo oscuro
: muestra todas las ventanas en modo "Alto contraste", con cromo oscuro y, si está disponible, la versión invertida del estilo actual (es posible que no se aplique a los estilos personalizados).

Configuración del sistema de partidos
: cambia el modo oscuro automáticamente cuando el modo oscuro de macOS está activado o desactivado en todo el sistema.

Mostrar ruta completa en el título de la ventana
: Cuando está habilitado, Marcado mostrará la ruta completa al documento actual en el título de la ventana.
