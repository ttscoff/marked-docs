# <%= @title %>

Marked can preview the same file with several built-in Markdown processors. Each one makes different tradeoffs between **writing workflow** (books, blogs, GitHub READMEs) and **output control** (IDs, classes, metadata). You choose the default in {% prefspane Processor %}; you can also override the processor per document.

If you want one processor that covers the features people usually pick the others for, start with **Apex**. It runs in unified mode in Marked, so a single document can use CommonMark and GitHub Flavored Markdown habits together with MultiMarkdown and Kramdown features. Apex also has extensive configuration options for syntax, citations, indexes, and related output.

This page summarizes how the built-in processors differ. For full syntax details, see [Apex (beta)](Apex.html) and the reference pages under **Help → Markdown Reference** (e.g. [MultiMarkdown v5 Specification](MultiMarkdown_v5_Spec.html), [Kramdown Specification](Kramdown_Spec.html), [CommonMark Specification](CommonMark_Spec.html), [Discount GFM Specification](Discount_GFM_Spec.html)).

---

## Apex (beta) [apex]

**Best for:** Most documents. Apex is the top choice when you do not want to give up one processor's syntax in order to use another's.

W> **Apex support in Marked is in beta.** Behavior may change as the integration matures.

Apex is a **unified Markdown processor**. In Marked it does pretty much everything the other processors do, all at once: CommonMark and GitHub Flavored Markdown, MultiMarkdown, and Kramdown features are available together. You do not switch Apex into a separate CommonMark mode or Kramdown mode inside Marked.

