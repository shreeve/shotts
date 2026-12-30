# Releasing and updates

Shotts is released by the script it shares with the author's other Mac apps, in [shreeve/homebrew-tap](https://github.com/shreeve/homebrew-tap/tree/main/release). That page has the steps and the one-time setup. Releases are built on a Mac, not in CI: Shotts needs the macOS 27 SDK and the Xcode 27 toolchain.

```bash
cd ~/Data/Code/homebrew-tap
release/release shotts X.Y.Z --dry-run    # build and notarize; publish nothing
release/release shotts X.Y.Z              # publish, and update the Homebrew cask
```

First add the version's section to `CHANGELOG.md` under `## X.Y.Z — <date>` and commit it on `main`. It becomes the GitHub release notes and what Sparkle shows in the update window.

## What is Shotts' own

| Piece | Where | Does |
| --- | --- | --- |
| Settings | `release/apps/shotts.sh` in the tap | Names, the lowest macOS, the command inside the app, and how to build and stamp a version |
| Installer | `install.sh` | A rendered copy of the shared installer; change the shared one |
| Build | `Scripts/package-app.sh` | Builds the app (`CONFIG=release` for releases), copies in the font and the `shotts` tool (`Contents/Helpers/shotts`), embeds Sparkle (arm64 only, without its headers), signs every piece with the Developer ID and prints the app's path, the only thing on stdout. Fails unless it signs as `com.github.shreeve.shotts` |
| Symbols | `.build/*.dSYM` | A release build is stripped after these are saved. Keep them to read crash logs; they are never shipped |
| Update settings | `Support/Info.plist` | `SUFeedURL` is the latest release's `appcast.xml`; `SUPublicEDKey` is the key updates must be signed with, named `shotts` in the login keychain; `SUEnableAutomaticChecks` checks once a day without asking first |
| Website | `website/dist` | The release rebuilds it with the version and pushes it with the tag, and GitHub Pages deploys it. This needs a Rip checkout (`website/README.md`) |

macOS grants Screen Recording to a code signature, so an installed copy keeps its grant across updates, as local builds do across rebuilds: every build signs with the same Developer ID.

Up to 0.11.1, a release carried `Shotts-X.Y.Z.zip` in place of `Shotts.dmg`.

## Testing an update before shipping it

1. Dry-run the new version, then write a feed for a local server beside its disk image: Sparkle's `generate_appcast --account shotts --download-url-prefix http://127.0.0.1:8765/ <folder>`.
2. Serve the folder: `python3 -m http.server 8765 --bind 127.0.0.1`.
3. Install the current release in a folder: `curl -fsSL …/install.sh | DEST=/tmp/t BIN=/tmp/t bash`.
4. Point Shotts at the feed: `defaults write com.github.shreeve.shotts SUFeedURL http://127.0.0.1:8765/appcast.xml`.
5. Quit any running Shotts, open the copy in `/tmp/t`, choose Not Now if it offers to move, and choose **Check for Updates…**.
6. Clean up: `defaults delete com.github.shreeve.shotts SUFeedURL`, stop the server and delete the folders.

## If something goes wrong

- **Notarization is refused.** The script prints Apple's log, which names each file: usually a piece signed without the hardened runtime or a timestamp, or a new executable that `package-app.sh` does not sign.
- **A rerun is refused because a release exists.** A killed run may leave a draft: `gh release delete vX.Y.Z --repo shreeve/shotts`.
- **Installed copies do not see the new version.** The release must be the repository's latest, and its version higher than theirs.
- **A bad release is out.** Publish a fixed, higher version. Sparkle only moves forward; deleting a release does not roll anyone back.
