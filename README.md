# Starmate

A terminal for calling bulletin boards (BBSes), in the spirit of DOS terminal programs, most notably Telemate 4.21.

by Vector, SysOp of Starbase 21 BBS - https://www.starbase21.net - telnet://bbs.starbase21.net

![The dial screen, with the Starmate logo and the phonebook](images/dial.png)

## What it does

- **Calls Telnet and SSH boards**, up to nine at once, each in its own tab.
- **Shows them as they were meant to look:** all 25 rows, the IBM PC character set, 16 colors and blinking.
- **Shows [pictures](docs/pictures.md)** from boards that send them, in the Sixel format.
- **Keeps a phonebook** with your user names and passwords. Saved passwords are always encrypted.
- **Transfers files** with Zmodem, Ymodem, Xmodem and Kermit.
- **Remembers what you saw:** scrollback with search, logs, and recordings you can play back.
- **Makes pictures to share:** [`F12`](docs/screenshots.md) saves the screen as a PNG, and any part of a recording can become a [moving GIF](docs/recordings.md#save-a-gif). Both come in four sizes, from the original 720 by 400 up to 2880 by 1600.
- **Automation:** macros on the function keys, and scripts in Telemate's language, with an editor.
- **Feels like the old days:** pull-down menus, movable windows, modem lights, simulated modem speeds, and Telemate's original colors if you want them.

The GIF below was made by Starmate, from a recording:

![Starbase 21's welcome screen drawing itself](images/welcome.gif)

[File transfers](docs/transfers.md) start by themselves when the board sends with Zmodem, and your other tabs stay usable:

![A Zmodem download in progress, with one file done and the second at 45%](images/transfer.png)

The [editor](docs/editor.md) colors your [scripts](docs/scripts.md) and suggests commands as you type:

![The editor with a script that logs on, and a list of commands that start with wait](images/editor.png)

It comes with five [themes](docs/themes.md), and you can make your own. These are Starmate, Telemate, Amber and Green:

![The welcome window in four themes: purple and pink, Telemate's blue and cyan, amber, and green](images/themes.png)

## Get it

Download it from the [Releases page](https://github.com/teslar0ssa/starmate-releases/releases/latest).

| System | File | Needs |
|---|---|---|
| **Windows** | `Starmate.exe` | 64-bit Windows |
| **macOS** | `Starmate-mac.zip` | A Mac with Apple's own processor (M1 or newer), and macOS 11 or newer |
| **Linux** | `starmate-linux.tar.gz` | A 64-bit Intel or AMD computer, and glibc 2.38 or newer: Ubuntu 24.04, Debian 13, Fedora 39, or anything newer |

There is nothing to install. On Windows, put the file where you like and run it. On a Mac, open the zip and move Starmate to your Applications folder. On Linux, unpack it and run `starmate`:

```sh
tar -xzf starmate-linux.tar.gz
./starmate/starmate
```

To remove it, delete it.

### Your computer may warn you

**On Windows,** Starmate is signed since version 1.2.2, by MNEMONIC SYSTEMS, LLC, the company of its author. To check, right-click the file, and look at **Digital Signatures** in its properties. Windows may still warn you about a new version until enough people have used it. Defender wrongly took the unsigned version 1.2.1 for a virus, so please update if you have it.

**On a Mac,** Starmate isn't signed, so macOS doesn't open it the first time. If you trust it, this allows Starmate and nothing else:

1. Open Starmate, and close the warning.
2. Open **System Settings**, then **Privacy & Security**, and scroll down.
3. Next to the line about Starmate, click **Open Anyway**, and confirm.

Apple [explains this too](https://support.apple.com/en-us/102445). You may have to do it again after an update.

### Check your download

Each release lists the SHA256 checksum of every file, so you can check that your copy is the one published here. In the folder with your download, run the line for your system:

| System | Command |
|---|---|
| Windows, in PowerShell | `Get-FileHash Starmate.exe` |
| macOS | `shasum -a 256 Starmate-mac.zip` |
| Linux | `sha256sum starmate-linux.tar.gz` |

If the result is different from the one on the release page, don't run the file.

Please leave your antivirus on. If it blocks or removes a copy with the right checksum, [report it](https://github.com/teslar0ssa/starmate-releases/issues) with the version and the name it gave.

## Start

Run it, pick a board and press `Enter`. To call one that isn't listed, press `M`. `F1` opens the help, which is also [here](docs/README.md). On a Mac, some keys [have other names](docs/mac.md).

## Where your files are

Downloads, logs, recordings, screenshots and GIFs go in a `Starmate` folder in your Documents. Your phonebook, macros, themes, scripts and settings are here:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\Starbase 21\Starmate` |
| macOS | `~/Library/Application Support/Starbase 21/Starmate` |
| Linux | `~/.local/share/Starbase 21/Starmate` |

You can [choose other folders](docs/folders.md) for downloads, logs, scripts and screenshots. To keep everything in one place, start it with `--data FOLDER`, as in `Starmate.exe --data FOLDER`.

A new version uses the same files, so you can replace the program and carry on. [CHANGELOG.md](CHANGELOG.md) says what's new.

## Found a bug?

Bug reports are welcome. Please [open an issue](https://github.com/teslar0ssa/starmate-releases/issues/new/choose).

This is for bug reports only. Feature requests aren't a priority at this time, and it may be a while before anyone reviews them. Starmate is a personal project, made for the way its author calls boards, and shared in case you like it too.

## Thanks

To Tsung Hu of White River Software, [for Telemate](docs/thanks.md).

## License

Starmate is under the MIT license: see [LICENSE](LICENSE). It's free, and comes without any warranty: you use it at your own risk. It includes work by others, and [their licenses](docs/licenses.md) are in the documentation and in the program's help.
