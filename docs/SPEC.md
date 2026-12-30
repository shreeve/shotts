# Shotts: what it does

This is the product as users see it; `README.md` lists the other documents. When this file and
the code disagree, find out which is wrong and fix that one.

## The product

Shotts is a Mac screenshot tool that lives in the menu bar and takes one motion from key press
to paste: F10 (or ⇧⌘2), drag out an area, mark it up, Command-C. Pressing Command while
dragging records the area instead, to save as an MP4 or an animated GIF, and pressing Option
captures all of a scrolling area as one tall picture. `shotts`, its command line, captures from
scripts. It runs on macOS 14 and later on Apple silicon. It captures and records only what the user selects, only when the user asks, and keeps
nothing on disk that the user did not save or drag out, but for a recording's own files while
its window is open and the last recording file copied, kept so it still pastes. With Copy to
Clipboard on, a capture is on the clipboard as soon as it is taken.

## Installing

Shotts comes through a one-command installer, through Homebrew, or as a disk image. Opened from anywhere but an Applications folder
(the disk image, Downloads, the Desktop), a release asks once: "Move Shotts to your Applications folder?"
Move to Applications copies it there, replacing an older copy, puts the downloaded copy in the
Trash (one on the disk image stays there), and reopens it from there; without permission to write to the shared Applications folder
it uses the user's own. Not Now leaves it where it is, and "Don't ask again" stops the question.

## Capturing

F10 is the hot key, and Option-F10 brings the last capture back (see The editor). On a Mac
keyboard whose top row controls the Mac, that is fn-F10, unless "Use F1, F2, etc. keys as
standard function keys" is on. ⇧⌘2 does the same on any keyboard, with no fn and nothing to set
up, and Option-⇧⌘2 brings the last capture back; it is no shortcut of macOS's (whose own are
⇧⌘3, ⇧⌘4, and ⇧⌘5), and it takes the place of ⇧⌘2 in other apps, such as Xcode's Devices and
Simulators. Should a macOS shortcut be set to it in Keyboard Shortcuts, macOS answers it and
Shotts leaves it alone, so the two never answer the same press. Below, F10 stands for either.
Another app may answer F10 too: macOS lets two apps hold one key, and only one that holds it
exclusively stops Shotts having it, when the menu says so: Capture Area (another app has F10).

F10 does nothing while a capture or a recording is being set up; it stops a recording under
way, and ends a scrolling capture. Option-F10 does nothing while any of these is up, and neither
does anything while one of Shotts' alerts or its Print window is open. With a `shotts` request
under way, F10 stops its recording or its countdown, and otherwise beeps until its files are
placed; Option-F10 waits for it too.

| Action | Result |
| --- | --- |
| F10, or Capture Area in the menu bar | The pointer becomes a crosshair over the screen, which goes on updating underneath, windows, shadows, and all. |
| Move over a window | The window under the crosshair gets a blue outline; over the desktop, where no window is, the whole display does. |
| Click | Captures that window on its own, without whatever was covering it, at the resolution of the display it is on. With Include Window Shadow on, the window comes with the shadow macOS draws around it, on a transparent margin. A click on the desktop captures the whole display. |
| Command-click | Records instead (see Recording): the window's area, where it is now, or on the desktop the whole display. The outline turns red while Command is down. |
| Drag | Selects an area; everything outside it dims (unless Dim Outside Selection is off). Its size in pixels shows in the magnifier, or beside the selection when the magnifier is off. |
| Shift while dragging | Keeps the selection square. |
| Space while dragging | Moves the selection instead of resizing it. |
| Arrow keys | Move the crosshair a pixel, or ten with Shift, and the pointer with it; while dragging, the corner being dragged. |
| Command while dragging | Records the area instead (see Recording): the selection's outline turns red and its size reads "Record". Letting go of Command keeps it so; pressing Command again turns it back. Letting go of the drag records whenever the selection is red. |
| Option while dragging | Scrolls the area and captures all of it (see Scrolling capture): the selection's outline turns blue and its size reads "■ Scroll". Pressing Option again turns it back; pressing Command makes it red instead, and the other way about. Letting go scrolls whenever the selection is blue. |
| Release | Captures the area as it is at that moment, at the display's full resolution, puts it on the clipboard (unless Copy to Clipboard is off), and opens the editor. |
| Command-C | Copies the color under the crosshair as `#RRGGBB` and ends the capture. |
| Escape | Cancels, even mid-drag. Nothing is kept. |

