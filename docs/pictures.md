# Pictures from a board

Some boards send real pictures, in a format called Sixel. Starmate shows them right between the text. There's nothing to turn on, and a board can ask whether it works.

A picture behaves like text: it scrolls, new text covers it, and you can look back at it in the [scrollback](scrollback.md). At a [simulated speed](speed.md) it appears line by line.

- **[Screenshots](screenshots.md)** have the picture.
- **[Recordings](recordings.md)** show it again, if it came while you were recording.
- **GIFs** leave it out for now. The text stays in its place.
- **Copying, [logs](logs.md) and saved screens** have only the text.

In a very long session full of pictures, the oldest ones leave the scrollback first. Their lines stay, but empty.

If a board has pictures and doesn't show them, it may only look for another terminal by name. Its sysop can change that.

## For sysops

- Ask with `ESC[c` or `ESC[<c`, and look for a 4 in the answer.
- A character is 8 by 16 dots, so the screen is 640 by 400. Starmate shows each eighth column twice, so that a picture lines up with the text.
- Start with `"1;1` for square dots. Without it they're twice as high as they are wide.
- A picture can have 256 colors, and they stay set for the next one.
- Afterwards the cursor is in the last row of the picture, at its left side. Turning off DEC mode 80 draws at the top of the screen and leaves the cursor alone.

---

Back to [Starmate help](README.md)
