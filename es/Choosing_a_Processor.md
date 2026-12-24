<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Marked puede previsualizar el mismo archivo con varios procesadores Markdown integrados. Cada uno hace concesiones distintas entre el **flujo de escritura** (libros, blogs, README de GitHub) y el **control de la salida** (ID, clases, metadatos). Eliges el valor predeterminado en {% prefspane Processor %}; también puedes anular el procesador en cada documento.

Si quieres un solo procesador que cubra las funciones por las que la gente suele elegir los demás, empieza por **Apex**. En Marked se ejecuta en modo unificado, así que un mismo documento puede usar los hábitos de CommonMark y GitHub Flavored Markdown junto con funciones de MultiMarkdown y Kramdown. Apex también tiene opciones de configuración amplias para la sintaxis, las citas, los índices y la salida relacionada.

Esta página resume en qué se diferencian los procesadores integrados. Para los detalles de sintaxis, consulta [Apex (beta)](Apex.html) y las páginas de referencia en **Ayuda → Referencia de Markdown** (por ejemplo, [Especificación MultiMarkdown v5](MultiMarkdown_v5_Spec.html), [Especificación Kramdown](Kramdown_Spec.html), [Especificación CommonMark](CommonMark_Spec.html), [Especificación Discount GFM](Discount_GFM_Spec.html)).

---

## Apex (beta) [apex]

**Ideal para:** la mayoría de los documentos. Apex es la primera opción cuando no quieres renunciar a la sintaxis de un procesador para usar la de otro.

W> **El soporte de Apex en Marked está en fase beta.** El comportamiento puede cambiar a medida que la integración madure.

Apex es un **procesador Markdown unificado**. En Marked hace prácticamente todo lo que hacen los demás procesadores, a la vez: CommonMark y GitHub Flavored Markdown, MultiMarkdown y las funciones de Kramdown están disponibles juntos. Dentro de Marked no cambias Apex a un modo CommonMark ni a un modo Kramdown aparte.

