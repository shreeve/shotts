# Changelog

What changed in each release of Shotts. The release script (docs/RELEASING.md) publishes that version's
section as the GitHub release notes and as the notes Sparkle shows in the update dialog, and
refuses to release a version that has no section here. Changes not yet released collect under
Unreleased, whose heading becomes the version's when it ships.

## 0.12.0 — Unreleased

Installing and updating Shotts now work the same way as in the author's other Mac apps. Capturing
and recording have not changed.

- A one-command installer: `curl -fsSL https://raw.githubusercontent.com/shreeve/shotts/main/install.sh | bash`
  installs the app and links the `shotts` command. End it with `| bash -s -- --uninstall` to
  remove both.
- Shotts comes as a disk image, `Shotts.dmg`: open it and drag Shotts to Applications. The
  installer, Homebrew, and in-app updates use the same file.
- Install Command-Line Tool… no longer shows once the installer has linked `shotts`.

## 0.11.1 — 2026-11-23

- Include Window Shadow works again: a clicked window comes with its whole shadow, at its full
  size. The shadow was cut off, and the window shrunk to make room for what was left of it.

## 0.11.0 — 2026-11-23

- Fast Desktop Switching, in the menu under Start at Login, on macOS 26.6 and later: a
  three-finger swipe or Control-Left/Right moves one desktop at once, without the slide. It
  uses Accessibility, asked when you turn it on if Shotts does not have it yet, and runs only
  while Shotts does. It comes from noswoosh by Max Mathys; turn noswoosh off to use it.

## 0.10.1 — 2026-11-18

- Typing the words of an arrow with text, the caret stays at the end of the words. With the
  editor showing the picture smaller than its full size, it could sit a line below them and
  off to one side whenever a line neared the edge of the picture.

## 0.10.0 — 2026-10-11

Scrolling capture:
- Memory at the largest picture is about a fifth of what it was (291 MB, not 1.4 GB), and the
  picture opens at once.
- A spinner, a typing indicator, or a status line in a sticky bar no longer breaks the capture,
  and a page with only a few lines on it is followed to its end.
- Shotts waits for the area's first frame before it scrolls, so the top is never lost; it speeds
  back up after slowing; and the pointer goes back where it was when it stops.
- A display change, or quitting, keeps what was captured and opens it.
- Pictures are in the display's own colors.

Recording:
- Keys never show typing: a key counts as a shortcut only with Control or Command; Option and
  Shift alone show only with keys that act on their own (arrows, Return, Tab, Escape, F-keys).
  A held key shows once.
- A Save or Copy chosen while the file is still being made finishes even if the window is
  closed, and Save never leaves a cut-off file under your name. Closing still asks until the
  recording has really been saved, copied, or dragged out.
- The quiet calibration tone plays only on a device's first recording with the Mac's sound,
  and again after a month, not every time; stopping no longer waits for it.
- Turning Keys on asks for Input Monitoring then, not over the recording. Recording without
  the microphone or keys after the alert leaves the app you were in at the front.
- The recording's last frames no longer catch the outline and drawings coming down.

Quitting and the hot keys:
- Quit asks before losing a recording still being finished or saved, words being typed into a
  new text, or a `shotts` recording's files; quitting during a scrolling capture opens it.
- A cancelled log-out no longer turns the quit question off.
- F10, ⇧⌘2, and their Option forms do nothing while a capture, recording, or scrolling capture
  is being set up or an alert is open, so an editor never lands in what is being captured.

The command line (`shotts`):
- Allow Command-Line Capture can no longer be turned on by a launch argument.
- Every request is checked in Shotts as well as in the tool, within bounds: `--delay` and
  `--duration` up to a day, `--width` 16 to 16384, at most 16 files, and `--fps` checked even
  with no file named. A request a script makes by hand can no longer crash Shotts.
- A tool that stops reading (Control-Z, a script reading only at the end) can no longer freeze
  Shotts.
- Files are made where nothing else can reach them and placed only once all are made; a
  default name never replaces an existing file but takes " 2", " 3"…
- `stop` works while a recording runs even with the switch off.
- New exit code 6 (`unavailable`) when Shotts is not installed or does not answer.
- `--audio system,mic` is gone: use `both`.
- `shotts` opens the Shotts it is inside, and window titles with control characters print safely.
- F10 and `shotts` wait for each other instead of capturing each other's windows; F10 stops a
  `shotts` countdown, and beeps while a request is otherwise busy.

Smaller and safer builds:
- The app is 10% smaller and `shotts` 38% smaller.
- A debug build is its own app, with its own permissions, so it can never lend the release's
  Screen Recording permission to another program.

