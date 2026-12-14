# <%= @title %>

Marked 3 is a different app from Marked 2. You still write somewhere else, and Marked still shows the document as you save. What changed is how far that preview can take a piece of writing: a long read, a book, a script read out loud, or a Word file.

This is the short list. The [full changelog](changelog.html) has every release since 3.0.

## Read it [read-it]

[Book Mode](Book_Mode.html) lays the preview out as a book you can turn, with a cover, a contents list, and a remembered place. It uses the same pagination as a paginated PDF, so the preview matches the export.

[Reading Mode](Reading_Mode.html) is for a long document. It keeps your place, focuses the current block, and saves highlights you can comment on and export.

[Teleprompter](Teleprompter.html) is for reading out loud. It switches to a large-type theme and a control bar, with play, pause, and rewind. [Follow Voice](Teleprompter.html#follow-voice) scrolls as you speak, and [recording](Teleprompter.html#recording) saves the take as an M4A.

[Deck](Deck.html) presents the preview as slides, with speaker notes, list builds, transitions, six themes, and Present on a second display. A [slide overview](Deck.html#overview), grouped by your `#` headings, lets you jump anywhere. Scroll to Edit can follow your edits through the deck.

## Hand it off [hand-it-off]

[Word](Working_With_DOCX.html) support was rewritten. Open a DOCX and Marked turns it into clean Markdown, with tracked changes as CriticMarkup. Export writes a DOCX with real Word styles, headers, and footers.

[Scrivener 3](Scrivener_Support.html) projects compile in Marked and update when you save. Marked does that work itself, without the external scripts Marked 2 relied on.

[CriticMarkup](CriticMarkup.html) was rewritten the same way. The preview can show the markup, the original, and the edited text, and the processing no longer depends on outside scripts.

## Put it to work [put-it-to-work]

[Custom Rules](Custom_Processor.html) run a processor, a shell command, or a text transform when a file matches a name, a path, or something in the text.

[Review a folder](Folder_Watching.html#review-a-folder) walks the files in a folder in order, with a sidebar and progress in the window title, and checks each one off as you go.

[Ask About Document](AI_Ask_About_Document.html) summarizes a document and answers questions about it with Apple Intelligence, on your Mac.

[EPUB export](EPUB_Export.html#designing-a-cover) can design a cover from a color, a gradient, a logo, or one full image, in any font installed on the Mac.
