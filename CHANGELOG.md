# Release history

Versions before 1.0 were for testing and aren't available to download. The newest version is at the top. The middle number goes up for new features, and the last one for fixes.

## 1.3.0 (30 December 2026)

- **Pictures from boards.** A board can send real pictures, in the Sixel format, and Starmate shows them right between the text. They scroll with it, and stay in the scrollback, in screenshots and in recordings. GIFs leave them out for now. [More about it](docs/pictures.md)
- **Fixed:** after switching to another window with `Alt+Tab` and back, a menu was open and took the next letter you typed.

## 1.2.2 (27 December 2026)

- **The Windows program is signed,** by MNEMONIC SYSTEMS, LLC, the company of Starmate's author. Defender wrongly took the unsigned 1.2.1 for a virus.
- The Licenses page in the help has Starmate's own license too. It's free, and comes without any warranty.

## 1.2.1 (27 December 2026)

- **More old Telemate scripts run.** One `waitfor` can now have up to 128 values. It was 38, and some Tele-Arena scripts have more, so they stopped with "That's too many values".

## 1.2.0 (25 December 2026)

- **Larger screenshots and GIFs.** They're now 1440 by 800 pixels, twice as wide and high as before. **Picture size** in the Options menu has four sizes. A larger GIF is also a larger file, so choose **1x** for the old size. [More about it](docs/screenshots.md#the-size)
- **The window keeps its shape** as you resize it, so there's no empty space around the picture. With **Stretch to fill** on, it can still have any shape.

## 1.1.0 (23 December 2026)

- **Screenshots.** `F12` saves the board's 25 rows as a PNG picture. The Options menu lets you choose another key or folder, and add Starmate's bars to the picture. [More about it](docs/screenshots.md)

`F12` no longer goes to the board, except in doorway mode. If a board needs it, choose another key for screenshots. A macro you already have on `F12` still works.

## 1.0.0 (23 December 2026)

The first release, for Windows, macOS and Linux. All three do the same things.

- **New: Starmate for the Mac.** The Keychain protects your saved passwords, and the usual Command shortcuts work. [What's different on a Mac](docs/mac.md)

Everything else is described in the [README](README.md) and the [documentation](docs/README.md).

## 0.13.1 (23 December 2026)

- **A smaller download:** 2.9 MB instead of 5.1.
- **Long text arrives faster** on a quick connection.

## 0.13.0 (23 December 2026)

![Choosing part of a recording on the timeline](images/trimmer.png)

- **Save a recording as a GIF.** Press `G` while it plays. A timeline shows how much the board was sending, and you move its two ends to choose a part. [More about it](docs/recordings.md#save-a-gif)
- Starmate has an icon: the sunset from its logo.

## 0.11.0 (23 December 2026)

- **TelnetS is gone.** Use SSH for an encrypted call. A board you saved with TelnetS keeps that setting and can't be called until you choose another type. Starmate never changes it to Telnet by itself, because that would send your password unprotected.

## 0.10.0 (23 December 2026)

- **A welcome screen** the first time you run it. It's also in the help.
- **A new VGA font**, closer to what a real VGA card shows. The old one had 104 characters slightly wrong.
- **Fixed:** a change to the settings or the phonebook sometimes wasn't saved while a virus scanner was looking at the file. The same went for downloads and scripts.

## 0.9.0 (23 December 2026)

The first numbered version.

- Telnet, SSH and TelnetS calls, in up to nine tabs
- A phonebook with encrypted passwords, which can import SyncTERM's
- Zmodem, Ymodem, Xmodem and Kermit transfers
- Scrollback with search, logs, recordings and copying
- Pull-down menus, movable windows and five themes, with Telemate's original colors among them
- Macros, and scripts in Telemate's language, with an editor and a learn mode
- Chat mode with spellcheck, and doorway mode
- Clickable links, and a viewer for ANSI art
