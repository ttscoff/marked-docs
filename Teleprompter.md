# <%= @title %>

Teleprompter is a preview mode for reading a document out loud. It loads a built-in large-type theme, keeps the current line in a lighter band across the middle, and puts playback controls on the preview. The theme belongs to the mode. It does not appear in the style menu, and a custom style you installed under the same name is left alone.

## Entering Teleprompter [entering-teleprompter]

Choose {% appmenu Preview, Teleprompter %}, or right-click the preview and choose **Teleprompter**. Marked switches to the teleprompter theme and shows the control bar, paused at the place you were already reading. Play or Follow Voice starts the motion. Entering the mode does not jump to the top and does not go full screen.

Choose Teleprompter again, click the **X** on the control bar, or press {% kbd esc %} to leave. If you are typing in a text field, {% kbd esc %} stays with that field. Leaving restores the style you were using. Marked does not remember Teleprompter after you quit.

Teleprompter needs a preview that scrolls vertically. It is not available for HTML documents or horizontal layouts.

## Controls [controls]

The bar stays on the preview, including when the window toolbar is hidden.

- **Play / Pause** starts or holds everything that is live: the scroll, Follow Voice, and a recording. {% kbd space %} does the same. Holding the key does not keep toggling. Play brings back whatever was running before the pause. If nothing was running, Play starts the scroll.
- **Rewind** pauses the scroll, Follow Voice, and a recording, then jumps to the top. The recording stays paused so you can start the take again from the beginning. You stay in Teleprompter.
- **Record** captures your voice as an M4A. See [Recording](#recording).
- **Follow Voice** scrolls as you read. See [Follow Voice](#follow-voice).
- **−** and **+** slow down or speed up the scroll. The bar shows the speed in words per minute, and a stopwatch. While a take is open the clock follows the recording. Otherwise it follows the scroll and Follow Voice. Rewind sets the clock back to zero when you are not recording. The [Autoscroll](Autoscroll.html) keys change the same speed.
- **X** leaves Teleprompter.

## Follow Voice [follow-voice]

Follow Voice scrolls the preview as you read. It lives on the Teleprompter bar. Click the microphone and it turns red while Marked is listening. Read faster and the preview keeps up. Slow down, stumble, or stop, and it waits.

Play and Follow Voice do not run at the same time. Starting one stops the other. Click the microphone again to stop listening. That does not stop a recording. {% kbd space %} pauses the scroll, Follow Voice, and a recording together.

The first time, macOS asks for speech recognition and the microphone. Recognition stays on this Mac. If on-device recognition is not available for the current language, or no microphone is connected, Marked tells you and leaves Follow Voice off.

Timed pauses in the Markdown source are for the steady scroll. Follow Voice does not use them.

## Recording [recording]

The circle next to rewind records your voice while you read. The file is audio only, saved as an M4A.

Record opens settings before the take starts:

- **Microphone** is the system default, or one you pick.
- **Start with** is Autoscroll, Follow Voice, or nothing else. Nothing else waits until you press Play or turn Follow Voice on.
- **Countdown** is none, 3, 5, or 10 seconds. The count shows on the preview, then the take starts.
- **Save recording** asks where to put the file when you finish, or saves into a folder you choose.
- **Stop recording at the end of the script** finishes the take when the scroll or Follow Voice reaches the end. That option is on unless you turn it off.

While audio is being written, the button is a red square. Pause, and it becomes a dim red circle. Play, or {% kbd space %}, holds the scroll, Follow Voice, and the recording together, then brings them back. Turning Follow Voice off by itself leaves the recording going. Rewind pauses the take and jumps to the top, so you can read it again without throwing the audio away.

Click the record button again to finish. If you asked to be asked, choose where to save the M4A. Cancel that and Marked keeps the file and shows it in the Finder. A take with no audio is discarded, and Marked says nothing was recorded.

The stopwatch follows the recording while a take is open. It runs only while audio is being written, and rewind does not set it back to zero. When you are not recording, the clock follows the scroll and Follow Voice, and rewind sets it back to zero.

The first time you record, macOS asks for the microphone. Recording does not need speech recognition. Follow Voice is what needs it.

## Style and other modes [style-and-other-modes]

The style menu is dimmed while Teleprompter is on, and style changes are ignored. Your document's saved style is unchanged, so export uses that style again after you leave. Printing while Teleprompter is on uses the teleprompter theme, because that is the preview on screen. Leave the mode first when you want the usual style on the page.

Starting Teleprompter turns off Book Mode, Reading Mode, Speed Read, and Deck. Turning any of those on leaves Teleprompter.

If [CriticMarkup](CriticMarkup.html) is enabled, Teleprompter shows the Edited view and hides the Markup, Original, and Edited bar. Leaving restores the view you were using. That temporary choice is not saved as your CriticMarkup setting.

## Pauses in the script [pauses-in-the-script]

You can still insert timed pauses in the Markdown source. When that point reaches the middle of the screen, scrolling waits for the number of seconds you set. See [Autoscroll pauses](Special_Syntax.html#pauses).
