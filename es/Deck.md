<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Deck convierte un documento Markdown en diapositivas en la vista previa. Los saltos, las notas del orador y las construcciones usan la misma sintaxis que Deckset y Pandoc. Marked sigue ejecutando el procesador actual del documento, incluso si es un procesador personalizado. El estilo de Deck pertenece al modo. No aparece en el menú de estilos, y el estilo del documento vuelve al salir.

## Entrar en Deck [entering-deck]

Elige {% appmenu Vista previa, Deck %}. Si un archivo empieza con `deck: true` y ese documento no tiene ninguna elección guardada, se abre en Deck. Una elección que ya hayas hecho para el documento prevalece sobre el archivo. `deck: false` mantiene Deck desactivado solo cuando no hay ninguna elección guardada.

Para cada documento, Marked recuerda si Deck estaba activado, en qué diapositiva estabas y si activaste [Desplazarse para editar](#deck-scroll-to-edit) para el deck. La diapositiva se recuerda por la línea en la que empieza. Si cierras Marked durante Presentar, la próxima vez se abrirá en ensayo, no en Presentar.

Deck no está disponible en una vista previa HTML. Si no se puede cargar el estilo de Deck, Deck permanece desactivado y la barra de estado indica que no se pudo cargar el estilo de Deck.

Elige **Deck** de nuevo, o haz clic en **Salir** en la banda, para salir. Si Presentar está en marcha, termina primero. Al salir se restaura el estilo del documento y se vuelve a activar el menú de estilos.

## Ensayo [rehearsal]

La vista previa muestra una diapositiva en un marco 16:9, o 4:3 cuando el archivo indica `ratio: 4:3`. El marco se muestra con bandas negras sobre un escenario oscuro y se ajusta al tamaño disponible. Una banda en la parte inferior muestra **Deck**, el número de diapositivas (`3 / 12`), los botones de flecha para anterior y siguiente, un botón de vista general, los menús de estilo y apariencia, un botón de reproducción para **Presentar** y **Salir**. Pasa el puntero sobre un botón para ver su nombre. Las notas del orador de la diapositiva actual aparecen en esa banda y se pueden desplazar. Si la diapositiva es más alta que el marco, la banda muestra **Desbordamiento**. La vista del público no lo muestra.

El menú de estilos aparece atenuado mientras Deck está activado, y los cambios de estilo se ignoran. El estilo guardado de tu documento no cambia.

Cuando la vista previa es el primer respondedor:

- {% kbd right %}, {% kbd down %}, {% kbd space %} o {% kbd pgdn %}: paso siguiente y, después, diapositiva siguiente.
- {% kbd left %}, {% kbd up %} o {% kbd pgup %}: paso anterior. Desde el primer paso de una diapositiva, muestra la diapositiva anterior completamente construida.
- {% kbd cmd left %} o {% kbd home %}: primera diapositiva.
- {% kbd cmd right %} o {% kbd end %}: última diapositiva, completamente construida.
- {% kbd o %}: abre la [vista general de diapositivas](#overview). {% kbd o %} o {% kbd esc %} la cierra de nuevo.
- {% kbd e %} y {% kbd shift E %}: diapositiva siguiente y anterior con una edición, cuando [Desplazarse para editar](#deck-scroll-to-edit) está activado para el deck.
- {% kbd esc %} no sale de Deck.

Esas teclas conservan su significado habitual mientras escribes en el editor de código fuente o en otro campo de texto.

Si [CriticMarkup](CriticMarkup.html) está activado, Deck muestra el texto aceptado durante todo el tiempo que el modo esté activado. Al salir se restaura la vista que estabas usando. Esa elección temporal no se guarda como tu ajuste de CriticMarkup.

Al guardar durante el ensayo se reconstruye el deck y te quedas en la diapositiva que contiene la línea almacenada.

### Vista general de diapositivas [overview]

Pulsa {% kbd o %} o haz clic en el botón de vista general de la banda para ver todas las diapositivas como mosaicos, con el estilo y la apariencia actuales. La diapositiva en la que estás tiene el número resaltado. Las teclas de flecha mueven el contorno, {% kbd home %} y {% kbd end %} saltan al primer y al último mosaico, y {% kbd return %} o {% kbd space %} va a la diapositiva marcada. También puedes hacer clic en un mosaico. Pulsa {% kbd o %} o {% kbd esc %}, o haz clic fuera de los mosaicos, para cerrar la vista general sin moverte.

Si al menos dos diapositivas empiezan con un encabezado de nivel 1 (`# Title`), la vista general agrupa los mosaicos en secciones. Cada sección tiene una cabecera con el texto del encabezado y el número de diapositivas, y empieza en una fila nueva. Las diapositivas anteriores al primer `# ` aparecen en un grupo sin etiqueta en la parte superior. Haz clic en una cabecera para ir a la primera diapositiva de esa sección. Pulsa {% kbd [ %} o {% kbd ] %} para mover el contorno a la sección anterior o siguiente, y las flechas arriba y abajo continúan hacia la sección vecina. Para obtener secciones útiles, usa un encabezado `#` en la diapositiva que abre cada parte de tu charla, y usa `##` o menor en las diapositivas que hay dentro. Un deck que pone `#` en cada diapositiva obtiene una cabecera para cada una.

La vista general funciona en el ensayo y en la vista del presentador, que tiene su propio botón de vista general. En la vista del presentador, al elegir una diapositiva también se mueve la pantalla del público. La pantalla del público nunca la muestra.

### Desplazarse para editar en un deck [deck-scroll-to-edit]

Elige **Desplazarse para editar** en el menú contextual de la vista previa o en la barra de menús mientras Deck está activado para activarlo en el deck. Después de cada guardado, el deck salta a la diapositiva con la primera edición, o con la última si los Ajustes invierten el orden de las diferencias. Pulsa {% kbd e %} para ir a la siguiente diapositiva con una edición y {% kbd shift E %} para volver atrás. Ambas dan la vuelta al llegar a los extremos. La diapositiva a la que llegas se muestra completamente construida.

El deck usa los mismos marcadores de edición que la vista previa normal. Activa **Mostrar todos los marcadores de diferencias** en {% prefspane Preview %} para tener un marcador, y por tanto una parada para {% kbd e %}, en cada diapositiva que haya cambiado. Esta opción es independiente de Desplazarse para editar en la vista previa normal, y está desactivada de forma predeterminada. Se guarda con el documento, así que sigue activada cuando vuelves a abrir el archivo. Los marcadores de edición nunca se dibujan sobre una diapositiva. En Presentar, el deck no salta y {% kbd e %} no hace nada.

## Presentar [present]

**Presentar** es el botón de reproducción de la banda, y en el menú Vista previa aparece como **Presentar Deck**. El elemento de menú solo está disponible mientras Deck está activado.

Con dos o más pantallas, el público ve el marco en la otra pantalla, sin notas ni banda. La ventana de tu documento se queda donde está y muestra las notas, la diapositiva siguiente, un cronómetro y el número de diapositiva. En la última diapositiva, el área de la siguiente diapositiva dice **Fin**. El cronómetro empieza cuando comienza Presentar. Haz clic en el cronómetro para reiniciarlo. Haz clic en el marco del público o en la miniatura de la diapositiva siguiente para avanzar. Hacer clic en las notas no avanza.

Con una sola pantalla, la ventana del documento ocupa toda la pantalla con el marco del público. Las notas, la banda y el cronómetro se ocultan. {% kbd esc %} sale de Presentar y vuelve al ensayo. No sale de Deck. {% kbd esc %} no hace nada mientras un campo de texto tiene el foco.

Si la pantalla del público se desconecta, la ventana del público se cierra y la presentación continúa en la única pantalla que te queda.

Un guardado durante Presentar no cambia lo que ve el público. El presentador muestra **Actualizado** cuando hay una nueva versión lista. Acéptala para reconstruir ambas vistas y quedarte en la diapositiva que contiene la línea almacenada. Al salir de Presentar se aplica una reconstrucción pendiente al volver al ensayo.

## Estilos y apariencia [themes]

Deck tiene seis estilos: **Standard**, **League**, **Night**, **Solarized**, **Paper** y **Dracula**. Cada uno tiene una apariencia clara y una oscura, y las eliges por separado. **Automático** sigue a tu Mac y cambia con ella, incluso durante una presentación.

Puedes definirlos en cuatro lugares. De mayor a menor prioridad:

1. {% appmenu Vista previa, Deck Theme %} y {% appmenu Vista previa, Deck Appearance %}, o los dos menús desplegables de la banda mientras ensayas. Marked recuerda la elección para ese documento. Elige **Predeterminado del documento** para borrarla.
2. `theme:` y `appearance:` en el archivo.
3. **Default deck theme** y **Default deck appearance** en {% prefspane Preview %}.
4. Standard, con la apariencia que sigue a tu Mac.

El estilo y la apariencia se resuelven por separado, así que elegir una apariencia oscura no altera el estilo indicado en el archivo. Los antiguos `theme: light` y `theme: dark` siguen funcionando y significan Standard con esa apariencia. Una línea `appearance:` en el mismo archivo prevalece sobre ellos. Un cambio se aplica al instante en la vista previa y en la pantalla del público, y te mantiene en la misma diapositiva.

## Escribir diapositivas [writing-slides]

Un salto de diapositiva es una línea que solo contiene `---`, con una línea en blanco encima y otra debajo, fuera de un bloque de código delimitado. Un `---` sin esas líneas en blanco sigue siendo una regla horizontal. El código delimitado nunca es un salto, una nota ni un comando. Un documento sin saltos es una sola diapositiva. Una diapositiva vacía se descarta.

Los comandos van al principio del archivo, uno por línea, sin líneas en blanco entre ellos. Una línea en blanco termina el bloque. Las mismas claves se leen del front matter YAML cuando Marked ya ha eliminado ese bloque.

| Comando | Valores |
|---|---|
| `deck` | `true` o `false` |
| `build-lists` | `true`, `false`, `all` (igual que `true`) o `notFirst` |
| `ratio` | `16:9` o `4:3` |
| `theme` | `standard`, `league`, `night`, `solarized`, `paper` o `dracula` |
| `appearance` | `light`, `dark` o `auto` |
| `transition` | `none`, `fade`, `push`, `cover`, `zoom`, `star` o `cube` |

Los valores se comparan sin distinguir mayúsculas de minúsculas. Un valor desconocido se ignora. Los valores predeterminados son: Deck desactivado salvo que el menú lo haya activado, listas sin construcción, 16:9, el estilo Standard, una apariencia que sigue al sistema y ninguna transición. Una línea con cualquier otra clave termina el bloque de comandos y permanece en la diapositiva.

```markdown
deck: true
build-lists: true
ratio: 16:9
theme: league
appearance: dark
transition: fade

# Quarterly review

Ship status, then the ask.

^ Open by thanking the support crew.

---

## Where we are

- Preview is solid
- Export profiles need a pass

^ Pause after the first bullet.
```

Un párrafo que empieza con `^` es una nota del orador. Se eliminan el signo de intercalación y un espacio posterior. Las notas pueden ir en cualquier parte de la diapositiva y aparecen en ese orden. No forman parte de la diapositiva.

Una línea que solo contiene `. . .` hace una pausa antes del siguiente bloque. Una línea que solo contiene `[.build-lists: notFirst]` (o `true`, `false` o `all`) define la construcción de listas para esa diapositiva. Gana la última línea de este tipo de la diapositiva, y la línea no se muestra. Una línea que empieza con `[fit]` seguido de un espacio escala esa línea al ancho de la columna de contenido.

## Colores de diapositiva [slide-colors]

Una diapositiva puede definir sus propios colores con líneas que solo contienen un comando entre corchetes. Las líneas no se muestran, y gana la última línea de cada clave.

| Línea | Efecto |
| --- | --- |
| `[.alt]` | Usa la paleta alternativa del tema actual, para que la diapositiva destaque del resto del deck. Cada tema tiene la suya, en claro y oscuro. |
| `[.background: #102030]` | Define el fondo de la diapositiva. |
| `[.color: #ffffff]` | Define el color del texto. |
| `[.accent: #ff8800]` | Define el acento que se usa en la línea bajo un título, las viñetas, los enlaces y la barra de las citas. |

Los colores son `#rgb` o `#rrggbb`. Un valor que no sea un color se ignora. Si defines un fondo sin color de texto, el texto pasa a blanco o casi negro, el que se lea mejor. El acento nunca se deduce, así que una diapositiva con solo un fondo propio conserva el acento del tema, que puede no leerse bien sobre él. Las líneas explícitas sustituyen a la paleta alternativa, de modo que `[.alt]` con `[.accent: #00ff00]` da los colores alternativos con acento verde.

Los colores se aplican solo a esa diapositiva, incluida su miniatura en la vista general y su vista previa en la ventana del presentador. Las líneas dentro de un bloque de código delimitado no se tocan.

## Transiciones [transitions]

Una transición anima el paso de una diapositiva a la siguiente. Define una para todo el deck con `transition:` en el bloque de comandos o en el front matter, y sustitúyela en una diapositiva con una línea que solo contenga `[.transition: push]`. La línea no se muestra, y gana la última de la diapositiva. `[.transition: none]` desactiva las transiciones en esa diapositiva.

| Nombre | Movimiento |
|---|---|
| `fade` | La diapositiva anterior se desvanece para mostrar la nueva. |
| `push` | La nueva diapositiva empuja a la anterior hacia la izquierda. |
| `cover` | La nueva diapositiva se desliza sobre la anterior. |
| `zoom` | La diapositiva anterior crece y se desvanece mientras la nueva se asienta. |
| `star` | Un barrido en estrella. La nueva diapositiva se abre a través de una estrella de cinco puntas que crece. Al retroceder, la estrella se cierra sobre la diapositiva que dejas. Es una broma, pero funciona. |
| `cube` | La diapositiva gira hasta la siguiente como la cara de un cubo. El marco se aleja para que el giro quepa y luego vuelve. |

La transición de una diapositiva es la que se usa al llegar a ella. Al retroceder se reproduce el movimiento a la inversa, con la transición de la diapositiva que dejas. Cada una dura unos 0,4 segundos. Las construcciones de listas y las pausas no se animan, y tampoco lo hacen la entrada en Deck, la reconstrucción tras un guardado ni el salto a una línea. Ambas pantallas se animan durante Presentar. Con Reducir movimiento activado en Ajustes del Sistema, las diapositivas cambian al instante.

## Diseño [layout]

Las diapositivas de tipo título se centran: un encabezado, o un encabezado más un párrafo de 240 caracteres o menos, una sola cita en bloque o una sola imagen. Todas las demás diapositivas se alinean arriba, con listas, código y tablas alineados a la izquierda.

Las imágenes y los vídeos se quedan dentro de la diapositiva. Una imagen o un clip solo ocupa todo el cuadro sin recortarse, y si va debajo de un encabezado o junto a una línea de texto, ocupa el espacio que queda. Usa una etiqueta de imagen de Markdown para una imagen. Un vídeo funciona igual: cuando el archivo es de un tipo de vídeo conocido (`mp4`, `m4v`, `mov`, `webm` o `ogv`), `![](clip.mp4)` se convierte en un reproductor de vídeo en Deck, y tu Markdown se queda tal cual. Una etiqueta `<video>` de HTML también sirve. Un vídeo es un paso de construcción. Avanza una vez para reproducirlo; el siguiente paso hacia delante lo detiene y sigue adelante, así que nunca tienes que hacer clic en el reproductor. Al retroceder, el clip se rebobina, y también se detiene cuando sales de su diapositiva. En la vista del presentador, el clip se reproduce sin sonido, y el área de la siguiente diapositiva muestra «Reproducir vídeo» antes de que empiece. Guarda los archivos en una carpeta junto al documento y enlázalos con rutas relativas.

Cuando la construcción de listas está activada, los elementos aparecen en el orden del código fuente. `notFirst` deja visible el primer elemento y construye el resto. Una pausa `. . .` es un paso por sí sola, y una lista posterior a esa pausa sigue construyéndose elemento por elemento.

## Otros modos [other-modes]

Al iniciar Deck se desactivan el modo libro, el teleprompter, el modo de lectura y la lectura rápida. Al activar cualquiera de ellos se sale primero de Deck.
