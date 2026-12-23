# Scripts

A script does things for you: it logs on, collects your mail, or plays your daily turns while you do something else. The language is Telemate's, so its old scripts run here too.

## Let Starmate write one

1. Call a board and press `Alt-N`.
2. Log on as you always do.
3. Press `Alt-N` again.

The script opens in the [editor](editor.md). Look it over, press `F2` to save it, and choose whether it should run each time you call that board.

Your password is never written into it. The script says `^&` instead, which means the password saved in the phonebook. If the board hid something else that you typed, the script says so there.

## Run one

- Press `Alt-S` and choose. The script runs in the tab you're in. In the same list, `F6` edits a script, `Ins` starts a new one, `F2` renames and `Del` deletes.
- For every call, press `F6` in the dial window, go to **Script** and press `F2` to choose one.
- For a key, make a [macro](macros.md) of `^\` and the script's name.
- From the dial window, `Alt-S` starts a script in a tab of its own. It can call boards by itself.

While it runs, its name is at the bottom of the screen. `Alt-S` stops it. Each tab can run its own script, and they keep going while you look at another tab.

A question mark in front of a tab means its script wants to ask you something.

## What a script may do

Scripts can come from anyone, so Starmate asks you first when one wants to:

- open or change a file outside the scripts folder. Your logs and downloads can be read without asking, but not in [folders](folders.md) you chose yourself
- run a command on your computer
- call a board that isn't in your phonebook
- send your password later than three minutes into a call, or for a second time

`Enter` alone means no. A script never gets to see your password.

## Write one

Scripts are text files that end in `.scr`, in the scripts folder. [Folders](folders.md) shows where that is, and lets you choose another. `Alt-E` opens the editor. This one logs on:

```
set autostop,on           ; ends if the board hangs up

waitfor "Your name:"
put "^!"                  ; the name in the phonebook
waitfor "Password:"
put "^&"                  ; the password
waitfor "Main menu",60    ; for a minute at most
if not found
  alarm "Something went wrong"
  stop
endif
```

- `;` starts a comment.
- `put` sends text and Enter. With a comma at the end, it leaves out the Enter.
- `waitfor` ignores case and colors. It gives up after 30 seconds unless you say otherwise. `found` is then 0.

The same codes work as in macros: `^M` is Enter, `~` waits half a second, `^^` is a plain ^. Two quotes, `""`, make one inside text.

## Variables

```
integer turns
string  name

turns = 10
while turns > 0
  put "attack"
  waitfor "You win","You died","turns left"
  switch found
  case 1:
    turns = turns - 1
  case 2:
    exit
  endswitch
endwhile
```

Variables without a declaration work too. Numbers are whole. Compare with `=`, `<>`, `<`, `>`, `<=` and `>=`, and combine with `and`, `or`, `xor` and `not`.

There is `if`, `elseif`, `else`, `endif`; `switch`, `case`, `otherwise`, `endswitch`; `while`, `endwhile`; `repeat`, `until`; and `procedure`, `endproc`. `exit` leaves a loop, `return` leaves a procedure, `stop` ends the script.

Starmate sets these:

| Variable | Is |
|---|---|
| `found` | Which text `waitfor` saw: 1 for the first, 0 for none |
| `success` | 1 if the last command worked |
| `connected` | The board's number in the phonebook, 0 with no call, -1 if it isn't listed |
| `logging` | 1 if there is a log, 2 if it's paused |

Next: [all commands](script-commands.md)

---

Back to [Starmate help](README.md)
