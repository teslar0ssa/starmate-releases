# Logs

A log keeps everything a board shows you in a file, for as long as it runs. Press `Alt-L` to start one and again to stop it, or click **LOG** at the bottom right. The light is on while a log is running.

To log every call to a board, highlight it on the dial screen, press `F6` and set **Log** to **Every call**.

## The files

Each log makes two files, named after the board and the time:

- **.txt:** plain text
- **.ans:** the same lines with their colors

A line is written once it leaves the screen, because the board can change it until then. What is on the screen when the log ends is written last. When a board clears the screen, that screen is written too.

They go in the Starmate folder in your Documents. [Folders](folders.md) shows where that is, and lets you choose another.

Starmate only logs what the board sends. Your passwords are never written, as long as the board doesn't show them.

If you want what came before the log started, open the scrollback with `Alt-B` and press `F2`.

---

Back to [Starmate help](README.md)
