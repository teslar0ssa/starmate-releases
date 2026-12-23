# Starmate

A terminal for calling bulletin boards (BBSes), in the spirit of the DOS terminal programs and Telemate above all. By Vector, Starbase 21 BBS.

![The dial screen, with the Starmate logo and the phonebook](images/dial.png)

This repository has the finished programs, the documentation and the release history. The source code isn't here.

## What it does

- **Calls Telnet and SSH boards**, up to nine at once, each in its own tab.
- **Shows them as they were meant to look:** all 25 rows, the IBM PC character set, 16 colors and blinking.
- **Keeps a phonebook** with your user names and passwords. Saved passwords are always encrypted.
- **Transfers files** with Zmodem, Ymodem, Xmodem and Kermit.
- **Remembers what you saw:** scrollback with search, logs, and recordings you can play back or save as a GIF.
- **Does the routine for you:** macros on the function keys, and scripts in Telemate's language, with an editor.
- **Feels like the old days:** pull-down menus, movable windows, modem lights, simulated modem speeds, and Telemate's original colors if you want them.

The GIF below was made by Starmate, from a recording:

![Starbase 21's welcome screen drawing itself](images/welcome.gif)

## Get it

There's nothing to download yet. Version 1.0 will be the first release, for **Windows** (64-bit), **Linux** and **macOS** together, on the [Releases page](https://github.com/teslar0ssa/starmate-releases/releases).

On Windows it will be a single file, `Starmate.exe`. There is nothing to install: put it where you like and run it. To remove it, delete it.

### Windows may warn you

Windows Defender or your browser may be wary of Starmate. The likely reasons are that it isn't signed with a certificate, and that it has encryption libraries built in, for SSH and for your saved passwords. If this keeps being a problem, a signed version may come later.

Each release will list the file's SHA256 checksum, so you can check that your copy is the one published here. Open PowerShell in the folder with your download and run:

```powershell
Get-FileHash Starmate.exe
```

If the result is different from the one on the release page, don't run the file.

Please leave your antivirus on. If it blocks or removes a copy with the right checksum, [report it](https://github.com/teslar0ssa/starmate-releases/issues) with the version and the name it gave.

## Start

Run it, pick a board and press `Enter`. To call one that isn't listed, press `M`. `F1` opens the help, which is also [here](docs/README.md).

## Where your files are

| What | Where |
|---|---|
| Phonebook, macros, themes, scripts and settings | `%APPDATA%\Starbase 21\Starmate` |
| Downloads, logs, recordings and saved screens | `Starmate` in your Documents folder |

You can [choose other folders](docs/folders.md) for downloads, logs and scripts. To keep everything in one place, start it with `Starmate.exe --data FOLDER`.

A new version uses the same files, so you can replace the program and carry on. [CHANGELOG.md](CHANGELOG.md) says what's new.

## Found a bug?

Bug reports are welcome. Please [open an issue](https://github.com/teslar0ssa/starmate-releases/issues/new/choose).

This is for bug reports only. Feature requests aren't a priority at this time, and it may be a while before anyone reviews them. Starmate is a personal project, made for the way its author calls boards, and shared in case you like it too.

## Thanks

To Tsung Hu of White River Software, [for Telemate](docs/thanks.md).

## License

Starmate is under the MIT license: see [LICENSE](LICENSE). It includes work by others, and [their licenses](docs/licenses.md) are in the documentation and in the program's help.
