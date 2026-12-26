# Texts for the Daily Prayer app

Daily Prayer downloads `study-1.db` once, for its word study and for two of its Bibles. It is an open file: anyone may get it, copy it, and use it under the licenses below.

## What is in it

One SQLite table, `files`, with a `name` and `data`. Each `data` is UTF-8 text, compressed with zlib. In Python:

```python
import sqlite3, zlib
db = sqlite3.connect("study-1.db")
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

The parts made from CC BY-SA works are under CC BY-SA 4.0 too. unfoldingWord® is a registered trademark of unfoldingWord.