F10 leaves every window where it is, Shotts' editors included; Shotts itself comes to the front
only when a capture's editor opens, or with Option-F10. Switching to another app, or a display
being added, removed, or rearranged, cancels.

The crosshair is a light line with a dark edge, visible on any background, and shows only on the
display the pointer is on; the keys act on that display. The selection stays on one display.
Beside the pointer a magnifier shows the pixels under the crosshair, fifteen across in a dark
frame, with a translucent cross whose arms are white or black by the pixel under each one and
stop short of the marked pixel under the crosshair, and stay while dragging. Below it are the
pixel's position and its color in hex, or the selection's size while dragging. Until the first
drag, a short list of these keys shows on the other side of the pointer, except near a corner
where it would cover the magnifier. The screen stays live throughout, so you can wait for
something to appear before you drag or click; the magnifier and the window outlines follow it.
Whatever is on screen can be captured, Shotts' own editors included; only the crosshair,
magnifier, dimming, and hints never are. While picking, macOS may show its screen-recording
indicator in the menu bar.

The menu bar menu holds About Shotts (the icon, version, copyright, and a link to the project),
Capture Area, Show Last Capture, Open Image… (a PNG, JPEG, or TIFF into the editor), the
picker's options, remembered across launches, then Start at Login, Fast Desktop Switching (on
macOS 26.6 and later), and Allow Command-Line Capture (how Shotts itself runs), Install
Command-Line Tool… (until `shotts` is installed), Check for
Updates…, and Quit Shotts. **Start at Login**, off until turned on,
makes Shotts a login item, so it is in the menu bar after every login and restart; macOS keeps
it, in System Settings › General › Login Items, where it can be turned off too, and the
checkmark always shows what macOS has. While a recording is
under way the menu bar item is a red dot and the time so far instead, and a click on it stops
the recording.

| Option | Default | Effect |
| --- | --- | --- |
| Show Magnifier | on | The magnifier and its color readout. |
| Dim Outside Selection | on | Darkens everything outside the area while it is being dragged out. Aiming and clicking a window never dim. |
| Include Window Shadow | off | A clicked window is captured with its own macOS shadow on a transparent margin, as the system's window screenshots are. An area cut from the screen never has one. |
| Copy to Clipboard | on | The capture is on the clipboard the moment it is taken, before any editing; Copy in the editor replaces it with the annotated one. |
| New Window per Capture | off | Each capture opens in an editor of its own. Off, a new capture takes the place of the open editor, where it was on screen, and the one it replaces becomes the last capture. |

The first F10 asks macOS for Screen Recording permission with the system's own dialog. Until it
is granted, later presses explain where to turn it on and capture nothing. Shotts asks for three
others, each with the system's own dialog and only the first time something needs it: the
microphone, for a recording with Microphone on; Input Monitoring, for a recording with Keys on;
and Accessibility, for a scrolling capture, so Shotts can scroll the area, or for Fast Desktop
Switching. Without any of them, the rest works (see Recording, Scrolling capture, and Fast
Desktop Switching).

Shotts checks for updates once a day without asking, and Check for Updates… checks at once.

## The editor

The capture opens in a dark window sized to show it at its on-screen size, or smaller to fit the
screen, on a dark field with a soft shadow. Several editors can be open at once.

The window can be resized. Only how big the picture is shown changes: it shrinks or grows with
the window, keeping its proportions, down to a small size and up to its on-screen size but no
larger. Annotations scale with it, earlier and later ones alike, stay editable at any size, and
export exactly as before. The green button shows the picture at its on-screen size, or as large
as the screen allows.

### Tools

