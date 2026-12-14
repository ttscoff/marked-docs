# <%= @title %>

Book Mode turns the preview into pages you can turn like a book. Marked lays the document out with the same pagination it uses for paginated PDF export, so long lists, tables, and code blocks split cleanly across pages.

## Entering Book Mode [entering-book-mode]

Choose {% appmenu Preview, Book Mode %}. Choose it again, or press {% kbd esc %}, to return to the normal preview. If the Contents popover is open, {% kbd esc %} closes it first; press it again to leave Book Mode. Book Mode opens at the part of the document you were looking at, and leaving it scrolls the preview to the page you were reading.

Marked remembers whether Book Mode was on for each document and reopens it at the same place.

## Page layout [page-layout]

Pages are sized to fill the height of the window. When the window is wide enough for two pages, Marked shows a two-page spread; otherwise it shows one page. Resize the window and the book lays itself out again, keeping you on the same content. Changing the preview style or editing the file also re-lays out the book.

## Turning pages [turning-pages]

- Drag a page corner to curl the page, or click near a corner to turn it.
- Swipe left or right with two fingers on the trackpad.
- {% kbd right %}, {% kbd j %}, {% kbd space %}, {% kbd pgdn %}, or {% kbd down %}: Next page.
- {% kbd left %}, {% kbd k %}, {% kbd shift space %}, {% kbd pgup %}, or {% kbd up %}: Previous page.
- {% kbd shift right %} or {% kbd shift left %}: Forward or back five pages.
- {% kbd cmd right %}, {% kbd end %}, {% kbd cmd left %}, or {% kbd home %}: Last or first page.

Clicking a link to another place in the document, such as a footnote, heading, or cross-reference, turns to the page that contains it.

## Page bar and contents [page-bar]

The bar at the bottom of the window has first, previous, next, and last buttons, a row of page markers you can click to jump, and the current page number. **Contents** opens a list of headings with their page numbers; click one to go to that page.

## Selecting text [selecting-text]

Dragging on a page turns it, unless the drag starts on a link. Hold {% kbd cmd %} while dragging to select text instead, then copy it as usual.

## Limitations [limitations]

- Starting Reading Mode, Speed Read, Teleprompter, Deck, or Find leaves Book Mode, and turning Book Mode on ends Reading Mode, Speed Read, Teleprompter, and Deck and closes the Find bar.
- Book Mode is not available for Fountain screenplays or HTML documents.
- Very long documents can take a moment to lay out; Marked shows "Laying out pages" while it works.
