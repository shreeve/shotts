<p align="center">
  <img src="Support/AppIcon.svg" width="160" alt="The Shotts icon: a camera in a viewfinder">
</p>

<h1 align="center">Shotts</h1>

<p align="center"><a href="https://shreeve.github.io/shotts/"><strong>shreeve.github.io/shotts</strong></a></p>

<p align="center">
  Screenshots for the Mac, in one motion.<br>
  <strong>F10 → select → annotate → copy → paste.</strong>
</p>

<p align="center">
  <a href="https://github.com/shreeve/shotts/releases/latest"><img src="https://img.shields.io/github/v/release/shreeve/shotts?label=release&color=2470EB" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-2470EB" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple%20silicon-arm64-2470EB" alt="Apple silicon">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2470EB" alt="MIT license"></a>
</p>

Shotts lives in the menu bar and does one thing well. Press F10 and a crosshair with a magnifier
follows the pointer over your screen, which goes on updating. Drag out the area you want, or click a window to capture just that
window. The capture opens in a small editor with arrows, callouts, text, shapes, a pen, a
highlighter, and pixelation for things that should not leave your Mac. Copy it, save it, print
it, or drag it into another app; the editor stays open like any window, and Option-F10 brings
back the last one if you closed it.

Press Command while you drag, so the selection turns red, and Shotts records the area instead, with the Mac's sound
and, if you like, your microphone. The menu bar shows the time; F10 stops it. The recording
opens in a window that saves it as an MP4 that plays nearly everywhere, or as an animated GIF
from Shotts' own encoder, at whatever size and frame rate you choose.

The annotations are made to look good on a busy screenshot: rounded strokes, tapered arrows,
bold text with a contrasting outline, restrained shadows. The app is small, keeps its memory in
check (one source image, a list of editable annotations, an undo history of edits rather than
pixels), and never captures anything you did not ask for.

## Install

Shotts needs a Mac with Apple silicon running macOS 14 Sonoma or later. Pick one way; each puts
the same `Shotts.app` in your Applications folder.

**One-command installer**

```bash
curl -fsSL https://raw.githubusercontent.com/shreeve/shotts/main/install.sh | bash
```

**Homebrew**

```bash
brew install --cask shreeve/tap/shotts
```

**Download.** Get [`Shotts.dmg`](https://github.com/shreeve/shotts/releases/latest/download/Shotts.dmg),
open it, and drag Shotts to Applications. This way does not put the `shotts` command on your path;
the other two do.

Releases are signed with a Developer ID and notarized by Apple. Shotts checks for updates once a
day, and **Check for Updates…** in the menu bar menu checks now. To uninstall, run
`brew uninstall --cask shotts`, or the installer again ending in `| bash -s -- --uninstall`.

The first capture asks for Screen Recording permission, once. Three others are asked only
when a feature first needs them: the microphone, for a recording with Microphone on; Input
Monitoring, for a recording that shows the shortcuts pressed; and Accessibility, for a
scrolling capture Shotts scrolls by itself or for Fast Desktop Switching.

## How it works

| Step | What happens |
| --- | --- |
| **Press F10** (fn-F10 on most Mac keyboards), or ⇧⌘2 | A crosshair follows the pointer over the live screen, with a magnifier that shows the pixels under it, their color in hex, and the selection's size. Command-C copies the color. |
| **Select** | Drag an area (Shift for a square, Space to move it), or click a window, outlined as the crosshair passes over it, to capture only that window, with the shadow macOS draws around it if you turn that on. Click the desktop for the whole display. Escape cancels. Press Option while dragging (the selection turns blue) and Shotts scrolls the area to the bottom and captures all of it. |
| **Annotate** | Arrow with text, arrow, line, text, rectangle, ellipse, pen, highlighter, obscure, and crop, each on a single key. Undo and redo. A color and style popover remembers your choices. |
| **Or record** | Press Command while dragging (the selection turns red), or Command-click a window or the desktop for its area or the whole display, then press Return, and it records. Turn on Clicks for a ripple where each click lands, and Keys to show the shortcuts you press (never your typing). Draw arrows and rectangles on it as it records; each fades after a few seconds. Pause when you like; F10 stops. Trim it, then save, copy, or drag it out as H.264 MP4 or a blue-noise-dithered GIF, as many ways as you like. |
| **Copy, save, print, drag** | Command-C puts the picture on the clipboard, Command-S saves a PNG, Command-P prints it to fit one page, and the hand icon drags a file into any app. Pictures keep the capture's resolution, so a Retina capture pastes at its on-screen size. |

The arrow with text is one object: draw the arrow, type beside its tail, and the words lay
themselves out on the side away from the tip. Move the arrow and the words come along; move the
words and the tail follows; move the head and the arrow reshapes.

Options in the menu bar menu: show the magnifier, dim outside the selection, include the window
shadow, copy to the clipboard the moment a capture is taken, and open each capture in a new
window; Start at Login, to have Shotts in the menu bar after every login and restart; and, on
macOS 26.6 and later, Fast Desktop Switching: a three-finger swipe or Control-Left/Right moves
one desktop at once, without the slide, handy when switching back and forth to capture.

## Command line

Turn on **Allow Command-Line Capture** in the menu bar menu, and `shotts` captures from scripts
and terminals (the installer and Homebrew install it; otherwise choose **Install Command-Line Tool…**):

```bash
shotts list                                        # windows and displays
shotts shot shot.png --window Safari               # a window, without its shadow
shotts shot a.png b.jpg --display 1 --delay 3
shotts record demo.mp4 demo.gif --window 4211 --duration 10s --width 800
shotts record talk.mp4 --display 1 --audio both  # the Mac's sound and your voice
shotts start --region 0,0,800,600 --json; …; shotts stop --json
```

`docs/SPEC.md` has every option, the JSON, and the exit codes.

## Building

```bash
swift build          # warnings are errors
swift test           # Core, then AppKit in windows that are never shown
open "$(Scripts/package-app.sh)"
```

`Scripts/package-app.sh` builds `Shotts.app` (debug unless `CONFIG=release`) and signs it with the
same Developer ID as releases: macOS ties the Screen Recording grant to the code signature, so a
stable signature keeps one grant across rebuilds. Without that certificate, `SIGN=-` signs ad hoc
(macOS then asks for Screen Recording again after each build), or `SIGN="<your identity>"` uses
your own. Debug builds also take developer switches for checking things by eye; `HANDOFF.md`
lists them.

## Documents

- [`docs/SPEC.md`](docs/SPEC.md): what the product does, key by key.
- [`HANDOFF.md`](HANDOFF.md): how the code does it, and the traps.
- [`AGENTS.md`](AGENTS.md): the rules for changing it.
- [`docs/RELEASING.md`](docs/RELEASING.md): how a release is signed, notarized, published, and updated.
- [`CHANGELOG.md`](CHANGELOG.md): what changed in each release.

## License

[MIT](LICENSE). Fast Desktop Switching (`Switcher/`) comes from
[noswoosh](https://github.com/mmathys/noswoosh) by Max Mathys, also MIT
([Switcher/LICENSE](Switcher/LICENSE)).