| Tool | Key | What it draws |
| --- | --- | --- |
| Select | V | Click an annotation to select it; drag to move it, or nudge it with the arrow keys, a pixel at a time or ten with Shift; Delete removes it. Double-click text or a callout's words to edit them. |
| Arrow with text | N | An arrow with words at its tail, one object; see below. The tool a first capture starts with. |
| Arrow | A | A tapered arrow with a broad head, or an even shaft when Tapered is off. |
| Line | L | A straight line, round at both ends. Shift snaps it to horizontal, vertical, or 45°. Drag either end to reshape it, Shift snapping it again around the other end. |
| Text | T | Click and type on the picture; the caret stands on the pixel clicked, its foot there, and the text appears in its final style as you go. Return starts a new line; Command-Return finishes, as do a click elsewhere or another tool, and Escape cancels the text. Clicking an existing text, or a callout's words, edits them. |
| Rectangle | R | A stroked rectangle. Shift for a square; Option for a solid one. |
| Ellipse | E | A stroked ellipse. Shift for a circle; Option for a solid one. |
| Pen | P | A smooth freehand stroke. |
| Highlighter | H | A wide translucent stroke, visible on dark and light backgrounds. |
| Obscure | O | Pixelates the area underneath in coarse blocks of flattened color, so text under it cannot be read back. |
| Crop | C | Drag the part to keep; everything outside is left out of the export. Shift for a square. A click clears the crop. |

After the first capture, a new capture starts with the drawing tool last used.

With any drawing tool, pressing on an annotation already there selects it, as the select tool
would, and dragging moves or reshapes it, rather than drawing a new one on top. The pen and
highlighter mark over anything, crop crops, and only Obscure selects an obscured area: every
other tool draws over one. Holding Space while dragging out a shape (a rectangle, ellipse,
obscured area, crop, arrow, or line) moves it with the pointer instead of growing it, as in the
picker; letting go of Space goes back to growing it.

