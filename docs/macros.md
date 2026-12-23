# Macros

A macro is text that a function key sends to the board. Two are ready to use:

| Key | Sends |
|---|---|
| `F2` | Your user name for this board, then Enter |
| `F3` | Your password for this board, then Enter |

For the first 30 seconds, the keys that log you on are shown at the bottom right. You can also click them. They go away once your password is sent.

They use the name and password saved in the phonebook. If a board has none saved, it gets the key itself instead, because some boards use function keys too.

## Protection for your password

Sent at the wrong moment, a password could show up in a chat room or a message. So 20 seconds after you connect, or once it has been sent, any macro with your password in it asks first. Press `Y` to send it. `Enter` alone doesn't.

## Make your own

Press `Alt-M`. Choose a key with the arrows, or just press it, then press `Enter` and type what it should send. `Left` and `Right` switch between plain, `Shift` and `Ctrl`.

Macros can be for all boards or only for this one. `Tab` switches between them. This board's macro wins when both have the same key.

`F1` is always Help, so it can't have a macro. `Shift-F1` and `Ctrl-F1` can.

## Codes

| Code | Does |
|---|---|
| `^M` | Enter |
| `^!` | Your user name |
| `^&` | Your password |
| `^$` | The memo from the phonebook |
| `~` | Waits half a second |
| `^#` | Hangs up |
| `^[` | Escape |
| `^A` to `^Z` | `Ctrl` and that letter |
| `^^` and `^~` | A plain ^ and ~ |
| `^\` and a name | Runs that [script](scripts.md). It has to be the whole macro |

These are Telemate's codes, apart from `^!`, which is new.

Use `^&` instead of typing a password into a macro. Macros are saved as plain text in `macros.txt`, but the phonebook's passwords are encrypted.

---

Back to [Starmate help](README.md)
