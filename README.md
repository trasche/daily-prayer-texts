# Texts for the Daily Prayer app

Daily Prayer downloads `study-2.db` once, for its word study and for two of its Bibles. Versions before 2.16 use `study-1.db`, which has fewer texts. Both are open files: anyone may get them, copy them, and use them under the licenses below.

## What is in it

One SQLite table, `files`, with a `name` and `data`. Each `data` is UTF-8 text, compressed with zlib. In Python:

```python
import sqlite3, zlib
db = sqlite3.connect("study-2.db")
for name, data in db.execute("SELECT name, data FROM files"):
    print(name, len(zlib.decompress(data)))
```

## Who made the texts

| Work | Credit | License | Changes |
|---|---|---|---|
| Literal Text | The original work by unfoldingWord is available from [unfoldingword.org/ult](https://www.unfoldingword.org/ult). © 2022 unfoldingWord | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Without footnotes and layout; words linked to STEP Bible's; 2 Timothy 3:2-5 also set as a list |
| [Free Bible Version](https://ebible.org/engfbv/) | © 2018 Dr. Jonathan Gallagher, who does not necessarily endorse this app | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Layout |
| [STEP Bible](https://www.stepbible.org/) data | STEP Bible, Tyndale House, Cambridge | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Selected and rearranged |
| [UBS dictionaries](https://github.com/ubsicap/ubs-open-license) of Biblical Hebrew and New Testament Greek | © United Bible Societies, 2023 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Selected and rearranged; also used for the word families |
| Translation Words, shortened | The original work by unfoldingWord is available from [unfoldingword.org/utw](https://www.unfoldingword.org/utw). © unfoldingWord | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Without the advice for translators, the stories and the number lists |

These are in `study-2.db` too. They are in the public domain, and shown in the app with some changes in layout:

- Brown, Driver and Briggs, *A Hebrew and English Lexicon of the Old Testament* (1906)
- *International Standard Bible Encyclopedia*, James Orr, general editor (1915)
- *Nave's Topical Bible*, Orville J. Nave (1896)
- Robert B. Girdlestone, *Synonyms of the Old Testament* (1871)
- Richard Chenevix Trench, *Synonyms of the New Testament* (first published 1854)

The parts made from CC BY-SA works are under CC BY-SA 4.0 too. unfoldingWord® is a registered trademark of unfoldingWord.

## The songs

`songs.json` has the songs of the app's Singing tools. The app looks for it when it opens, at most every 6 hours, so a change here reaches every phone without a new version of the app.

- `traditional`: old songs with their words, which are in the public domain in the United States. Most are from the [Open Hymnal Project](http://openhymnal.org/).
- `contemporary`: only the title, who made it, and links. Their words and music belong to their owners.
- To change it, edit the file and set `updated` to today. Keep `format` at 1. If the file has a mistake, the app goes on with the last good one.
