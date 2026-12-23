# Spellcheck

In [chat mode](typing.md), a misspelled word gets a wavy line under it. Nothing is changed for you, and you can send the line as it is.

Press `Alt-S`, or click the word, to see suggestions. `Enter` puts in the one you choose. The last choice adds the word to your own list, so it's never marked again.

Capital letters don't matter. Web addresses, commands that start with `/`, words with digits and drawn-out words such as "sooo" are left alone. So are abbreviations in capitals.

## Your own words

They're in `words.txt`, in the folder with your phonebook. It has one word on each line, and you can edit it. Starmate also knows words boards use, such as sysop and brb.

## Other languages

English is built in. To add another language:

1. In the Options menu, choose **Spelling**, then **Open the dictionaries folder**.
2. Put the language's two files there. Their names end in `.aff` and `.dic`, such as `de_DE.aff` and `de_DE.dic`.
3. Choose **Spelling** again, and turn it on.

These are Hunspell dictionaries, the kind LibreOffice and Firefox use. LibreOffice's extension site has free ones for many languages. What you download there ends in `.oxt`. That's a zip file, so add `.zip` to its name and open it to find the two files.

Several can be on at once, and a word is right if any of them has it. Turn them all off to turn spellcheck off.

Boards use the old PC characters, which lack some letters. Accents they don't have are ignored. Languages with their own alphabet, such as Greek and Russian, can't be used.

---

Back to [Starmate help](README.md)