## 0.9.2 — 2026-10-09

- ⇧⌘2 captures, in place of 0.9.1's ⇧⌘4, and Option-⇧⌘2 brings the last capture back, on any
  keyboard and with nothing to set up: no fn, as F10 needs on a top row that controls the Mac,
  and no turning off macOS's own ⇧⌘4. F10 works as before.

## 0.9.1 — 2026-10-08

- ⇧⌘4 captures too, for a keyboard whose top row controls the Mac, where F10 needs fn: turn
  macOS's own ⇧⌘4 off in System Settings › Keyboard › Keyboard Shortcuts › Screenshots, and
  Shotts answers it, and Option-⇧⌘4 brings the last capture back. Until then it stays macOS's,
  so the two never answer the same press. F10 works as before.

## 0.9.0 — 2026-10-07

- Closing a recording window asks "Delete this recording?" until the recording has been saved,
  copied, or dragged out; Cancel, or Escape, keeps it. Before, Escape after playing it deleted it.
- Quit asks first when it would lose something, saying what: an open capture with annotations or
  a crop, or an unsaved recording. With nothing to lose, it quits at once, as before.
- The pointer is always let go when Shotts stops scrolling, even when macOS refused the event
  tap that drops the mouse's own events; before, it could stay frozen.

## 0.8.5 — 2026-10-07

- Text starts where you click: the caret's foot is on the pixel clicked, rather than the text's
  top-left corner, which put the caret below and to the right of the click.

## 0.8.4 — 2026-10-05

- While Shotts scrolls a scrolling capture, the mouse is held: the pointer stays put and moving,
  clicking, or scrolling does nothing, so a nudge no longer sends the scrolling elsewhere and
  makes it give up. The keys still work, and the mouse comes back when scrolling stops: at the
  bottom, or after 30 seconds at most, with what it has.
- No haze on the "D" of Done: with keyboard navigation on, the button was focused as its panel
  opened, its focus ring drawn around the title. Nothing is focused now, and a ring goes around
  the whole button.

## 0.8.3 — 2026-10-05

- Scrolling capture no longer leaves a row blank. Browsers draw what scrolls into view a moment
  late, and the row first seen blank stayed blank; rows are now taken again until they have
  scrolled well up.
- A scrolling capture that backs up at the end no longer ends with rows from higher up.

## 0.8.2 — 2026-10-05

- Scrolling capture is Option during a drag, as recording is Command: the selection turns blue
  and reads "■ Scroll". Let go, and Shotts scrolls just that area to the bottom by itself and
  opens the picture. Dragging just the part that scrolls, a message list without its sidebar,
  is what makes a window with still parts come out right. F10 stops early.
- Shotts no longer bobs up and down when it cannot follow an area: it stops and lets you scroll.
- Option-click no longer starts a scrolling capture.
- Shorter picker hints: "Drag an area, or click a window or the desktop", "⌘ records video
  instead", the new ⌥ line, and the arrow keys last before Esc.
- F10 ends both a scrolling capture and a recording, and says so: the scrolling panel reads
  "Scrolling; F10 stops", and the recording bar's button "Stop (F10)".
- No arrow beside the crosshair. When what was under the pointer changed as F10 was pressed (a
  page loading, a list updating), the app in front put its arrow back until the mouse moved.

## 0.8.1 — 2026-10-05

- Scrolling capture scrolls by itself: Option-click a window, with the pointer on the part to
  scroll, and Shotts scrolls it to the bottom and opens the picture. Return stops early. It needs
  Accessibility, which macOS asks for the first time; until then you scroll yourself, as before.
- Option-click a window is the one way to start it: Option no longer changes a drag. The window's
  outline turns blue while Option is down.

## 0.8.0 — 2026-10-05

- Scrolling capture: hold Option as you let go of a drag, or Option-click a window, then scroll
  what is in it and press Return. Shotts stitches one tall picture as you scroll, keeps a sticky
  header or toolbar once, and opens it in the editor. Nothing scrolls by itself, and no new
  permission is asked for.

## 0.7.1 — 2026-10-05

- Keys shows shortcuts only: keys with Control, Option, or Command, and keys that act on their
  own, such as Return, Escape, and the arrows. Ordinary typing no longer shows, so what you
  type stays private.
- Shortcuts read as a sequence: those pressed within two seconds of each other join one line,
  such as `⌘I  ⌃K  ↩`, and the line stays five seconds after the last, long enough to read.

## 0.7.0 — 2026-10-05

