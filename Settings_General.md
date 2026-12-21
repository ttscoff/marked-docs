# <%= @title %>

Options in the {% prefspane General %}:

![Settings: General][1]

[1]: images/screenshots/preferences-General.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Status Bar [status-bar]

Show Style picker
: Shows the style picker in the bottom bar of the preview window.

Show word count
: Show word count (and statistics button) in the bottom bar of the preview window.

Show character count instead
: The counter in the status bar shows characters instead of words. This option is available when **Show word count** is on.

Word count excludes:
: Word count calculations can ignore any combination of:

- **Footnotes/Citations**
- **Blockquotes**
- **Indented code blocks** (fenced code blocks are always excluded)
- **Image captions**

### Shortcuts [shortcuts]

Click the shortcut field to record a hotkey combination that triggers an event:

Activate Marked
: Switch to Marked when this hotkey is pressed in any application.

Raise first window
: Raise the frontmost (last active) Marked preview window to the foreground without leaving the current application.

Open Action Palette
: Open the [Quick Actions](Quick_Actions.html) command palette while Marked is active. This shortcut applies to {% appmenu File, Quick Actions… %} and works only within Marked (not from other applications).

Reset Alerts
: Restore any alert dialogs you have previously dismissed so they can appear again.

### Window [window]

Restore open documents when launching Marked
: When enabled, Marked reopens the documents that were open when you last quit. Turn this off to start with no windows. This setting is Marked-specific and independent of the Dock option **Close windows when quitting an application**.

Return focus to previous app
: When enabled, if a raise/bring-on-update action causes Marked to take foreground focus, keyboard focus is returned to the app that was frontmost before the update (such as your text editor). When disabled, Marked never performs this focus handoff. If Marked does not become frontmost, this option has no effect.

Bring updated document to front
: When a preview is updated, select its tab or order its window to the front **within Marked only**. If another application is frontmost (e.g. your text editor), Marked stays in the background — the correct tab is selected so it is ready when you switch back to Marked. To pop the preview above all applications without activating Marked, use **Raise window on update** instead.

Raise window on update
: When a change is detected in a watched file, the preview window for that document will rise above other windows on your Desktop without activating Marked.

Translucent in background
: Fade the window when it's not focused. Use the **Window opacity** slider to set the opacity.

Disable memory-intensive features on large documents
: Disable some processor-intensive features such as collapsible headlines when documents are over 100k.

New documents open in
: Choose **Separate windows**, **Follow system** (the macOS tabbing setting), or **Tab in current window**. When using tabs, navigate with {% kbd cmd shift [/] %} and the [Quick Open panel](Quick_Open.html).

Use ⌘1–⌘9 to select styles
: Checked by default, so {% kbd cmd 1 %} through {% kbd cmd 9 %} select styles. Uncheck it to use {% kbd cmd 1 %} through {% kbd cmd 8 %} to switch to that tab (and {% kbd cmd 9 %} for the last tab) instead. Style shortcuts then start at {% kbd opt cmd 1 %}. See [Using ⌘1–⌘9 for Tabs](Style_Manager.html#cmd-number-tabs).

Files opened from Finder
: Choose what happens when you open a single Markdown file from Finder, the Dock, or Open With. **Follow "New documents open in"** (the default) opens it in a new window or tab, as above. **Replace the frontmost document** swaps the file into the frontmost Marked window instead, so reviewing many files from Finder does not pile up windows or tabs. The replacement still appears in the History menu, and you can step back with {% kbd cmd [ %}. Opening several files at once, opening a file that is already open, and opening files from within Marked (such as with [Quick Open](Quick_Open.html)) behave as usual. See also [Browsing a folder of files](Document_Navigation.html#browsing-a-folder-of-files).
