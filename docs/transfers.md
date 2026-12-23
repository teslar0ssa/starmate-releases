# File transfers

Starmate has Zmodem, Ymodem, Ymodem-G, Xmodem, Xmodem-1K and Kermit. Use Zmodem if the board has it. It's fast, it starts by itself, and it can finish a file that was cut off.

## Downloading

Pick a file on the board and choose Zmodem. Starmate notices and starts receiving. You don't have to do anything.

For the other protocols, start the download on the board, then press `Alt-PgDn` and choose the same protocol.

Files go to your downloads folder, and files to send are looked for there first. It is `Documents\Starmate\Downloads`, unless you choose another in [Folders](folders.md). When a transfer is over, `F2` opens the folder.

- If a file with that name is there already, the new one gets a number, as in `GAME (2).ZIP`. Nothing is ever replaced.
- If you have the same file already, with the same size and date, it's skipped.
- Until all of a file has come, its name ends in `.part`. Download it again with Zmodem to resume where it left off.
- Boards can't choose the folder, and names that could cause trouble are changed.

## Uploading

Start the upload on the board. With Zmodem, a list of your files opens by itself. With other protocols, press `Alt-PgUp`.

| Key | Does |
|---|---|
| `Space` | Tags a file, or takes the tag off |
| `*` | Tags every file in the folder |
| `Enter` | Opens a folder, or sends the tagged files. With no tags, it sends the file you're on |
| `F10` | Sends the tagged files, wherever you are |
| `Backspace` | Goes up a folder |
| Letters | Jump to a name |
| `F2` | Opens your system's own file window |

You can also drop files on the Starmate window. If the board isn't ready yet, they wait, and the tab shows how many. They go as soon as the board starts receiving with Zmodem.

## While it runs

The tab shows how far it is, so you can use other tabs meanwhile. `Esc` stops it. Simulated speed doesn't slow transfers down.

## If it doesn't work

- **Nothing happens:** the board and Starmate must use the same protocol.
- **It keeps failing:** try Zmodem, or Ymodem if the board has no Zmodem. Ymodem-G can't repair errors.
- **An Xmodem file is a little too long:** Xmodem fills up the last piece, and doesn't send the real size.

---

Back to [Starmate help](README.md)