- Click the desktop in the picker to capture the whole display; the outline shows it before you
  click.
- Command-click a window to record its area, or the desktop to record the whole display. The
  outline turns red while Command is down.
- Clicks and Keys, beside Microphone when a recording is set up: a yellow ripple where each click
  lands, and the keys you press shown near the bottom of the area, both recorded. Keys asks
  macOS for Input Monitoring the first time; no key ever shows while a password is typed.

## 0.6.6 — 2026-10-05

- The crosshair opens on the pointer. Pressing F10 with the pointer at rest could put it up to
  22 points away until the pointer moved: the picker's window animated in, and macOS reported
  the pointer's place scaled away from the screen's center while it did. It now appears at once.
- Shift snaps a line to 45° while you drag one of its ends to reshape it, as it does while you
  draw it.
- The command line's listener, when it stops, can no longer leave a thread behind that takes
  connections meant for the next one. Found as a rare hang in the tests; in the app the
  listener stops only when Shotts quits.

## 0.6.5 — 2026-10-05

- Start at Login, in the menu bar menu: Shotts starts when you log in, so it is in the menu bar
  after every restart. It is off until you turn it on, and System Settings › General › Login
  Items shows it too.

## 0.6.4 — 2026-10-04

- `--audio both` puts the Mac's sound and the microphone in the MP4; `system,mic` still works.

## 0.6.3 — 2026-10-04

- Recordings no longer look washed out in QuickTime and Safari. They were labeled with the TV
  standard's brightness curve (BT.709) while holding the screen's sRGB colors, so players
  lifted the darks and mid-tones into a faint gray film. They are now captured and labeled as
  sRGB, in the recording window's files and `shotts`' alike.
- The Mac's sound comes out as loud as it played. macOS hands it over quieter through some
  output devices (12 dB through a Studio Display); each recording now measures that with a
  tone too quiet to hear and puts it back in the files. The microphone is left as it was.

## 0.6.2 — 2026-10-04

