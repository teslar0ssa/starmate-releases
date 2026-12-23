# Secure boards

Telnet sends everything as it is, so anyone in between can read it. SSH encrypts the whole call, including your password. Use it if the board has it.

While a call is encrypted, the **SEC** light is on. Click it, or choose **Connection security** in the Terminal menu, to see the details.

## Calling one

Choose **SSH** as the type when you connect or edit a board. The port becomes 22, unless the board says otherwise.

SSH asks who you are first. Starmate uses the name and password you saved with the board, or asks for them. Some boards then ask again on their own screen, and `F2` and `F3` work there as usual.

Some boards let new callers in over SSH with a name such as `bbs` or `new`. The board's website may say which.

You can also type `ssh://name@board.example` as the address.

## Signing in with a key

A key can take the place of a password for SSH. It's a pair of files: the private one stays with you, and the public one, which ends in `.pub`, goes to the board. Not every board takes them, so ask its sysop.

1. If you don't have a key, open a terminal and run `ssh-keygen -t ed25519`. Windows and Linux both have it.
2. Give the board the text in the `.pub` file.
3. Press `F6` on the board, and choose SSH as its type.
4. In **Key file**, press `F2`. It lists the keys in your `.ssh` folder, where `ssh-keygen` puts them. For one somewhere else, choose **Another file**, and the private file, the one without `.pub`.

If the key has its own password, Starmate asks for it the first time you use the key, and remembers it until you close Starmate. It is never saved. If the board doesn't accept the key, Starmate asks for your password instead.

Ed25519, ECDSA and RSA keys work. A key in PuTTY's own format has to be exported first: in PuTTYgen, use **Export OpenSSH key** in the Conversions menu.

## Knowing it's the right board

Encryption only helps if the right board is at the other end. Each secure board has an identity that can't be copied. Starmate accepts it the first time you call, and checks it on every call after that, before your name or password is sent.

If the identity has changed, Starmate stops and asks. There are two reasons it can happen:

- The sysop set the board up again, or moved it.
- Something between you and the board is pretending to be it.

Starmate can't tell which. If you're not sure, choose **No** and ask the sysop, some other way than through this call. If you choose **Yes**, the new identity replaces the old one.

The identities are in `identities.txt`, next to your phonebook.

## If it doesn't connect

- **That port doesn't answer as SSH:** the type and port don't belong together.
- **Is set to TelnetS:** Starmate doesn't have TelnetS any more. Press `F6` on the board and choose SSH if it has that. With Telnet, your password isn't protected.
- **Couldn't agree on encryption:** the board only knows methods that are too old to be safe, or that Starmate doesn't have.
- **This board only takes keys:** a password won't do. Set a key file with `F6`.

Older boards often use older encryption. Starmate still accepts the kinds they need, but only when a board has nothing better.

---

Back to [Starmate help](README.md)
