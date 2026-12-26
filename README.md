# The Chronicles of Narnia: Prince Caspian for iPhone and iPad · Build your own IPA

Build **The Chronicles of Narnia: Prince Caspian** (Xbox 360, 2008) as a native iOS app from your own disc. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#PrinceCaspianiOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [The Chronicles of Narnia: Prince Caspian on PortLibrary](https://portlibrary.com/port/narnia-prince-caspian-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/PrinceCaspianiOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with The Chronicles of Narnia: Prince Caspian already selected. The game files have to come from a disc you own.

## What you need

- A free GitHub account
- Your Xbox 360 disc of The Chronicles of Narnia: Prince Caspian as a full, unpacked ISO image
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool

| Field | Value |
| --- | --- |
| Release | Single disc |
| Media ID | `21878591` |
| Version | 0.0.0.1 |
| Needed for the build | `default.xex` |

Other revisions are refused, because the guide checks the file's SHA-256.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `PrinceCaspianiOS`. This imports the port and creates a draft release.
3. **Get `default.xex`.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#PrinceCaspianiOS), tap **Choose ISO from Files** and pick your disc image. The page reads the image on your device and does not upload it. Keep the file name.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `default.xex` in the **Attach binaries** box, then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took under four minutes. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Sign the IPA and install it.
2. Copy your disc image into the app's Documents folder and name it exactly `The Chronicles of Narnia - Prince Caspian.iso`, with the spaces.
3. Open the app. Start skips films and scenes. Yes or No questions start on No.

Use a gamepad or the touch controls. Tap **Layout** to move the buttons. A and X attack, B grabs and uses things, Y switches to another character and the left trigger blocks.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| iPhone Duo | One session of about two and a half minutes. The start of a new game at Cair Paravel held 30 FPS, the game's cap |
| Missions | All 42 were opened and played by a script on a Mac for 20 to 100 seconds each, without a crash. None has been played from start to finish |
| Saves | A save loaded after a relaunch on a Mac |
| Two players | Not tried |
| Known issue | The windows in the level hall can flash green for a single frame |

A new effect can pause the game for a moment the first time it is drawn. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| "Missing default.xex" in the guide | Choose the full ISO of this game, not an extracted folder or another game |
| "Different game revision" | Compare the media ID of your disc with the table above |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The build stops at the file check | Attach `default.xex` to the `game-input` release with its original name, then run the build again |

## Keep game files private

`default.xex` and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. The Chronicles of Narnia: Prince Caspian and all related names and characters belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