Consulta [Apex (beta)](Apex.html) para la sintaxis que Marked usa a diario, y la [wiki de Apex](https://github.com/ApexMarkdown/apex/wiki) para la documentación completa del proyecto original.

### Fortalezas [strengths-apex]

- **Un documento, varias variantes:** el código delimitado, las listas de tareas, el tachado y las tablas GFM conviven con notas al pie, abreviaturas, metadatos, listas de definiciones, matemáticas y listas de atributos.
- **Metadatos y citas:** se reconocen el front matter YAML, los encabezados MultiMarkdown `Key: Value` y los bloques de título de Pandoc. Los valores se pueden insertar con `[%key]`. Hay citas y bibliografías, incluidos los estilos Pandoc `[@key]` y MultiMarkdown `[#key]`.
- **Control de la salida:** listas de atributos en línea al estilo Kramdown (`{: #id .class}`), atributos al estilo Pandoc (`{#id .class}`), spans entre corchetes y divs delimitados.
- **Comodidades de Marked:** los callouts, Critic Markup y los marcadores de tabla de contenidos funcionan en la vista previa.

### Configuración [apex-configuration]

Apex tiene **opciones de configuración amplias**. Cuando Apex es el procesador predeterminado, abre **Configurar Apex** desde {% prefspane Processor %} para activar o desactivar funciones de sintaxis y para definir archivos de citas, el estilo de bibliografía, índices, tablas, callouts y opciones de accesibilidad. Esos ajustes solo se aplican a Apex. Consulta [Configuración de Apex](Apex_Configuration.html).

También puedes anular el procesador en cada documento con metadatos como `Processor: apex`.

### ID y encabezados manuales [apex-ids]

- Los ID de encabezado generados automáticamente son, por defecto, palabras **en minúsculas y separadas por guiones**, el mismo estilo general que GitHub. Otros formatos de ID están documentados en la página de la wiki de Apex sobre [Header IDs](https://github.com/ApexMarkdown/apex/wiki/Header-IDs).
- Los ID de encabezado manuales pueden usar la forma final de MultiMarkdown, `## Headline Text [my-id]`, o formas de atributo como `## Headline Text {#my-id}` y `## Headline Text {: #my-id}`.

### Cuándo elegir otra cosa [when-to-pick-something-else-apex]

Elige un procesador de una sola variante cuando necesites su comportamiento más estrecho y no quieras el conjunto combinado de funciones de Apex. Para la coincidencia más cercana solo con el analizador actual de GitHub, usa **CommonMark (GFM)**. Para un motor Markdown clásico con un conjunto de extensiones más pequeño, usa **Discount**.

---

## MultiMarkdown (v5) [multimarkdown-v5]

**Ideal para:** prosa larga, escritura académica o técnica, y cualquier cosa que dependa de **metadatos**, **citas** y funciones **específicas de MultiMarkdown**.

Marked incluye **MultiMarkdown 5** (consulta la [guía de usuario de MultiMarkdown](https://fletcher.github.io/MultiMarkdown-5/) para la documentación original). Para las funciones de v6 y v7, usa Apex.

### Fortalezas [strengths]

- **Documentos narrativos y con muchas referencias:** las notas al pie, la bibliografía y las citas, y las tablas son de primera clase.
- **Metadatos:** bloques de metadatos estándar de MultiMarkdown (encabezados `Key: Value`), más **transclusión** y otras comodidades de MMD descritas en la guía v5.
- **Sustitución de metadatos:** las claves de los metadatos se pueden insertar en el cuerpo con un reemplazo del estilo `[%key]`, para que títulos, nombres de autor y valores similares sigan sincronizados con el encabezado.
- **Tablas, imágenes y referencias cruzadas:** alineadas con las funciones documentadas para MultiMarkdown 5.

### ID y encabezados manuales [ids-and-manual-headings]

- Los ID de encabezado se **normalizan** de un modo que suele producir slugs **en minúsculas y concatenados** (sin espacios: las palabras van juntas).
- Para los **ID de encabezado manuales**, MultiMarkdown usa la forma `## Headline Text [my-id]` (el identificador entre corchetes después del texto del encabezado).

### Cuándo elegir otra cosa [when-to-pick-something-else]

Si quieres funciones de MultiMarkdown **y** listas de tareas al estilo GitHub o listas de atributos de Kramdown en el mismo documento, empieza por **Apex**. Si necesitas listas de tareas **de GitHub** y el comportamiento exacto del analizador actual de GitHub, prefiere **CommonMark (GFM)**. Si necesitas **clases e ID HTML detallados** en elementos arbitrarios, considera **Kramdown**.

---

## Kramdown [kramdown]

**Ideal para:** documentos en los que quieres **control preciso de la salida HTML**: **clases**, **ID** y atributos personalizados, para que tu CSS pueda apuntar a bloques y spans concretos.

La [referencia de sintaxis de kramdown](https://kramdown.gettalong.org/syntax.html) es la guía autorizada.

### Fortalezas [strengths-2]

- **Mayormente compatible** con los hábitos de estilo MultiMarkdown para el Markdown cotidiano, y añade sus propias extensiones.
- **Listas de atributos en línea y de bloque (IAL):** adjunta `{: #id .class key="value"}` a párrafos, encabezados, bloques de código, enlaces, imágenes y más. Ideal para sitios de estilo Jekyll y hojas de estilo personalizadas.
- **ID de encabezado:** kramdown normaliza los ID de encabezado generados automáticamente a palabras **en minúsculas y separadas por guiones** (por ejemplo, `my-section-title`). Para **ID manuales**, usa la forma `{#id}` después del texto del título; por ejemplo, en Setext: `My Section {#my-section}` y luego el subrayado, o en ATX: `# My Section {#my-section}` (consulta los [headers](https://kramdown.gettalong.org/syntax.html#headers) de kramdown para la colocación exacta y las reglas IAL).
- **Listas de definiciones, notas al pie, tipografía inteligente, bloques de matemáticas:** un conjunto amplio de funciones para flujos de publicación que necesitan más que Markdown «simple».

### Cuándo elegir otra cosa [when-to-pick-something-else-2]

Si quieres las listas de atributos de Kramdown **y** listas de tareas de GitHub o metadatos de MultiMarkdown en el mismo documento, empieza por **Apex**. Si dependes de la sustitución de metadatos **solo de MultiMarkdown** (`[%key]`) o de flujos de citas específicos de MMD, **MultiMarkdown** puede encajar mejor. Para **README y documentación de repositorio** que deban coincidir con GitHub en línea, **CommonMark (GFM)** suele estar más cerca.

---

## CommonMark (GitHub Flavored Markdown / cmark-gfm) [commonmark-github-flavored-markdown-cmark-gfm]

**Ideal para:** **archivos README**, **descripciones de issues o PR** y **documentación de proyecto** que deban coincidir lo más posible con el **comportamiento actual de Markdown de GitHub**.

Marked usa un motor orientado a **GFM** (cmark-gfm). La especificación formal es la [GitHub Flavored Markdown Spec](https://github.github.com/gfm/), construida sobre [CommonMark](https://commonmark.org/).

### Fortalezas [strengths-3]

- **La coincidencia más cercana con GitHub:** las tablas, el tachado, los elementos de lista de tareas, los bloques de código delimitados con etiquetas de lenguaje y los autolinks se comportan como el renderizado moderno de GitHub.
- **Análisis inequívoco:** CommonMark define con precisión la precedencia de bloques e inline y las reglas de listas. En algunos casos límite es más estricto que el comportamiento «clásico» de Markdown.pl, pero **más predecible** una vez conoces las reglas.
- **Práctico con texto ajustado:** las reglas de párrafos y listas están pensadas para funcionar bien con prosa ajustada de forma rígida (consulta las secciones de la especificación sobre continuaciones perezosas y listas).

### ID de encabezado [header-ids]

Los anclajes de encabezado generados automáticamente suelen estar **en minúsculas y separados por guiones**, en línea con el slugging habitual de GitHub.

### Cuándo elegir otra cosa [when-to-pick-something-else-3]

Si quieres Markdown al estilo GitHub **y** metadatos de MultiMarkdown, citas o listas de atributos de Kramdown, empieza por **Apex**. GFM por sí solo no reproduce esos flujos. Para libros, tesis o metadatos extensos, usa **MultiMarkdown** o **Kramdown** según corresponda.

---

## Discount [discount]

**Ideal para:** un procesador **rápido, escrito en C**, que sigue el **Markdown clásico** y un conjunto de funciones **GitHub más antiguo**. Útil cuando quieres un comportamiento más cercano al **Markdown original**, más tablas, notas al pie y extensiones relacionadas, sin el libro de reglas completo de CommonMark.

Sitio del proyecto: [Discount](https://www.pell.portland.or.us/~orc/Code/discount/).

### Fortalezas [strengths-4]

- **Tablas al estilo PHP Markdown Extra** y muchas extensiones (notas al pie, código delimitado cuando está activado, etc.; consulta la [especificación Discount GFM](Discount_GFM_Spec.html) de Marked para ver qué activa Marked).
- **Extras opcionales de «GitHub»** en Discount original (por ejemplo, listas de casillas cuando se compila con las opciones adecuadas); Marked documenta la combinación que incluye en la página de especificación de Discount.
- **Tipografía al estilo SmartyPants** y otras comodidades descritas en el sitio de Discount (aunque todos los procesadores incluidos ofrecen funciones de tipografía).
- Filosóficamente cercano al **Markdown de John Gruber** más extensiones prácticas, en lugar del conjunto completo de pruebas de CommonMark.

### Cuándo elegir otra cosa [when-to-pick-something-else-4]

Si quieres Markdown clásico más el conjunto de funciones más amplio de los demás procesadores, empieza por **Apex**. Para una **paridad exacta con el github.com de hoy**, prefiere **CommonMark (GFM)**. Para **metadatos y citas de MultiMarkdown**, usa **MultiMarkdown**.

---

## Comparación rápida [quick-comparison]

| Criterio | Apex | MultiMarkdown | Kramdown | CommonMark (GFM) | Discount |
|--------|------|---------------|--------|------------------|----------|
| **Uso principal** | Un procesador para documentos mixtos | Prosa, artículos, libros | HTML con estilo, sitios tipo Jekyll | README, documentos tipo GitHub | MD clásico + extensiones |
| **Citas / metadatos** | Fuertes, incluidos los estilos MMD y Pandoc | Fuertes | Con otra sintaxis | No | No |
| **Estilo de ID de encabezado manual** | `## Title [id]`, `{#id}`, `{: #id }` | `## Title [id]` | `## Title {: #id }` (IAL) | Reglas de slug de la especificación y de GitHub | Ninguno |
| **ID de encabezado automáticos** | Minúsculas con guiones, por defecto | Minúsculas concatenadas | Minúsculas con guiones | Minúsculas con guiones | Minúsculas con guiones |
| **Atributos extra (clases/ID)** | IAL, spans y divs delimitados | Mecanismos MMD limitados | **IAL**, muy potentes | Limitados | Limitados |
| **Configuración** | Opciones amplias de Apex | Ajustes del procesador de Marked | Ajustes del procesador de Marked | Ajustes del procesador de Marked | Ajustes del procesador de Marked |

---

## Véase también [see-also]

- [Apex (beta)](Apex.html): sintaxis del procesador unificado que usa Marked
- [Configuración de Apex](Apex_Configuration.html): opciones de sintaxis, citas, índices y otras de Apex
- [Configuración: Procesador](Settings_Processor.html): procesador predeterminado y opciones relacionadas
- [Markdown Dingus](Markdown_Dingus.html): prueba los procesadores uno junto a otro en Marked
- [Procesador personalizado](Custom_Processor.html): conecta tu propia cadena de herramientas cuando haga falta
