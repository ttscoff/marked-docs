# <%= @title %>

**Marked Quick Look** es una app aparte de la Mac App Store que añade una extensión de vista previa de Quick Look para archivos Markdown y de texto sin formato. Pulse la barra espaciadora en el Finder (o use Quick Look donde macOS lo permita) para ver una vista previa HTML con estilo en lugar del fuente sin procesar.

Marked Quick Look **no está incluido en Marked 3**. Es una compra aparte (**9,99 $** en la Mac App Store). <!-- MAS link: add App Store URL here when available -->

I> Marked Quick Look y Marked 3 son productos independientes. Comprar Marked no instala la extensión de Quick Look, y comprar Marked Quick Look no incluye una licencia de Marked. La vista previa incluye un botón opcional **Abrir en Marked** cuando Marked está instalado.

## Qué obtiene [what-you-get]

Marked Quick Look registra una **extensión de vista previa de Quick Look** que muestra `.md`, `.markdown`, `.mmd` y muchos archivos de texto sin formato con el mismo cuidado visual de Marked:

- **Procesado con Apex** — basado en [Apex](https://github.com/ApexMarkdown/apex), un procesador Markdown de código abierto que admite CommonMark, GitHub Flavored Markdown, MultiMarkdown, Kramdown y un modo **Unified** que combina funciones de varias variantes
- **Estilos de vista previa de Marked** — nueve temas integrados (GitHub de forma predeterminada) más la importación de CSS personalizado
- **Resaltado de sintaxis**, **MathJax** y diagramas **Mermaid** (scripts incluidos; no hace falta red)
- **CriticMarkup** en la vista de marcado
- **Abrir en Marked** — pasa de Quick Look a la vista previa completa de Marked cuando Marked está instalado

W> Las vistas previas de Quick Look son de solo lectura. Los includes de archivo (`<<[file]`, `{{file}}` y sintaxis parecida) **no se expanden** en Quick Look. Aparecen como marcadores resaltados (`Included file: path`), para que vea dónde se insertaría el contenido. Abra el documento en Marked para el renderizado completo de varios archivos.

## Instalación [installation]

1. Instale **Marked Quick Look** desde la Mac App Store.
2. **Abra la app una vez** desde `/Applications`. Así se registra la extensión de Quick Look en macOS.
3. Pulse la **barra espaciadora** sobre un archivo Markdown en el Finder para previsualizarlo.

La app contenedora incluye una ventana de **Ajustes** ({% kbd cmd %},{% kbd , %}) donde puede elegir el modo del procesador Apex, el estilo de vista previa, el tema de resaltado de sintaxis y los interruptores de MathJax y Mermaid.

## Apex y las variantes de Markdown [apex-and-markdown-flavors]

Marked Quick Look usa [Apex](https://github.com/ApexMarkdown/apex) para todo el renderizado. Apex se desarrolla como procesador independiente y también está integrado en Marked 3.

En Ajustes, elija un **modo de Apex** acorde con su forma de escribir:

| Modo | Mejor para |
| --- | --- |
| **Unified** (predeterminado) | Funciones Markdown mezcladas entre variantes |
| **CommonMark** | CommonMark estricto |
| **GFM** | GitHub Flavored Markdown |
| **MultiMarkdown** | Metadatos, transclusión, notas |
| **Kramdown** | Extensiones al estilo de Kramdown |

El modo Unified es el mejor valor predeterminado para la mayoría de los documentos. Cambie de modo si un archivo se escribió para un procesador concreto y algo se representa de forma inesperada.

## Abrir en Marked [open-in-marked]

Cuando Marked 3 está instalado, la vista previa de Quick Look puede mostrar un botón **Abrir en Marked** en la barra de herramientas. Haga clic para pasar el archivo a Marked, para la vista previa en vivo, la exportación, la corrección y la expansión completa de los includes.

Si Marked no está instalado, el botón aparece desactivado.

## Resolver conflictos de Quick Look [troubleshooting-quick-look-conflicts]

macOS permite que varias apps registren extensiones de vista previa de Quick Look para Markdown. Solo una extensión gestiona cada vista previa, y **el plugin de otra app puede tener prioridad** sobre Marked Quick Look.

### Saber qué extensión está activa [how-to-tell-which-extension-is-active]

Las vistas previas de Marked Quick Look incluyen una barra **Abrir en Marked** cuando esa opción está activada. Si ve otro diseño, el fuente de espaciado fijo sin estilo, o el estilo de otra app, probablemente está ganando otro gestor de Quick Look.

### Restaurar la prioridad de Marked Quick Look [restore-marked-quick-look-precedence]

Después de instalar o actualizar, o después de vaciar la caché de Quick Look, siga estos pasos:

1. **Abra Marked Quick Look** una vez desde `/Applications` (o Ejecutar desde Xcode si está probando una compilación de desarrollo).
2. En Terminal, registre y prefiera la extensión:

```bash
pluginkit -a "/Applications/Marked Quick Look.app/Contents/PlugIns/MarkedQuickLookPreview.appex"
pluginkit -e use -i com.brettterpstra.MarkedQuickLook.preview
```

3. Reinicie los servicios de Quick Look:

```bash
killall quicklookd QuickLookUIService 2>/dev/null
```

4. Pulse de nuevo la **barra espaciadora** sobre un archivo `.md`.

Para vaciar las vistas previas en caché:

```bash
qlmanage -r cache
```

### Desactivar temporalmente una extensión en conflicto [temporarily-disable-a-conflicting-extension]

Para confirmar que otra app está imponiéndose a Marked Quick Look, desactive su extensión con `pluginkit -e ignore -i BUNDLE_ID`, previsualice un archivo y luego restaure con `pluginkit -e default -i BUNDLE_ID`.

Ejemplo: desactive la extensión Markdown de **Folder Quick Look**:

```bash
pluginkit -e ignore -i studio.appahead.AA7.Markdown-Quick-Look-Extension
```

### Apps que suelen entrar en conflicto [common-conflicting-apps]

Estas apps (y otras) registran extensiones de vista previa de Quick Look que pueden gestionar archivos `.md`:

| App | Bundle ID (extensión de vista previa) |
| --- | --- |
| **Folder Quick Look** | `studio.appahead.AA7.Markdown-Quick-Look-Extension` |
| **QLMarkdown** | `org.sbarex.QLMarkdown.QLExtension` |
| **Peek** | `com.bigzlabs.peek.peekextension` |
| **Highland Pro** | `com.quoteunquoteapps.highland.pro.qlplugin` |
| **Bear** | `net.shinyfrog.bear.Bear-Quicklook-Extension` |
| **Ulysses** | `com.soulmen.ulysses-setapp.quicklookextension` (Setapp) / `com.soulmen.ulysses.quicklookextension` |
| **Drafts** | `com.agiletortoise.Drafts-OSX.Drafts-OSX-QuickLookPreview` |
| **Scrivener** | `com.literatureandlatte.scrivener3.ScrivQuickLook` |
| **Black Ink** | `com.red-sweater.blackink2.quicklook` |

W> **iA Writer** asigna su propio UTI (`net.ia.markdown`) a los archivos `.md` cuando está instalado. Marked Quick Look 1.0.2 y posteriores gestionan ese UTI. **Folder Quick Look**, **QLMarkdown** y **Peek** también son fuentes frecuentes de conflictos.

Liste las extensiones de vista previa registradas:

```bash
pluginkit -m -D -p com.apple.quicklook.preview -A -v | grep -i MarkedQuickLook
```

W> No busque `markdown` para comprobar Marked Quick Look. Su bundle ID es `com.brettterpstra.MarkedQuickLook.preview` y no contiene la palabra "markdown". Un `grep -i markdown` puede no devolver nada aunque Marked Quick Look esté instalado y activado. Para listar los demás gestores de Markdown, ejecute el comando `pluginkit` completo sin grep, o busque un bundle ID concreto de la tabla de arriba.

Las extensiones marcadas con `+` están activadas de forma explícita; use `pluginkit -e use -i com.brettterpstra.MarkedQuickLook.preview` para poner Marked Quick Look en primer lugar.

### ¿Sigue viendo texto sin formato? [still-seeing-plain-text]

Si la vista previa muestra el **fuente de espaciado fijo sin estilo**, macOS está usando el **Text.qlgenerator** integrado porque ninguna extensión de vista previa coincide con el UTI del archivo.

1. Confirme el registro con `pluginkit ... | grep -i MarkedQuickLook` (no `markdown`).
2. Compruebe el UTI asignado al archivo: `mdls -name kMDItemContentType -name kMDItemContentTypeTree /path/to/file.md`
3. Revise **Console.app** en busca de errores de `MarkedQuickLookPreview`.
4. Vuelva a instalar Marked Quick Look en `/Applications` y ábralo una vez.

Consulte la [guía de solución de problemas de Marked Quick Look](https://github.com/ttscoff/MarkedQuickLook/blob/main/TROUBLESHOOTING.md) para una lista completa de pasos.

### Compilaciones de desarrollo [development-builds]

Las compilaciones de depuración de Xcode viven en DerivedData y **no se registran solas**. Ejecute la app contenedora **Marked Quick Look** desde Xcode (Cmd+R) después de cada compilación limpia, y luego vuelva a lanzar los comandos `pluginkit -a` y `pluginkit -e use` con la ruta de DerivedData de su `.appex`.

## Temas relacionados [related-topics]

- [Abrir archivos](Opening_Files.html) — cómo Marked abre y observa los documentos
- [Documentos de varios archivos](Multi-File_Documents.html) — sintaxis de includes y expansión completa en Marked
- [Elegir un procesador](Choosing_a_Processor.html) — opciones de procesador dentro de Marked 3
- [Extensión Compartir](Share_Extension.html) — enviar archivos a Marked desde el menú Compartir del sistema