Every tool but Obscure draws with the chosen color and line width; the highlighter uses them
translucent and three times as wide, never under 12 points. Text uses the chosen size and font:
Rounded (the system font's rounded design, the default), System, or Open Sans, which ships
inside the app, bold in each case. The color swatch in the bar opens a panel with ten
colors, a custom color, and switches for the soft shadow under annotations, the outline on
text, and tapered arrows. Color, width,
size, font, and the switches are remembered across captures. Changing one with an annotation
selected, or while typing, changes that one thing on it and nothing else.

### Arrows and arrow with text

Drag from the tail to what the arrow points at. With Arrow with text, typing then starts beside
the tail:

- A mostly horizontal arrow puts the words beside the tail on the side away from the tip,
  centered on the tail vertically: right-justified against it when to its left, left-justified
  when to its right.
- A mostly vertical arrow centers them on the tail horizontally, below it (arrow pointing up) or
  above it (pointing down), growing away from the arrow.
- A line runs to within 8 points of the picture's edge before it wraps; Return breaks a line
  sooner, and Command-Return finishes. The words keep that margin from every edge.

An arrow and its words are one object. Pressed with the select tool, or any drawing tool but the
pen, highlighter, and crop, dragging the shaft moves the whole; dragging the dot at the tail's
end, or the words, moves the tail with the tip staying put; dragging the head moves the tip with
the tail staying put. The words lay themselves out again after any reshape. Double-click the
words to retype them; words left empty turn the callout into a plain arrow.

### Editing

| Action | Key |
| --- | --- |
| Undo, Redo | Command-Z, Shift-Command-Z. While typing, they undo and redo the typing. |
| Cancel typing, then the current drag, then clear the selection | Escape |
| Close the editor | Command-W, the red button, or Escape with nothing to cancel |
| Bring the last capture back | Option-F10, or Show Last Capture in the menu bar menu |

Escape while typing cancels the text: new words go, a new arrow with text goes with its arrow,
and words being edited come back as they were. Undo covers annotations and the crop, not the
capture itself. Drawing, moving, or typing an annotation is one step.

The editor is an ordinary window: it stays open until it is closed, and closing asks nothing.
Quitting Shotts asks first only when it would lose something, saying what ("2 annotated
captures and an unsaved recording will be lost."), with Quit and Cancel: an open capture with
annotations or a crop (annotated, for short), or words being typed on it, or a recording still
being finished or not yet saved, copied, or dragged out. With nothing to lose, it quits at once.
Quitting while recording or scrolling stops that instead, and it opens; quitting again quits.
Logging out, restarting, or shutting down is never held up: Shotts quits at once, whatever is
open.
Option-F10 brings the newest open editor to the front, or, when none is open, opens the one
closed last again exactly as it was, annotations still editable; a minimized editor comes back
too. Shotts keeps that one closed capture in memory until another editor closes and takes its
place, except that a capture with no annotations or crop never takes the place of one with
them: annotated work is what Option-F10 is for.

### Output

| Action | Result |
| --- | --- |
| Copy (Command-C) | The picture, with its annotations and crop, goes to the clipboard as PNG and TIFF. The editor stays open. Command-C copies the picture even while typing. |
| Save… (Command-S) | Asks where; suggests the Desktop and a name like `Shotts 2026-09-26 at 10.12.34 AM.png`, with the time as the system writes it. The editor stays open. |
| Drag the hand icon | Drags a PNG file into another app or the Finder, even from the first press while another app is in front. The editor stays open. |
| Print… (Command-P) | Prints the picture, with its annotations and crop, scaled to fit one portrait page, turned a quarter turn onto it when it is wider than tall, in the standard Print window. The editor comes back to the front afterwards. |

The copied, saved, and dragged pictures are identical to what the editor shows. They carry the
capture's resolution (144 dpi from a Retina display), so they paste at their on-screen size,
and its color space.

When the editor you are working in closes, the app that was in front when its F10 was pressed
comes back to the front; with several editors open, each gives focus back to the app its own
capture came from. A cancelled capture goes back to the app that was in front.

## Fast Desktop Switching

On macOS 26.6 and later, the menu bar menu has Fast Desktop Switching, off until turned on. On,
a three-finger horizontal swipe or Control-Left/Right moves one desktop at once, without the
slide, and stops at the first and last rather than bouncing. A swipe moves the desktops of the
display under the pointer, as macOS's own does; vertical swipes (Mission Control, App Exposé)
are as ever. Landing on a desktop with no windows stays there, rather than macOS moving on to
another app's window a moment later.

It needs Accessibility: turned on without it, macOS's own dialog asks, and it starts once
allowed. It runs only while Shotts does, and macOS's own Control-arrow shortcuts are off only
while it runs. While noswoosh, which does the same, is running, it waits, and the menu says so.
It comes from noswoosh by Max Mathys (MIT).

## Scrolling capture

One tall picture of something longer than its window. Press Option while dragging out the area
to scroll, the part that scrolls (the message list, say, without its sidebar or toolbar), so the
selection turns blue and reads "■ Scroll", as Command turns it red to record. Letting go
outlines the area in blue, with a small panel beside it, and capturing starts at once: Shotts
puts the pointer in the middle of the area and, from the first frame, scrolls it down, in steady
steps as fast as it can stitch, until the picture stops growing (the bottom), and then opens it
in an editor, as any capture is (and copies it, with Copy to Clipboard on).

| Control | Effect |
| --- | --- |
| Done, Return, or F10 | Stops, and opens the picture as it is. |
| Cancel, or Escape | Ends without keeping anything. |

Scrolling another app needs Accessibility: the first scrolling capture asks macOS for it, and
until it is allowed the panel says to scroll yourself and press F10. While Shotts scrolls, the
mouse is held: the pointer stays in the middle of the area, and moving, clicking, or scrolling
does nothing, since scrolling goes to what is under the pointer and a click would land in what
is being captured. The keys still work, and the mouse comes back, the pointer where it was,
when scrolling stops: at the bottom, or after 30 seconds at most, when the picture opens with
what it has. If Shotts cannot follow the area (frames keep not matching, as in an area that does
not all scroll together; no frame comes; or the area is under 24 points tall), it stops
scrolling and says so; scroll by hand, then press F10. F10 ends a scrolling capture as it ends a
recording.

Shotts adds only what comes into view below what it already has, so scrolling back up adds
nothing; scrolled too far between two looks, the panel says to scroll a little slower, and it
goes on from where it last matched. Rows just scrolled into view are taken again until they
have scrolled well up, so a page that draws them a moment late (a browser scrolling fast) leaves
none blank.

A bar that stays put at the top or bottom while the rest scrolls, a sticky header or a toolbar,
is kept once, not repeated down the picture. The picture stops growing at 256 MB (some 20,000
rows of a wide window), and the panel says so. Neither the outline, the panel, nor the pointer
is in the picture. Should the area's display go or move, the capture ends as Done does, with
what it has; other display changes leave it going. Shotts sends nothing but scroll-wheel steps,
and holds the mouse, only while it scrolls a capture.

## Recording

Pressing Command while dragging, so the selection turns red, records the area rather than
capturing it; a Command-click records a window's area, or on the desktop the whole display.
Letting go leaves the area outlined in red, with a small panel beside it; nothing records yet.
For a whole display, the outline sits just inside its edge and the panel inside its bottom
edge, and neither is recorded.

| Control | Effect |
| --- | --- |
| Record, or Return | Starts recording. The panel becomes the recording bar; the outline stays. |
| Microphone | Records your voice as well. Off until turned on, and remembered. The first recording with it on asks macOS for the microphone. |
| Clicks | Shows a yellow ripple where each click lands in the area, recorded with it. Off until turned on, and remembered. |
| Keys | Shows the shortcuts pressed, on a dark plate near the area's bottom, recorded with it: keys with Control or Command, and keys that act on their own (Return, Tab, Escape, the arrows, F-keys), with Option or Shift if held. Typing never shows: letters, numbers, punctuation, and space, with or without Shift or Option (which types characters on most keyboards: ⌥L is @ on a German one), nor the Delete keys. Shortcuts within two seconds of each other read as one line (`⌘I  ⌃K  ↩`), and the line stays five seconds after the last, as KeyCastr's line-break delay and linger work. Off until turned on, and remembered. Turning it on the first time asks macOS for Input Monitoring; until that is allowed, Record offers to go ahead without keys. macOS sends no keys while a password is typed, so none ever shows. |
| Cancel, or Escape | Ends without recording. |

Everything in the area is recorded as it happens, at the display's full resolution, up to 60
frames a second, with the pointer, and with the Mac's own sound, kept apart from the
microphone. Neither the outline, the bar, nor Shotts' menu bar item is ever recorded. While recording, the menu bar item shows a red dot and the time so far,
and the bar beside the area has:

| Control | Effect |
| --- | --- |
| Arrow, Rectangle | Draws on the area as it records, in the editor's last style: tapered or even arrows, the color, the width, the shadow. Each shape stays four seconds, then fades over one, and is recorded. While a tool is on, clicks in the area draw rather than reaching what is underneath; its button again, or Escape, turns it off. Shift keeps a rectangle square. |
| Pause | Stops taking the screen and sound until pressed again; the recording goes straight from before the pause to after it. The menu bar item shows ❚❚ and holds the time. |
| Stop (F10) | Ends the recording, as F10 and a click on the menu bar item do. |

Quitting Shotts while it records stops the recording and opens it instead; quitting again
quits. Logging out or shutting down is not held up, and the recording goes with it. If the
display being recorded goes, the recording stops there and opens.
With the microphone on but turned off for Shotts in System Settings, Record asks: record
without the microphone, open System Settings, or cancel.

The recording then opens in a window of its own, which plays it and makes files from it:

| Setting | Choices |
| --- | --- |
| Format | MP4: H.264, which plays nearly everywhere. GIF: animated, looping, silent, 255 colors. |
| Size | 100%, 75%, 50%, or 25% of the recording, the pixels it comes to shown on hover; an MP4 stays within 4096 by 2304. |
| Frame rate | 60, 30, 20, 10, 5, or 1 frames a second; a GIF up to 30. |
| Sound | MP4 only: none, the Mac's sound, the microphone, or both mixed, of what was recorded. |

Below the video, a timeline plays it (Space plays and pauses; the playhead can be clicked or
dragged) and trims it: the bracket at either end drags in, the part left out is dimmed, and
every file made keeps only the part between, whatever its format.

An MP4 starts at the recording's full size, 30 frames a second, with the microphone if it was
on; a GIF at the size the area had on screen (50% from a Retina display), 10 frames a second.
Each format keeps its own settings while the window is open. Whenever they change, the window
makes the file again in the background and shows its size, or why it could not be made. Copy
puts the file on the clipboard, as the Finder copies files, and it still pastes after the window
closes (the last file copied is kept until the next); Save… asks where, suggesting the Desktop
and a name like `Shotts Recording 2026-09-30 at 2.15.00 PM.mp4`, and replaces a file already
there only once the copy has worked; dragging the hand icon drags the file out. Each leaves the
window open, so one recording can be saved several ways. Command-W, the red button, or Escape
closes the window, which deletes the recording and every file made from it; saved and copied
files stay, and a Save or Copy chosen before closing, even while the file is still being made,
still finishes. Until the recording has been saved, copied, or dragged out, closing asks first,
even with a Save on its way, which could still fail: "Delete this recording?", with Delete and
Cancel (Escape keeps it). When the window you are working in closes, focus goes back to the app
that was in front when F10 was pressed.

A GIF has one palette for the whole clip. Colors that cover much of the picture are kept
exactly, so text and flat backgrounds stay crisp; colors between the palette's are dithered with
a fixed blue-noise pattern, so gradients do not band and what stays still in the recording stays
still in the GIF, which stores only the part of each frame that changed. An MP4 puts its index
first, so a preview in Messages or Mail plays at once.

The Mac's sound in a file is as loud as it played. macOS hands it over quieter, by an amount
fixed for each output device (none from a MacBook's speakers; 6 to 14 dB through some USB
interfaces and displays), so the first time a recording with it starts on an output device, and
again a month later, Shotts plays a quiet tone, measures how much quieter it comes back, and
remembers that for the device; the files it makes put it back. A loss past 20 dB is taken for a
misreading and not put back. The microphone is left at the level the Mac's input volume gives it.

## Command line

`shotts` captures from a script or a terminal: a window, a display, or part of either, as a
still or a recording, and prints the files it made. It asks the running Shotts, which does the
capturing under its own Screen Recording permission, and starts Shotts in the background when it
is not running. Shotts answers only while **Allow Command-Line Capture** is on in its menu, off
until the user turns it on, since any program the user runs could then capture the screen, and
with `--audio mic` record the microphone (macOS still shows its microphone light, and Shotts its
timer). The switch guards against accidents, not against programs the user runs: it is one of
Shotts' settings, which such a program could change itself, as it could most of the user's.
**Install Command-Line Tool…** in the menu links `/usr/local/bin/shotts` (asking for an
administrator's password); it is not shown once `shotts` is installed, as the Homebrew cask
and the installer (in `~/.local/bin`) install it. `shotts` alone or `shotts --help` sums up what follows under the version; a
mistake is one line saying what is wrong.

```
shotts shot   [file…] <target> [--delay t] [--width px] [--json]
shotts record [file…] <target> [--delay t] [--duration t] [--fps n] [--audio a] [--width px] [--json]
shotts start  [file…] <target> [--delay t] [--duration t] [--fps n] [--audio a] [--width px] [--json]
shotts stop   [--json]
shotts list   [--json]
```

- **A target is required.** `--window <q>`: a window's id, or else its app's name or bundle id
  exactly (that app's frontmost window), or else part of its app, bundle id, or title, which must
  match one window. `--display <n>`: 1 is the main display. `--region x,y,w,h`: points from the
  window's or display's top-left corner (the main display's alone), cut to the display. `shotts
  list` shows the windows, front to back, and the displays.
- **Files** are as many as listed, up to 16, each in the format its extension names: `.png`,
  `.jpg`, or `.heic` from `shot`; `.mp4` or `.gif` from `record` and `start`. With none, one PNG
  or MP4 goes where the Screenshot app saves, named as Shotts names it. Each is made in a hidden
  folder beside its place and moved there once all are made: a file named replaces what was
  there, and one Shotts names never does, taking a number after its name as the Finder does.
- **Times**: `5`, `500ms`, `1.5s`, `2m`, `1m30s`, `1h`, up to a day. `--delay` counts down in the
  menu bar first, and F10 stops the countdown, capturing nothing.
- `--width` (16 to 16384 pixels) makes files narrower in proportion, never wider. Without it, a
  still and an MP4 are their full pixel size, and a GIF the size the area has on screen (half,
  from a Retina display), as the recording window starts them. `--fps`: MP4 takes 60, 30, 20, 10,
  5, or 1 (30 unless asked); GIF 30, 20, 10, 5, or 1 (20).
- **Sound** goes only in an MP4, and only with `--audio`: `system` (the Mac's sound; recording a
  window, only its app's), `mic` (the microphone), or `both`, mixed into one track. A GIF
  never has sound; `--audio` with only GIFs named is a mistake. The Mac's sound comes out as
  loud as it played (see Recording). The first `mic` asks macOS for
  the microphone; refused, the recording does not start (exit 3).
- **A window recorded follows the window**, wherever it goes and whatever covers it. A region,
  even of a window, stays where it is. Fixed, not options: no window shadow, the pointer in
  recordings and not in stills, a GIF dithered with blue noise and looping.
- **`record`** says `recording` on stderr once the first frame is in, and ends at `--duration`,
  at Control-C, at `shotts stop`, at F10 or the menu bar timer (it shows like any recording), or
  when its terminal closes; then it makes the files, saying on a terminal which and how far
  along, prints them, and exits. A second Control-C, even while the files are being made, stops
  it and keeps nothing: no file is placed, and one it was to replace stays as it was (exit 130).
- **`start`** returns once recording; it ends as `record` does, and after ten minutes unless
  `--duration` says otherwise. **`stop`** ends it and waits for the files; with nothing
  recording, it prints the last recording's answer. One recording at a time. With Allow
  Command-Line Capture turned off, `stop` and a second Control-C still end a recording under
  way, since stopping captures nothing; nothing else is taken.
- **Answers**: on a terminal, tables in rounded boxes (the files made, their size, frames, and
  bytes; for `list`, the displays and windows), in color unless `NO_COLOR` is set; piped or
  redirected, the paths alone, one a line, and `list` as plain columns. With `--json`, one line
  of JSON: `ok`, `command` (absent when Shotts could not read the request), `state`,
  `target` (`kind`, `id`, `app`, `bundle`, `title`, `frame`, `scale`, `display`), `started`,
  `duration`, and `files` (`path`, `format`, `width`, `height`, `fps`, `frames`, `bytes`); `list`
  gives `windows` and `displays`. A failure gives `error` (`code`, `message`, and for several
  matching windows `candidates`) and a line on stderr. In a table, a window's title or app name
  shows any control character, or mark that reorders text, as �: they are any app's to set.
- **Exit status**: 0 done; 1 the capture or a file failed (`capture_failed`, `encode_failed`); 2
  a mistake in the command (`usage`); 3 no permission, or Allow Command-Line Capture is off
  (`permission`, `not_allowed`); 4 no such window or display, or several windows match
  (`not_found`, `ambiguous_window`); 5 already recording, or busy with a capture, recording, or alert from F10 (`busy`); 6 Shotts is not installed, did
  not answer, or stopped answering (`unavailable`).

## Not built

Repeating the previous area, and a delay before capturing, from the picker (`shotts` does both);
recording a window that is followed as it moves, from the picker (`shotts` does, and a
Command-click records the window's area where it is); horizontal scrolling capture; uploads,
cloud storage, and OCR.
