# Passwords

You can save a user name and password with each board. Highlight the board, press `F6`, and fill in **Username** and **Password**. The password is never shown, only dots.

When a board asks, press `F2` to send your user name and `F3` to send your password. The keys are shown at the bottom right while you log on. You can change them in [Macros](macros.md).

Later in the call, Starmate asks before it sends your password, so a stray key can't show it to everyone.

Saved passwords are encrypted before they are written to the phonebook file. Only your own login on this computer can open them, so there is nothing extra to type. This happens from the first password you save, with or without a master password.

## How it works

Starmate makes a long random key and encrypts every password with it. Windows then locks that key, using a secret it keeps for your Windows login. The locked key is in `key.txt`, next to your phonebook. Another Windows user, or someone who copies both files, can't unlock it.

If you reinstall Windows, or someone else resets your Windows password for you, Windows may no longer be able to unlock the key. You would then type your passwords again. Changing your own Windows password is fine. A master password avoids this, because it doesn't depend on Windows.

### On Linux

Your desktop's keyring does what Windows does above, so saving a password asks nothing extra. GNOME Keyring and KWallet both work. If the keyring is locked, unlock it and try again. Starmate never replaces a key it can't reach without asking first.

Without a keyring, for example on a computer with no desktop, Starmate asks you to choose a master password before it saves the first one.

### On a Mac

Your Keychain does what Windows does above. It gives Starmate's key only to Starmate, so macOS may ask you once after each update. If you say no, your passwords stay locked until you say yes.

## Master password

For more protection, choose **Master password** in the Options menu. Starmate then asks for it once each time it runs, when it first needs a saved password. To go without one again, save it empty.

There is no way to recover a forgotten master password. The boards stay in your phonebook, but you would have to type their passwords again.

## Moving to another computer

Without a master password, saved passwords only work with the login that saved them. To move them, set a master password first, then copy both `phonebook.txt` and `key.txt`.

## What encryption can't do

- Telnet sends everything unprotected, including your password. This is true of every Telnet program. [SSH](secure.md) doesn't have this problem.
- A program running under your own login could read what Starmate can read.

Use a different password for every board.

---

Back to [Starmate help](README.md)
