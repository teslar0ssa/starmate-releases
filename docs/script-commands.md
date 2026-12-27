# Script commands

The words after a command are yours to fill in. Where a result comes back, it needs a variable.

## The board

| Command | Does |
|---|---|
| `put text` | Sends text and Enter. A comma at the end leaves out Enter |
| `waitfor text, text, seconds` | Waits for one of them. The limit counts for the next ones too, and 0 is no limit. Up to 128 values fit |
| `waituntil time` | Waits for a time, like "23:30:00" |
| `when text, answer` | From now on, answers that text whenever it comes. An empty answer ends that |
| `whenidle seconds, text` | Sends text when nothing has happened for that long |
| `get text`, `getch text` | A line, or a character, from the board |
| `comincount n` | How much has come in that wasn't read yet |
| `clear com`, `clear key` | Skips it, or skips the keys you pressed |
| `delay n` | Waits, in tenths of a second |

## Calling

| Command | Does |
|---|---|
| `dial boards` | Calls the first that answers, by number, name or address: `dial "3 5 SB21"` |
| `hangup` | Hangs up. The script goes on |
| `opentab board, script` | Calls a board in a new tab, and runs a script there |
| `showtab` | Brings this tab to the front |

## The screen and you

| Command | Does |
|---|---|
| `print text, number` | Shows them, only to you |
| `input text`, `inputch text` | A line, or a key, that you type |
| `at column, row` | Moves the cursor. The first of both is 0 |
| `clear text` | Clears the screen |
| `alarm text` | Calls you, and waits for Enter |
| `screenrow row, text` | A row of the screen. The first is 0 |
| `wherex n`, `wherey n` | Where the cursor is |
| `image file` | Adds the screen to a file |
| `keystroke keys` | Presses Starmate's own keys |

## Text and numbers

| Command | Does |
|---|---|
| `concat text, more` | Adds more to the end |
| `length text, n` | How long it is |
| `strpos text, part, n` | Where a part begins, or 0 |
| `substr text, from, length, result` | Takes a part |
| `strins text, part, at` | Puts a part in |
| `strdel text, from, length` | Takes a part out |
| `strset text, part, from, length` | Writes over a part |
| `atoi text, n` and `itoa n, text` | Text to number, and back |
| `random most, n` | A number from 1 to the most |
| `date text`, `time text` | Today, and now |

## Files

| Command | Does |
|---|---|
| `receive "z"`, `send "z", files` | A transfer: Z is Zmodem, Y Ymodem, G Ymodem-G, X Xmodem, O Xmodem-1K, K Kermit |
| `open`, `create`, `append file` | Opens a file to read, or to write |
| `read text`, `readch text` | A line, or a character. `success` is 0 at the end |
| `write text, number` | Writes a line. A comma at the end leaves the line open |
| `seek n`, `tell n`, `close` | Where in the file, and closing it |
| `fileexist file, n` and `filesize file, n` | Is it there, and how big |
| `rename file, name` and `delete file` | As they say |
| `chdir folder` | The folder for files from now on |
| `logon name`, `logoff`, `logpause`, `logresume` | The log |
| `record name`, `recordoff` | The recording |

## Other

| Command | Does |
|---|---|
| `stop` | Ends the script |
| `script name` | Goes on with another script |
| `dos command` | Runs a command, after asking you |
| `exittelemate` | Quits Starmate |
| `set setting, value` | Changes a setting, until the script ends |
| `query setting, variable` | Reads one |

## Settings

| Setting | Is |
|---|---|
| `autostop` | `on`: the script ends when the call does |
| `scriptecho` | `off`: hides what the board sends |
| `zautodownload` | `off`: Zmodem waits for `receive` |
| `dialattempt` | 1 calls each board once, 0 goes on until one answers, and more is how many calls to make |
| `dialpause` | Seconds between rounds. 5 is the least |
| `alarmtime` | Seconds until an alarm goes away |
| `speed` | Simulated speed |

Only for `query`: `board`, `phone` (the address), `user`, `memo`, `type`, `total` (calls), `lastcall`, `tab`, `tabs`, `dirdownload` and `dirscript`.

Settings about modems and DOS are accepted and do nothing, so old scripts still run.

---

Back to [Scripts](scripts.md)
