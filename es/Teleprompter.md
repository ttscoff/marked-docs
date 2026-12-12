<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

El teleprónter es un modo de vista previa para leer un documento en voz alta. Carga un tema integrado de tipo grande, mantiene la línea actual en una banda más clara en el centro y pone los controles de reproducción en la vista previa. El tema pertenece al modo. No aparece en el menú de estilos, y un estilo propio instalado con el mismo nombre se deja intacto.

## Entrar en el teleprónter [entering-teleprompter]

Elija {% appmenu Vista previa, Teleprónter %}, o haga clic con el botón derecho en la vista previa y elija **Teleprónter**. Marked cambia al tema del teleprónter y muestra la barra de controles, en pausa en el lugar donde ya estaba leyendo. Reproducir o Seguir la voz pone el movimiento en marcha. Entrar en el modo no salta al principio ni pasa a pantalla completa.

Elija Teleprónter otra vez, haga clic en la **X** de la barra o pulse {% kbd esc %} para salir. Si está escribiendo en un campo de texto, {% kbd esc %} se queda en ese campo. Al salir se restaura el estilo que estaba usando. Marked no recuerda el teleprónter después de salir de la app.

El teleprónter necesita una vista previa que se desplace en vertical. No está disponible para documentos HTML ni para diseños horizontales.

## Controles [controls]

La barra permanece en la vista previa, también cuando la barra de herramientas de la ventana está oculta.

- **Reproducir / Pausa** inicia o detiene todo lo que está en marcha: el desplazamiento, Seguir la voz y una grabación. {% kbd space %} hace lo mismo. Mantener pulsada la tecla no sigue alternando. Reproducir recupera lo que estaba en marcha antes de la pausa. Si no había nada, Reproducir inicia el desplazamiento.
- **Rebobinar** pausa el desplazamiento, Seguir la voz y una grabación, y salta al principio. La grabación queda en pausa para que pueda empezar la toma otra vez desde el inicio. Sigue en el teleprónter.
- **Grabar** captura su voz como un M4A. Véase [Grabación](#recording).
- **Seguir la voz** desplaza la vista mientras lee. Véase [Seguir la voz](#follow-voice).
- **−** y **+** ralentizan o aceleran el desplazamiento. La barra muestra la velocidad en palabras por minuto y un cronómetro. Mientras hay una toma abierta, el reloj sigue la grabación. Si no, sigue el desplazamiento y Seguir la voz. Rebobinar pone el reloj a cero cuando no está grabando. Las teclas de [Desplazamiento automático](Autoscroll.html) cambian la misma velocidad.
- **X** sale del teleprónter.

## Seguir la voz [follow-voice]

Seguir la voz desplaza la vista previa mientras lee. Está en la barra del teleprónter. Haga clic en el micrófono y se pone rojo mientras Marked escucha. Si lee más rápido, la vista previa sigue el ritmo. Si baja el ritmo, se traba o se detiene, espera.

Reproducir y Seguir la voz no funcionan a la vez. Iniciar uno detiene el otro. Haga clic otra vez en el micrófono para dejar de escuchar. Eso no detiene una grabación. {% kbd space %} pausa el desplazamiento, Seguir la voz y una grabación a la vez.

La primera vez, macOS pide el reconocimiento de voz y el micrófono. El reconocimiento permanece en este Mac. Si el reconocimiento en el dispositivo no está disponible para el idioma actual, o no hay un micrófono conectado, Marked se lo indica y deja Seguir la voz apagado.

Las pausas temporizadas en el Markdown son para el desplazamiento constante. Seguir la voz no las usa.

## Grabación [recording]

El círculo junto a rebobinar graba su voz mientras lee. El archivo es solo audio y se guarda como M4A.

Grabar abre los ajustes antes de que empiece la toma:

- **Micrófono** es el predeterminado del sistema, o uno que usted elija.
- **Empezar con** es Desplazamiento automático, Seguir la voz o nada más. Nada más espera hasta que pulse Reproducir o active Seguir la voz.
- **Cuenta atrás** es ninguna, 3, 5 o 10 segundos. La cuenta se muestra en la vista previa y después empieza la toma.
- **Guardar grabación** pregunta dónde poner el archivo al terminar, o guarda en una carpeta que usted elija.
- **Detener la grabación al final del guion** termina la toma cuando el desplazamiento o Seguir la voz llega al final. Esa opción está activada hasta que la desactive.

Mientras se escribe audio, el botón es un cuadrado rojo. En pausa pasa a ser un círculo rojo tenue. Reproducir, o {% kbd space %}, detiene el desplazamiento, Seguir la voz y la grabación a la vez, y luego los recupera. Desactivar Seguir la voz por sí solo deja la grabación en marcha. Rebobinar pausa la toma y salta al principio, para que pueda leerla otra vez sin descartar el audio.

Haga clic otra vez en el botón de grabar para terminar. Si pidió que se le preguntara, elija dónde guardar el M4A. Si cancela, Marked conserva el archivo y lo muestra en el Finder. Una toma sin audio se descarta, y Marked dice que no se grabó nada.

El cronómetro sigue la grabación mientras hay una toma abierta. Solo corre mientras se escribe audio, y rebobinar no lo pone a cero. Cuando no está grabando, el reloj sigue el desplazamiento y Seguir la voz, y rebobinar lo pone a cero.

La primera vez que graba, macOS pide el micrófono. La grabación no necesita reconocimiento de voz. Eso lo necesita Seguir la voz.

## Estilo y otros modos [style-and-other-modes]

El menú de estilos está atenuado mientras el teleprónter está activo, y los cambios de estilo se ignoran. El estilo guardado del documento no cambia, así que la exportación vuelve a usar ese estilo al salir. Imprimir con el teleprónter activo usa el tema del teleprónter, porque esa es la vista previa en pantalla. Salga del modo primero cuando quiera el estilo habitual en la impresión.

Iniciar el teleprónter desactiva el modo libro, el modo de lectura y la lectura rápida. Activar cualquiera de esos modos sale del teleprónter.

Si [CriticMarkup](CriticMarkup.html) está activado, el teleprónter muestra la vista editada y oculta la barra de Marcado, Original y Editado. Al salir se restaura la vista que estaba usando. Esa elección temporal no se guarda como ajuste de CriticMarkup.

## Pausas en el guion [pauses-in-the-script]

Puede seguir insertando pausas temporizadas en el Markdown. Cuando ese punto llega al centro de la pantalla, el desplazamiento espera los segundos que haya indicado. Véase [Pausas de desplazamiento automático](Special_Syntax.html#pauses).
