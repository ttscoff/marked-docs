# <%= @title %>

Options in the {% prefspane Style %}:

![Settings: Style][1]

[1]: images/screenshots/preferences-Style.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Styles [styles]

Default style
: The style selected here will be loaded for all new windows, unless a [document-specific style is indicated in metadata](Per-Document_Settings.html) (e.g. "Marked Style: Grump").

Default preview font size (px)
: Blank uses the style's own size. A positive number sets the preview root font size in CSS pixels. Images stay the same size. Export and print do not use this size.

Manage Styles
: Opens the [Style Manager](Style_Manager.html) window. Add CSS files from your drive to have them appear in Style picker menus. Use the `Add New Style` button or drag CSS files to this window. Drag to reorder, and use the checkboxes to enable or disable Styles.

More Themes
: Open the online theme gallery to browse and install additional styles.

Track CSS changes
: When this is enabled, Marked will watch the current Style for disk changes, aiding in custom style editing and web development.

Additional CSS
: CSS added here is appended after the normal stylesheet for every theme. It is a partial overlay, not a full theme substitute.
: Marked rewrites selectors in this field (for example, print rules should use `body.mkprinting #wrapper …`). There is no size or validity gate --- see [Creating Custom CSS](Writing_Custom_CSS.html#additional-css-settings).
: This applies to all documents and all styles, including HTML export when styles are included. If you want to apply custom CSS to documents based on conditions, use Custom Rules under {% prefspane Processor %}.

### Math and Code [math-and-code]

Syntax highlighting
: Turn on highlight.js [syntax highlighting](Syntax_Highlighting.html) for code blocks.

Syntax theme
: The theme used for syntax highlighted code blocks. Available when **Syntax highlighting** is on.

Only if language specified
: Syntax highlighting will only be applied to fenced code blocks with a language specified.

Show line numbers in code blocks
: When syntax highlighting is on, display line numbers on highlighted blocks (with per-block `linenums` / `nolinenums` overrides).

MathJax
: Loads [MathJax](MathJax.html) for displaying MathML equations.

MathJax source
: Choose **Local** (bundled) or **CDN**. Available when **MathJax** is on.

KaTeX
: Loads [KaTeX](MathJax.html#katex) as an alternative to MathJax. Only one or the other may be selected.

Number equations
: If applicable, Marked will add figure numbers to rendered equations.

Equation numbers on
: Choose **Left** or **Right** for numbering. Available when **Number equations** is on.

AMS only
: If using MathJax, number only AMS equations. Available when **Number equations** is on.

Advanced MathJax configuration (JSON)
: Click **Advanced Configuration** to open a sheet for custom MathJax configuration. See [MathJax](MathJax.html).

Pan and zoom diagrams
: When Mermaid diagrams are present, enable zoom with {% kbd cmd %}-scroll and pan by clicking and dragging.

Render fenced SVG
: Draw ```svg code blocks as images. Turn this off to show the SVG source.

### Layout and Typography [layout-and-typography]

Style verbatim (code) blocks as poetry
: If checked, tab-indented, fenced or included code is displayed as poetry instead of a code block (no syntax highlighting, and special styling depending on the theme).

Allow themes to wrap text inside code blocks
: If checked, themes are allowed to cause wrapping within `pre>code` blocks. If unchecked, horizontal overflow will always scroll.

Always wrap code
: Force code blocks to wrap regardless of theme settings (overrides theme wrapping behavior).

Detect and style RTL text
: Detect the language of each element and set its text direction to right-to-left (RTL) when needed.

Enable Outline for extensions
: Automatically turn on Outline mode for files with listed extensions.

Use APA Style
: Use APA style outlines instead of the default Decimal format.

Surround footnote markers with square brackets
: If checked, use the default MultiMarkdown formatting for footnote markers ([1]). Uncheck to strip square brackets.

Generate typographically correct quotes and punctuation
: Use SmartyPants for smart quotes, ellipses conversion, and other typography features (MultiMarkdown).

Prevent widows in headlines and paragraphs
: Forces a non-breaking space between the last two words of headlines and paragraphs to prevent single words from wrapping to a new line.

Auto-hyphenate in paragraphs
: Allow words to break with hyphenation automatically.

Limit text width in Preview to
: Set a maximum width for the body of the preview.

Maximum text width (pixels)
: The preview body width, in pixels, when **Limit text width in Preview to** is on.