See [Apex (beta)](Apex.html) for the syntax Marked uses day to day, and the [Apex wiki](https://github.com/ApexMarkdown/apex/wiki) for the full upstream documentation.

### Strengths [strengths-apex]

- **One document, several flavors:** Fenced code, task lists, strikethrough, and GFM tables sit alongside footnotes, abbreviations, metadata, definition lists, math, and attribute lists.
- **Metadata and citations:** YAML front matter, MultiMarkdown-style `Key: Value` headers, and Pandoc title blocks are recognized. Values can be inserted with `[%key]`. Citations and bibliographies are supported, including Pandoc `[@key]` and MultiMarkdown `[#key]` styles.
- **Output control:** Kramdown-style inline attribute lists (`{: #id .class}`), Pandoc-style attributes (`{#id .class}`), bracketed spans, and fenced divs.
- **Marked conveniences:** Callouts, Critic Markup, and table-of-contents markers work in the preview.

### Configuration [apex-configuration]

Apex has **extensive configuration options**. When Apex is the default processor, open **Configure Apex** from {% prefspane Processor %} to turn syntax features on or off and to set citation files, bibliography style, indexes, tables, callouts, and accessibility options. Those settings apply only to Apex. See [Apex configuration](Apex_Configuration.html).

You can also override the processor per document with metadata such as `Processor: apex`.

### IDs and manual headings [apex-ids]

- Auto-generated heading IDs default to **lowercase, hyphen-separated** words, the same general style as GitHub. Other ID formats are documented on the Apex wiki page for [Header IDs](https://github.com/ApexMarkdown/apex/wiki/Header-IDs).
- Manual heading IDs can use MultiMarkdown's trailing form, `## Headline Text [my-id]`, or attribute forms such as `## Headline Text {#my-id}` and `## Headline Text {: #my-id}`.

### When to pick something else [when-to-pick-something-else-apex]

Choose a single-flavor processor when you need that processor's narrower behavior and do not want Apex's combined feature set. For the closest match to GitHub's current parser alone, use **CommonMark (GFM)**. For a classic Markdown engine with a smaller extension set, use **Discount**.

---

## MultiMarkdown (v5) [multimarkdown-v5]

**Best for:** Long-form prose, academic or technical writing, and anything that relies on **metadata**, **citations**, and **MultiMarkdown-specific** features.

Marked ships with **MultiMarkdown 5** (see the [MultiMarkdown User's Guide](https://fletcher.github.io/MultiMarkdown-5/) for the upstream documentation). For features from v6 and v7, use Apex.

### Strengths [strengths]

- **Narrative and reference-heavy documents:** Footnotes, bibliography/citations, and tables are first-class.
- **Metadata:** Standard MultiMarkdown metadata blocks (`Key: Value` headers) plus **transclusion** and other MMD conveniences described in the v5 guide.
- **Metadata substitution:** Keys from metadata can be inserted in the body with `[%key]`-style replacement so titles, author strings, and similar values stay in sync with the header.
- **Tables, images, and cross-references:** Aligned with the features documented for MultiMarkdown 5.

### IDs and manual headings [ids-and-manual-headings]

- Heading IDs are **normalized** in a way that tends to produce **lowercase, concatenated** slugs (no spaces — words run together).
- For **manual header IDs**, MultiMarkdown uses the form: `## Headline Text [my-id]` (the bracketed identifier after the heading text).

### When to pick something else [when-to-pick-something-else]

If you want MultiMarkdown features **and** GitHub-style task lists or Kramdown attribute lists in the same document, start with **Apex**. If you need **GitHub-flavored** task lists and the exact behavior of GitHub’s current parser, prefer **CommonMark (GFM)**. If you need **fine-grained HTML classes/IDs** on arbitrary elements, consider **Kramdown**.

---

## Kramdown [kramdown]

**Best for:** Documents where you want **precise control over HTML output** — custom **classes**, **IDs**, and attributes, so your CSS can target specific blocks and spans.

The [kramdown syntax reference](https://kramdown.gettalong.org/syntax.html) is the authoritative guide.

### Strengths [strengths-2]

- **Mostly compatible** with MultiMarkdown-style habits for everyday Markdown, while adding its own extensions.
- **Inline and block attribute lists (IALs):** Attach `{: #id .class key="value"}` to paragraphs, headers, code blocks, links, images, and more --- ideal for Jekyll-style sites and custom stylesheets.
- **Header IDs:** kramdown normalizes auto-generated header IDs to **lowercase, hyphen-separated** words (e.g. `my-section-title`). For **manual IDs**, use the `{#id}` form after the headline text — e.g. Setext: `My Section {#my-section}` then the underline, or ATX: `# My Section {#my-section}` (see kramdown’s [headers](https://kramdown.gettalong.org/syntax.html#headers) for exact placement and IAL rules).
- **Definition lists, footnotes, smart typography, math blocks:** Rich feature set for publishing pipelines that need more than "plain" Markdown.

### When to pick something else [when-to-pick-something-else-2]

If you want Kramdown's attribute lists **and** GitHub task lists or MultiMarkdown metadata in the same document, start with **Apex**. If you rely on **MultiMarkdown-only** metadata substitution (`[%key]`) or MMD-specific citation workflows, **MultiMarkdown** may be a better fit. For **README and repo docs** that must match GitHub online, **CommonMark (GFM)** is usually closer.

---

## CommonMark (GitHub Flavored Markdown / cmark-gfm) [commonmark-github-flavored-markdown-cmark-gfm]

**Best for:** **README files**, **issue/PR descriptions**, and **project documentation** that should match **GitHub's current Markdown behavior** as closely as possible.

Marked uses a **GFM**-oriented engine (cmark-gfm). The formal spec is the [GitHub Flavored Markdown Spec](https://github.github.com/gfm/), built on [CommonMark](https://commonmark.org/).

### Strengths [strengths-3]

- **Closest match to GitHub:** Tables, strikethrough, task list items, fenced code blocks with language tags, and autolinks behave like modern GitHub rendering.
- **Unambiguous parsing:** CommonMark defines block/inline precedence and list rules precisely — stricter in some edge cases than "classic" Markdown.pl behavior, but **more predictable** once you learn the rules.
- **Practical for wrapped text:** Paragraph and list rules are designed to behave well with hard-wrapped prose (see the spec's sections on lazy continuations and lists).

### Header IDs [header-ids]

Auto-generated heading anchors are typically **lowercase and hyphen-separated**, consistent with common GitHub-style slugging.

### When to pick something else [when-to-pick-something-else-3]

If you want GitHub-style Markdown **and** MultiMarkdown metadata, citations, or Kramdown attribute lists, start with **Apex**. GFM alone does not replicate those workflows. For books, theses, or heavy metadata, use **MultiMarkdown** or **Kramdown** as appropriate.

---

## Discount [discount]

**Best for:** A **fast, C-based** processor that tracks **classic Markdown** and an **older GitHub-flavored** feature set — useful when you want behavior closer to **original Markdown** plus tables, footnotes, and related extensions without the full CommonMark rule book.

Project home: [Discount](https://www.pell.portland.or.us/~orc/Code/discount/).

### Strengths [strengths-4]

- **PHP Markdown Extra-style tables** and many extensions (footnotes, fenced code when enabled, etc. --- see Marked's [Discount GFM Specification](Discount_GFM_Spec.html) for what Marked enables).
- **Optional "GitHub" extras** in upstream Discount (e.g. checkbox lists when built with the right flags); Marked documents the combination it ships in the Discount spec page.
- **SmartyPants-style typography** and other conveniences described on the Discount site (though all included processors actually provide typography features).
- Philosophically close to **John Gruber's Markdown** plus practical extensions, rather than the full CommonMark test suite.

### When to pick something else [when-to-pick-something-else-4]

If you want classic Markdown plus the broader feature set of the other processors, start with **Apex**. For **pixel-perfect parity with today's github.com**, prefer **CommonMark (GFM)**. For **MultiMarkdown metadata and citations**, use **MultiMarkdown**.

---

## Quick comparison [quick-comparison]

| Concern | Apex | MultiMarkdown | Kramdown | CommonMark (GFM) | Discount |
|--------|------|---------------|--------|------------------|----------|
| **Primary use** | One processor for mixed documents | Prose, papers, books | Styled HTML, Jekyll-like sites | READMEs, GitHub-like docs | Classic MD + extensions |
| **Citations / metadata** | Strong, including MMD and Pandoc styles | Strong | Via different syntax | No | No |
| **Manual heading ID style** | `## Title [id]`, `{#id}`, `{: #id }` | `## Title [id]` | `## Title {: #id }` (IAL) | Spec / GitHub slug rules | None |
| **Auto heading IDs** | Lowercase hyphenated by default | Lowercase concatenated | Lowercase hyphenated | Lowercase hyphenated | Lowercase-hyphenated |
| **Extra attributes (classes/ids)** | IALs, spans, and fenced divs | Limited MMD mechanisms | **IALs** — very strong | Limited | Limited |
| **Configuration** | Extensive Apex options | Marked processor settings | Marked processor settings | Marked processor settings | Marked processor settings |

---

## See also [see-also]

- [Apex (beta)](Apex.html) — unified processor syntax used in Marked
- [Apex configuration](Apex_Configuration.html) — syntax, citation, index, and related Apex options
- [Settings: Processor](Settings_Processor.html) — default processor and related options
- [Markdown Dingus](Markdown_Dingus.html) — try processors side by side in Marked
- [Custom Processor](Custom_Processor.html) — plug in your own toolchain when needed