- `shotts record --audio system`, `mic`, or `system,mic` puts sound in the MP4: the Mac's
  (recording a window, only its app's), the microphone, or both mixed. Without it there is no
  sound, and a GIF never has any.
- `shotts` alone shows its help, with the version at the top; `shotts version`, `-V`, `-v`, and
  `--version` show the version.

## 0.6.1 — 2026-10-04

- `shotts list` and `shotts --version` show Shotts' version when `shotts` is run from the PATH.
- `shotts record` says which file it is making and how far along, instead of going quiet after
  the recording stops.
- A GIF from `shotts record` is the size the area has on screen unless `--width` says otherwise,
  as in the recording window: a full-Retina GIF was four times the pixels and slow to make.
- Control-C in `shotts record` no longer warns of a data race; a second Control-C while the
  files are being made stops making them and keeps nothing.

## 0.6.0 — 2026-10-04

- `shotts`, a command line: `shotts shot`, `record`, `start`, `stop`, and `list` capture a
  window, a display, or part of either as PNG, JPEG, HEIC, MP4, or GIF, with a delay, a
  duration, a frame rate, a width, and JSON answers for scripts. A recorded window is followed
  wherever it goes. Turn on Allow Command-Line Capture in the menu first; Install Command-Line
  Tool… puts `shotts` in `/usr/local/bin`, and the Homebrew cask installs it.

## 0.5.3 — 2026-10-03

- Recording from the picker works: press Command while dragging and the selection turns red;
  letting go records. Letting go of Command no longer turns it back (it often comes a moment
  before the mouse); press Command again for a screenshot instead. Command presses always reach
  the picker now.

## 0.5.2 — 2026-10-03

- Holding Command as you let go of a drag records the area again: the picker could take a
  screenshot instead, though the selection showed red. Whenever it shows red, letting go records.

## 0.5.1 — 2026-10-01

- Hold Space while drawing a rectangle, ellipse, obscured area, crop, arrow, or line to move it
  with the pointer, as in the picker.
- Pressing on an annotation with a drawing tool selects it, and dragging moves it, instead of
  drawing a new one on top. The pen and highlighter still mark over anything, and an obscured
  area is drawn over by every tool but Obscure.
- In the picker, the arrow keys move the crosshair a pixel, or ten with Shift; while dragging,
  the corner. In the editor they now move the selection a pixel too, not a point.

## 0.5.0 — 2026-09-30

- Screen recording: hold Command as the drag ends to record the area. A small panel starts it,
  with or without the microphone; the menu bar item shows the time, and F10 or a click on it
  stops it. The recording opens in a window that saves, copies, or drags it out as an MP4
  (H.264, plays nearly everywhere) or an animated GIF, at the size, frame rate, and sound you
  choose, as many times as you like.
- While recording, a bar beside the area draws arrows and rectangles on it, in your editor
  style, each fading after four seconds, and pauses the recording, which then cuts straight on.
- The recording's window has a timeline that plays it and trims what the files keep: drag the
  bracket at either end.
- GIFs are made by Shotts' own encoder: one palette for the clip, flat colors kept exact, and
  blue-noise dithering, so gradients stay smooth and still areas stay still.
- Option-F10 keeps annotated work: a capture closed without annotations no longer takes the
  place of one with them.
- A new capture replacing the editor keeps the words you were typing in it.
- Option-F10 brings back a minimized editor.
- Picking an area and pressing Escape before the screen came up no longer leaves the screen
  being read behind the scenes.
- A capture, copy, or opened image that fails now beeps instead of doing nothing.
- Move to Applications copies the new Shotts in before it moves an old one to the Trash, and says
  the download goes to the Trash.
- The app is smaller: 3.8 MB instead of 5.8 MB, a 2.1 MB download instead of 2.7 MB.

## 0.4.0 — 2026-09-28

- Runs on macOS 14 Sonoma and later, where it needed macOS 27 before.

## 0.3.1 — 2026-09-28

- The download holds only Shotts itself: the zip no longer carries hidden file attributes from
  the Mac it was built on, which Finder would unpack onto the downloaded copy.

## 0.3.0 — 2026-09-28

- About Shotts, at the top of the menu bar menu and in the app menu: the icon, version,
  copyright, and a link to the project.

## 0.2.9 — 2026-09-28

- Opened from Downloads or anywhere but Applications, Shotts offers to move itself into
  Applications, puts the download in the Trash, and reopens from there, so installing without
  Homebrew is download, open, and one click. Not Now leaves it, and "Don't ask again" stops it.

## 0.2.8 — 2026-09-28

- A Line tool (L), after the arrows: a straight line in the chosen color and width, round at both
  ends. Shift snaps it to horizontal, vertical, or 45°, and a selected line can be reshaped by
  either end or moved by its middle, as arrows can.

## 0.2.7 — 2026-09-28

- Return starts a new line while typing, as Shift-Return and Option-Return do, and only
  Command-Return finishes (or a click elsewhere, or another tool), so a Return pressed out of
  habit no longer ends the words early. Escape still cancels.

## 0.2.6 — 2026-09-27

- The arrow keys nudge a selected annotation, a point at a time or ten with Shift.
- Option-Return starts a new line while typing, as Shift-Return does.
- With New Window per Capture off, a new capture replaces the editor in front, not the one
  opened last.

## 0.2.5 — 2026-09-27

- F10 no longer brings Shotts to the front, which pulled every open editor in front of what you
  were about to capture. The picker works over whatever app is in front; only a new capture's
  editor, or Option-F10, brings Shotts forward.
- The menu bar options are in the order a capture meets them: Show Magnifier, Dim Outside
  Selection, Include Window Shadow, Copy to Clipboard, New Window per Capture.
- A wide picture prints on a portrait page, turned onto it, as other apps print, so the Print
  window's preview looks as it should instead of short and wide with its page badge over the
  picture.

## 0.2.4 — 2026-09-27

- Return finishes typing, for text and for an arrow's words; Shift-Return starts a new line.
  Command-Return and a click elsewhere still finish too.
- Escape while typing cancels: new words go (a new arrow with text goes with its arrow), and
  words being edited come back as they were.
- Fewer choices, the same app: Trebuchet leaves the fonts (Open Sans is the one it stood in for;
  a remembered Trebuchet becomes Rounded), and the key hints simply show until the first drag,
  with no option to hide them.

## 0.2.3 — 2026-09-27

- New Window per Capture, in the menu bar menu: off (the default), a new capture takes the
  place of the open editor; on, each capture opens in a window of its own.
- The screen stays live while you capture: it goes on updating under the crosshair, windows keep
  their shadows, and the area is captured as it is when you release, so you can wait for
  something to appear. Shotts' own editors stay on screen and can be captured too. macOS may show
  its screen-recording indicator while you pick.
- The editor is an ordinary window: Copy, Save, drag out, and Print leave it open, and it closes
  when you close it, with no question. Option-F10, or Show Last Capture in the menu bar menu,
  brings the last capture back to the front, or reopens it as you left it if you closed it.
- After printing, the editor comes back to the front.
- The magnifier keeps its crosshair while you drag out an area, so the corner can be put on an
  exact pixel.
- The magnifier is one size, with an even dark frame on the left, top, and right, instead of side
  margins that grew and shrank with its label.

## 0.2.2 — 2026-09-26

- Print… opens the standard Print window, as other apps do, instead of a sheet squeezed into the
  editor's height with its options cut off.

## 0.2.1 — 2026-09-26

- The editor's bar is back. In 0.2.0 the picture's dark field was painted over it, hiding the
  tools, colors, fonts, undo, and Copy and Save (their keys still worked).

## 0.2.0 — 2026-09-26

A pass over the whole app for correctness, safety, and speed, and a new font.

- Open Sans joins the fonts for text: Droid Sans redrawn by its own designer, bundled with the
  app under the SIL Open Font License.
- The editor's window can be resized. The picture scales with it, proportions kept, up to its
  on-screen size; annotations scale along, stay editable, and export unchanged. A capture as big
  as the screen now opens inside it.
- Escape no longer closes an annotated capture without asking. Closing asks in a sheet, and words
  still being typed count.
- Copied, saved, and dragged pictures carry the capture's resolution (144 dpi from a Retina
  display), so they paste at their on-screen size instead of twice it, and keep a wide-gamut
  capture's colors.
