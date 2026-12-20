# <%= @title %>

Options in the {% prefspane Apps %}:

(See [Additional App Support](Additional_Application_Support.html))

![Settings: Apps][1]

[1]: images/screenshots/preferences-Apps.jpg @2x width=689px height=1031px class=preferencepane-scroll

### External Editors [external-editors]

Text editor
: Select a text editor to receive the current document when you type {% kbd cmd E %}.

Links to text files should open in
: Determine Marked's behavior when a link clicked in a preview window leads to a local text file.

Edit new files automatically
: When using the "New File" command, this option will automatically open the created file in your chosen external editor.

Image editor
: Select an application to open when a local image is right clicked and "Edit image" is selected.

Image annotation/markup editor
: Select an application to open when a local image is right clicked and "Annotate image" is selected.

If no editor is chosen, Marked presents a menu of installed applications when you edit or annotate. The menu includes common Markdown, image, and annotation tools found on your Mac, an **Other…** option to pick any app from `/Applications`, and **Always use this app** (enabled by default) to save your choice as the default. Use the clear button (circle with an X) next to each Choose control in {% prefspane Apps %} to remove a selection and return to the picker.

### Application-Specific Settings [application-specific-settings]

Show comments and annotations by default
: If checked, annotations made in Scrivener, Fountain, Word, and CriticMarkup documents will show up highlighted in the preview. Uncheck to hide completely. These can also be toggled while reading a document from the {% appmenu Gear, Proofing ({{ctrl}}{{cmd}}C)%} menu.
: When comments are enabled, comments and footnotes will appear in a sidebar. Hovering over a comment will point to where it occurs in the document.

#### Hookmark [hookmark]

Resolve hook:// urls in images/links
: Marked can read URLs created by Hookmark, resolving them to their path on disk.

#### Leanpub/GitBook [leanpubgitbook]

Enable Leanpub support
: Interpret files named `Book.txt` as index files and handle special Leanpub syntax.

Enable GitBook support
: Interpret files named `SUMMARY.md` as index files for GitBook documentation.

#### DocC [docc]

[(Info on DocC Support)](DocC_Support.html)

Resolve DocC image references
: Inside a `.docc` documentation catalog, resolve extensionless `![](ImageName)` references to images in the catalog `Resources` folder, including `~dark` and `@2x` variants.

Resolve dark and @2x image variants
: For local images with a file extension (`images/icon.png`), detect companion `~dark` and `@2x` files in the same folder and emit responsive `<picture>` markup. Works in any Markdown or HTML document, not only DocC catalogs. See [Image Variants](Image_Variants.html).

#### MarsEdit [marsedit]

Include post title as H1 Headline
: Use the title of the selected post as a Markdown header.

Show metadata as table
: When enabled, metadata such as categories and titles will be displayed as a Markdown table in the preview.

#### Folders [folders]

Only preview these extensions
: When opening a folder, Marked will look for the most recently changed document, defaulting to extensions such as `md`, `mmd`, and `html`.

Folder preview extensions
: The extensions Marked looks for when opening a folder. Available when **Only preview these extensions** is on. The list here overrides the default.

#### Scrivener [scrivener]

[(Info on Scrivener Support)](Scrivener_Support.html)

Include document titles as headlines
: Parse the title of pages and nested pages to create hierarchical Markdown headers.

Add compile metadata when missing
: When a Scrivener project has no `metadata` document or existing MultiMarkdown header, prepend Title and Author from the project's compile settings (`Settings/compile.xml`).

Open .scriv files in Scrivener when opened in Marked
: When a Scrivener document is opened in Marked, automatically open it in Scrivener as well.

Assume Markdown formatting
: Treat binder documents as Markdown authored in Scrivener (typed lists, tables, fences, blank lines between paragraphs) rather than Scrivener rich-text structure alone.

Treat Scrivener returns as
: How to interpret Return in Scrivener when converting to Markdown. **Automatic** follows **Assume Markdown formatting**: soft line breaks when Markdown is assumed, paragraph breaks when it is not. **Soft line breaks (join lines)** merge consecutive Returns into soft breaks inside a paragraph (a blank line starts a new paragraph; subject to **Retain line breaks in paragraphs**). **Paragraph breaks (keep separate)** keep each Return as a Markdown paragraph. Pipe tables and fenced code blocks are unaffected.

#### Word [word]

[(Info on Microsoft Word)](Microsoft_Word.html)

Convert change tracking ↔ CriticMarkup
: If enabled, change tracking in Word documents will be converted to CriticMarkup when imported, and CriticMarkup will be converted to Word change tracking when exporting DOCX files.

Custom Word Styles folder
: Click **Open Custom Word Styles Folder…** to open the folder where Marked looks for custom DOCX export styles (`~/Library/Application Support/Marked/Custom Word Styles/` on Direct and Setapp builds). On the Mac App Store build, Marked may ask for access first, then remembers that folder. See [Working with DOCX](Working_With_DOCX.html#adding-custom-export-styles).

#### Tree Outliner [tree-outliner]

[(Info on Tree Outliner)](Tree_Outliner.html)

Headings through level
: The document title is heading 1. Outline levels continue as headings through this level, and deeper nodes become nested lists. Notes become paragraphs. Used when **Tree Outliner outlines** is off under **Embed as Mermaid mind maps**.

#### Mind Maps and Outlines [MindMapsOutlines]

Embed as Mermaid mind maps:
: Each checkbox controls one included format. When **on**, the included file is converted to a Mermaid mind map diagram (tidy-tree layout). When **off**, Marked uses the alternative for that format.
: **Mind maps (iThoughts)** — iThoughts X (.itmz), MindManager (.mmap), FreeMind (.mm). If on: Mermaid mind map. If off: iThoughts embeds its preview image; MindManager and FreeMind convert to nested Markdown lists.
: **FerventMind files** (.fvmd). If on: Mermaid mind map. If off: the map's `preview.png`. See [FerventMind](FerventMind.html).
: **OPML files** (.opml). If on: Mermaid mind map. If off: nested Markdown list.
: **OmniOutliner outlines** (.ooutline). If on: Mermaid mind map. If off: nested Markdown list (or checklist where applicable).
: **Bike outlines**. If on: Mermaid mind map. If off: nested Markdown list. See [Bike](Bike.html).
: **Tree Outliner outlines** (.treeoutline). If on: Mermaid mind map. If off: Markdown headings and lists. See [Tree Outliner](Tree_Outliner.html).

#### Markdownifier [markdownifier]

Use inline links
: After converting a web page to Markdown, convert reference-style links to inline `[text](url)` format.
