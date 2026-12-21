# <%= @title %>

Options in the {% prefspane Export %}:

(See [Exporting](Exporting.html) for more info)

![Settings: Export][1]

[1]: images/screenshots/preferences-Export.jpg @2x width=920px height=1031px class=preferencepane-scroll

### Export Profiles [export-profile]

Export profile
: Select a saved profile from the popup menu. Profiles store a complete set of export preferences for quick switching between workflows (for example, print PDF vs. web HTML). The current profile is updated when settings change. See [Export Profiles](Exporting.html#export-profiles).

New
: Create a new profile from the current settings.

Manage
: Open the profile manager to rename, duplicate, or delete profiles.

### Print and PDF [printpdf]

Disable links/highlights for PDF/Print
: Removes formatting (underline and color) from links when printing.

Include URL as text annotation
: When printing or exporting PDF, the URL for a link will appear after the linked text.

Embed images when copying HTML
: When enabled, copying HTML to the clipboard will scan for local images and Base64 encode them to include as data URLs in the source code.

Print background colors and images
: By default Marked will print/export with a white background. If you want to include background colors and images from custom themes, enable this option.

Include Reading Mode highlights
: Include saved reading highlights by default when printing or saving as PDF.

Show comments in Print/PDF
: Include CriticMarkup, Scrivener, Word, and Fountain comments as highlighted inline text when printing or exporting PDF. Footnotes already appear in the document body and are unchanged.

Prevent orphaned headlines
: This option prevents headlines for the next section from appearing at the bottom of a page without succeeding content.

Use first H1 as fallback title
: When using apps like Bear or the streaming preview, this option allows you to override the filename with the content of the first H1 in the document. If metadata for "title" is specified, that will always take precedence.

Add title to citations section
: Insert a heading before the reference list when the document does not already have one.

Title
: Heading text for the reference list. The default is References. This field is available when **Add title to citations section** is on.

Footnotes before citations
: Keep footnotes above the reference list. Turn this off to put the reference list first and the footnotes after it. This applies when Apex places the list automatically. The option is unavailable while **Footnotes at page bottom** is on.

Footnotes at page bottom
: Place footnotes at the bottom of the page they appear on, rather than at the end of the document. Paginated PDF and Book Mode use this placement. While it is on, **Footnotes before citations** and **Before footnotes** are unavailable.

Custom font size for export/print
: If set, all text will be scaled based on the point setting selected (defaults to a base of 10 points).

Export font size
: Point size used when **Custom font size for export/print** is on. The range is 8 to 24.

### Table of Contents [table-of-contents]

Print table of contents
: Include automatic table of contents in print/PDF.

Page break after
: Automatically break to a new page after an inserted Table of Contents. Available when **Print table of contents** is on.

TOC level H1 marker
: Choose the list marker for H1 entries in the table of contents. **TOC level H2 marker** through **TOC level H6 marker** set the marker for each deeper level. Levels past H6 use the H6 marker.

### Margins [margins]

Top margin
: Top print margin, in points. **Bottom margin**, **Left margin**, and **Right margin** set the other three sides.

### Headers and Footers [headers-and-footers]

Configure font, logo, header and footer fields, date and time formats, first-page inclusion, page number offset, and borders. Field placeholders include `%title`, `%logo`, `%page`, `%total`, `%date`, `%time`, `%h1`, `%h2`, and others.

See [Headers and Footers](Exporting.html#headers-and-footers) in [Exporting](Exporting.html) for placeholder reference and examples. See [Date and Time Formats](Exporting.html#dateandtimeformats) for `%date` and `%time` format codes.

Header/footer font
: Font used for headers and footers.

Header/footer font size
: Point size for header and footer text.

Header left
: Text or placeholders for the left side of the header. **Header center** and **Header right** set the other header fields. **Footer left**, **Footer center**, and **Footer right** set the footer fields.

Date format
: strftime-style format string for `%date` in headers and footers. The default is `%m-%d-%Y`. See [Date and Time Formats](Exporting.html#dateandtimeformats).

Time format
: strftime-style format string for `%time` in headers and footers. The default is `%I:%M %p`. See [Date and Time Formats](Exporting.html#dateandtimeformats).

Header on first page
: If unchecked, the first page will not print a header.

Footer on first page
: If unchecked, the first page will not print a footer.

Page number offset
: Used to adjust what number the page numbers start at. For example, if you have a table of contents on the first page and want the numbering to start on the second page, set the offset to -1. Page 2 will now be page 1 and the total pages will be adjusted accordingly.

Border below header
: Print a horizontal line below the header.

Border above footer
: Print a horizontal line above the footer.

Logo path
: Path to the image used for `%logo` in a header or footer.

**Restore Default Formats** is on the PDF export window, in Headers and Footers. It resets the date and time format strings to `%m-%d-%Y` and `%I:%M %p`.

### Page Breaks [page-breaks]

Replace horizontal rules with page breaks
: Turn horizontal rules in the document into page breaks. This also forces footnotes onto a new page.

Before footnotes
: Put footnotes, if any, on their own page at the end of the printed document. Unavailable while **Footnotes at page bottom** is on.

Before citations
: Start the reference list on a new page. A heading directly above the list stays with it.

Before H1s
: Use level 1 headers as section dividers, always starting them on a new page.

Before H2s
: Use level 2 headers as section dividers, always starting them on a new page.

Exclude first H1
: Ignore the first level-one headline in the document when using H1s as page breaks. This checkbox appears when **Before H1s** is on.

Show page breaks in preview
: Show a light dashed line where breaks are inserted with &lt;!\--BREAK\--&gt; syntax or by checking auto-break options in Export settings.
