# <%= @title %>

Deck turns a Markdown document into slides in the preview. Breaks, speaker notes, and builds use the same syntax as Deckset and Pandoc. Marked still runs the document's current processor, including a custom processor. The deck theme belongs to the mode. It is not in the style menu, and the document's style returns when you leave.

## Entering Deck [entering-deck]

Choose {% appmenu Preview, Deck %}. If a file begins with `deck: true` and that document has no saved choice, it opens in Deck. A choice you already made for the document wins over the file. `deck: false` keeps Deck off only when there is no saved choice.

Marked remembers whether Deck was on, which slide you were on, and whether you turned on [Scroll to Edit](#deck-scroll-to-edit) for the deck, for each document. The slide is remembered by the line where it starts. If you quit during Present, the next launch opens in rehearsal, not in Present.

Deck is unavailable for an HTML preview. If the deck theme cannot be loaded, Deck stays off and the status bar says the deck theme could not be loaded.

Choose **Deck** again, or click **Exit** on the band, to leave. If Present is running, it ends first. Leaving restores the document style and enables the style menu.

## Rehearsal [rehearsal]

The preview shows one slide in a 16:9 frame, or 4:3 when the file says `ratio: 4:3`. The frame is letterboxed on a dark stage and scaled to fit. A band along the bottom shows **Deck**, the slide count (`3 / 12`), previous and next chevrons, an [overview](#overview) button, the theme and appearance menus, a play button for **Present**, and **Exit**. Hover over a button to see its name. Speaker notes for the current slide sit in that band and scroll. If the slide is taller than the frame, the band shows **Overflow**. The audience view does not.

The style menu is dimmed while Deck is on, and style changes are ignored. Your document's saved style is unchanged.

When the preview is first responder:

- {% kbd right %}, {% kbd down %}, {% kbd space %}, or {% kbd pgdn %}: next step, then the next slide.
- {% kbd left %}, {% kbd up %}, or {% kbd pgup %}: previous step. From the first step of a slide, this shows the previous slide fully built.
- {% kbd cmd left %} or {% kbd home %}: first slide.
- {% kbd cmd right %} or {% kbd end %}: last slide, fully built.
- {% kbd o %}: open the [slide overview](#overview). {% kbd o %} or {% kbd esc %} closes it again.
- {% kbd e %} and {% kbd shift E %}: next and previous slide with an edit, when [Scroll to Edit](#deck-scroll-to-edit) is on for the deck.
- {% kbd esc %} does not leave Deck.

Those keys keep their usual meaning while you are typing in the source editor or another text field.

If [CriticMarkup](CriticMarkup.html) is on, Deck shows the accepted text for the whole time the mode is on. Leaving restores the view you were using. That temporary choice is not saved as your CriticMarkup setting.

A save during rehearsal rebuilds the deck and stays on the slide that contains the stored line.

### Slide overview [overview]

Press {% kbd o %} or click the [overview](#overview) button on the band to see every slide as a tile, in the current theme and appearance. The slide you are on has its number highlighted. The arrow keys move the outline, {% kbd home %} and {% kbd end %} jump to the first and last tile, and {% kbd return %} or {% kbd space %} goes to the outlined slide. You can also click a tile. Press {% kbd o %} or {% kbd esc %}, or click outside the tiles, to close the [overview](#overview) without moving.

If at least two slides start with a level-1 heading (`# Title`), the [overview](#overview) groups the tiles into sections. Each section has a header with its heading text and slide count, and starts on a new row. Slides before the first `# ` slide sit in an unlabeled group at the top. Click a header to go to that section's first slide. Press {% kbd [ %} or {% kbd ] %} to move the outline to the previous or next section, and the up and down arrows carry on into the neighboring section. To get useful sections, use a `#` heading on the slide that opens each part of your talk, and use `##` or smaller on the slides inside it. A deck that puts `#` on every slide gets a header for every slide.

The [overview](#overview) works in rehearsal and in the presenter view, which has its own [overview](#overview) button. In the presenter view, choosing a slide moves the audience screen too. The audience screen never shows it.

### Scroll to Edit in a deck [deck-scroll-to-edit]

Choose **Scroll to Edit** from the preview's right-click menu or the menu bar while Deck is on to turn it on for the deck. After each save, the deck then jumps to the slide with the first edit, or the last edit if Settings reverses the diff order. Press {% kbd e %} to go to the next slide with an edit and {% kbd shift E %} to go back. Both wrap around at the ends. The slide you land on is shown fully built.

The deck uses the same edit markers as the normal preview. Turn on **Show all diff markers** in {% prefspane Preview %} to have a marker, and so a stop for {% kbd e %}, on every slide that changed. Scroll to Edit for the deck is separate from Scroll to Edit for the normal preview, and it is off by default. It is saved with the document, so it is still on when you open the file again. Edit markers are never drawn on a slide. In Present, the deck does not jump and {% kbd e %} does nothing.

## Present [present]

**Present** is the play button on the band, and in the Preview menu as **Present Deck**. The menu item is available only while Deck is on.

With two or more displays, the audience sees the frame on the other display, with no notes and no band. Your document window stays where it is and shows the notes, the next slide, a timer, and the slide count. On the last slide the next-slide area says **End**. The timer starts when Present begins. Click the timer to reset it. Click the audience frame or the next-slide thumbnail to advance. Clicking the notes does not advance.

With one display, the document window fills the screen with the audience frame. Notes, the band, and the timer hide. {% kbd esc %} leaves Present and returns to rehearsal. It does not leave Deck. {% kbd esc %} does nothing while a text field is focused.

If the audience display disconnects, the audience window closes and the presentation continues on the one display you still have.

A save during Present does not change what the audience sees. The presenter shows **Updated** when a new version is ready. Accept it to rebuild both views and stay on the slide that contains the stored line. Leaving Present applies a pending rebuild as you return to rehearsal.

## Themes and appearance [themes]

Deck has six themes: **Standard**, **League**, **Night**, **Solarized**, **Paper**, and **Dracula**. Each has a light and a dark appearance, and you choose the two separately. **Automatic** follows your Mac and changes with it, even during a presentation.

You can set them in four places. From strongest to weakest:

1. {% appmenu Preview, Deck Theme %} and {% appmenu Preview, Deck Appearance %}, or the two pop-up menus in the band while you rehearse. Marked remembers the choice for that document. Choose **Document Default** to clear it.
2. `theme:` and `appearance:` in the file.
3. **Default deck theme** and **Default deck appearance** in {% prefspane Preview %}.
4. Standard, with the appearance that follows your Mac.

The theme and the appearance are resolved on their own, so picking a dark appearance leaves the theme from the file alone. The old `theme: light` and `theme: dark` still work and mean Standard in that appearance. An `appearance:` line in the same file wins over them. A change applies at once to the preview and to the audience screen, and keeps you on the same slide.

## Writing slides [writing-slides]

A slide break is a line that is only `---`, with a blank line above and below, outside a fenced code block. A `---` without those blank lines stays a horizontal rule. Fenced code is never a break, a note, or a command. A document with no breaks is one slide. An empty slide is dropped.

Commands sit at the top of the file, one per line, with no blank line between them. A blank line ends the block. The same keys are read from YAML front matter when Marked has already removed that block.

| Command | Values |
|---|---|
| `deck` | `true` or `false` |
| `build-lists` | `true`, `false`, `all` (the same as `true`), or `notFirst` |
| `ratio` | `16:9` or `4:3` |
| `theme` | `standard`, `league`, `night`, `solarized`, `paper`, or `dracula` |
| `appearance` | `light`, `dark`, or `auto` |
| `transition` | `none`, `fade`, `push`, `cover`, `zoom`, `star`, or `cube` |

Values are compared without case sensitivity. An unknown value is ignored. Defaults are deck off unless the menu turned it on, lists not building, 16:9, the Standard theme, an appearance that follows the system, and no transition. A line with any other key ends the command block and stays in the slide.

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

A paragraph that starts with `^` is a speaker note. The caret and one following space are removed. Notes may sit anywhere in the slide and appear in that order. They are not part of the slide.

A line that is only `. . .` pauses before the next block. A line that is only `[.build-lists: notFirst]` (or `true`, `false`, or `all`) sets list building for that slide. The last such line on the slide wins, and the line is not shown. A line that begins with `[fit]` followed by a space scales that line to the width of the content column.

## Slide colors [slide-colors]

A slide can set its own colors with lines that are only a command in square brackets. The lines are not shown, and the last one for a key wins.

| Line | Effect |
| --- | --- |
| `[.alt]` | Uses the alternate palette of the current theme, so the slide stands out from the rest of the deck. Each theme has its own, in light and dark. |
| `[.background: #102030]` | Sets the slide's background. |
| `[.color: #ffffff]` | Sets the text color. |
| `[.accent: #ff8800]` | Sets the accent used for the rule under a title, bullets, links, and the quote bar. |

Colors are `#rgb` or `#rrggbb`. A value that is not a color is ignored. If you set a background without a text color, the text becomes white or near black, whichever is easier to read. The accent is never guessed, so a slide with only a custom background keeps the theme's accent, which may not read well on it. Explicit lines override the alt palette, so `[.alt]` with `[.accent: #00ff00]` is the alt colors with a green accent.

The colors apply to that slide only, including its tile in the overview and its preview in the presenter window. Lines inside a fenced code block are left alone.

## Transitions [transitions]

A transition animates the move from one slide to the next. Set one for the whole deck with `transition:` in the command block or front matter, and override it for one slide with a line that is only `[.transition: push]`. The line is not shown, and the last one on the slide wins. `[.transition: none]` turns transitions off for that slide.

| Name | Motion |
|---|---|
| `fade` | The old slide fades out to show the new one. |
| `push` | The new slide pushes the old one out to the left. |
| `cover` | The new slide slides in over the old one. |
| `zoom` | The old slide grows and fades while the new one settles in. |
| `star` | A star wipe. The new slide opens through a growing five-point star. Going back, the star closes over the slide you leave. A joke, but it works. |
| `cube` | The slide turns to the next one like a face of a cube. The frame pulls back so the turn fits, then moves back in. |

A slide's transition is the one used when you arrive at it. Going back plays the motion in reverse, using the transition of the slide you are leaving. Each takes about 0.4 seconds. Cube takes a little longer, so it can pull back and settle. List builds and pauses do not animate, and neither does entering Deck, a rebuild after a save, or jumping to a line. Both screens animate during Present. With Reduce motion turned on in System Settings, slides switch at once.

## Layout [layout]

Title-like slides are centered: one heading, or one heading plus one paragraph of 240 characters or fewer, a single blockquote, or a single image. Every other slide is top-aligned, with lists, code, and tables left-aligned.

Pictures and video stay inside the slide. An image or a clip on its own fills the frame without cropping, and one under a heading or beside a line of text takes the room that is left. Use a Markdown image tag for a picture. A video works the same way: when the file is a known video type (`mp4`, `m4v`, `mov`, `webm`, or `ogv`), `![](clip.mp4)` becomes a video player in Deck, and your Markdown stays as it is. An HTML `<video>` tag works too. A video is a build step. Move forward once to play it, and the next forward step stops it and moves on, so you never have to click the player. Moving back rewinds the clip, and a clip also stops when you leave its slide. In the presenter view the clip plays muted, and the next-slide area reads "Play video" before it starts. Keep the files in a folder next to the document and link them with relative paths.

When list building is on, items appear in source order. `notFirst` leaves the first item visible and builds the rest. A `. . .` pause is its own step, and a list after that pause still builds item by item.

## Other modes [other-modes]

Starting Deck turns off Book Mode, Teleprompter, Reading Mode, and Speed Read. Turning any of those on leaves Deck first.
