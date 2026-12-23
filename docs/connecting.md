# Connecting

On the dial screen, press `M`, type an address and press `Enter`. That is all most boards need.

The last address you called is already filled in. Press `Enter` to call it again, or just start typing to replace it.

## Fields

- **Address:** a name such as `bbs.starbase21.net`, or a number. You can also paste `host:port` or a `telnet://` or `ssh://` link.
- **Port:** 23 for Telnet and 22 for SSH, unless the board says otherwise.
- **Type:** Telnet for most boards. SSH is encrypted. See [Secure boards](secure.md).

## Keys

| Key | Does |
|---|---|
| `Tab` | Next field |
| `Left` or `Right` | Change the last address instead of replacing it |
| `F2` | Save the address to the phonebook. You only need to type a name. It suggests a tab name, and typing replaces it |
| `Esc` | Close without connecting |

## What a phonebook entry can hold

Press `F6` on the dial screen to change a board.

- **Tab name:** a short name, up to 8 letters, for the tab at the bottom.
- **Username** and **Password:** what you log on with there. See [Passwords](passwords.md).
- **Script:** a [script](scripts.md) to run each time you call. `F2`, or a click on the arrow, lists yours.
- **Key file:** signs you in to an SSH board in place of a password. `F2` lists the keys on your computer. See [Secure boards](secure.md).
- **Memo:** anything you want to remember.
- **Speed:** a [simulated speed](speed.md) for this board only.
- **Blink:** some boards use bright backgrounds in place of blinking. Choose **Bright colors** if a board blinks where it shouldn't.

## Coming from SyncTERM

Open the Dial menu and choose **Import from SyncTERM**. Starmate finds the list by itself, or asks you for it. Boards you already have are skipped, and saved passwords are encrypted.

## More than one board

Each connection gets its own tab at the bottom. Press `Alt-D` to go back to the dial screen and call another. You can have nine at once.

## If it doesn't connect

- **The address wasn't found:** check the spelling.
- **No answer:** the board may be down, or a firewall is in the way.
- **Nothing is running on that port:** check the port number.

---

Back to [Starmate help](README.md)