- Obscure hides what it covers: coarser blocks of flattened color, on whole pixels.
- Undo takes back a whole callout, text edit, or move in one step. Command-Z while typing undoes
  the typing. Escape during a move puts it back.
- Editing words no longer hides them until the first keystroke, keeps the text in its place, and
  takes style changes made while typing. Changing one style of a selected annotation changes only
  that, and text is laid out again for a new font or size.
- Arrows can be reshaped by their head and tail, like arrows with text, and a short arrow can
  still be moved by its shaft. Arrows, highlighter strokes, and thin ellipses are selected where
  they are drawn on Retina captures.
- Dragging the picture out takes the words being typed with it, works from the first press while
  another app is in front, and leaves at most one file in the temporary folder.
- A click with the Crop tool clears the crop; the Text tool edits a text it clicks.
- A rectangle or ellipse thinner than its line is drawn solid instead of vanishing, and a short,
  thick arrow keeps a head wider than its shaft.
- The picker shows its crosshair only on the display the pointer is on, keys act there, and it
  cancels when another app comes to the front or the displays change.
- The editor keeps only the area you captured in memory, not the whole display it came from, and
  opens sooner: the capture is copied to the clipboard in the background.
- With several editors open, each gives focus back to the app its capture came from. F10 does
  nothing while a capture is under way, and the menu says when another app holds F10.
- A clicked window is captured at the resolution of the display it is on.
- The first capture shows only macOS's own permission prompt. Updates are checked once a day
  without a prompt of their own.
- Saved files are named with the time as the system writes it (`… at 10.12.34 AM.png`).
- Editing is smoother on large captures: drawing redraws only what changed, and an annotated 5K
  picture renders several times faster.

## 0.1.0 — 2026-09-26

The first milestone: the daily screenshot workflow.

- F10 pictures every display and opens an area selection over it: drag, Shift for a square,
  Space to move, Escape to cancel; or click a window, outlined as the crosshair passes over
  it, to capture just that window, whatever was covering it. A magnifier beside the pointer shows the pixels under the
  crosshair, the crosshair itself magnified over them, their color in hex, and the selection's size; Command-C copies the color. A
  list of the keys shows until the first drag. The capture goes to the clipboard as soon as
  it is taken. That, dimming outside a dragged selection, the magnifier, and the hints are
  options in the menu bar menu.
- Command-P prints the picture, scaled to fit one page.
- Installs with `brew install --cask shreeve/tap/shotts` and updates itself through Sparkle:
  Check for Updates… in the menu bar menu. Releases are signed with a Developer ID and notarized.
- An app icon: a camera in a viewfinder, like the menu bar's, on a blue gradient tile with a
  glass lens. `Support/AppIcon.svg` is the master; `Scripts/make-app-icon.sh` packs the `.icns`.
- An editor with arrow-with-text (drag the arrow, then type beside its tail; the arrow and its
  text are one object, moved by the arrow, reshaped by the text or the head), arrow, text,
  rectangle, ellipse, pen, highlighter, obscure, and crop tools,
  undo and redo, single-key tool switching, a color panel with ten colors and a custom color,
  and remembered color, width, text size, shadow, outline, and arrow tapering.
- Copy, Save…, and drag out, each closing the editor and returning focus to the previous app.
  An option keeps a captured window's own macOS shadow, on a transparent margin.
