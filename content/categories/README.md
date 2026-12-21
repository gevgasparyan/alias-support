# BarKap word lists

The word content of the BarKap (ԲառԿապ) app, one file per app language:

| File | Language | Read by |
| --- | --- | --- |
| `words-2.json` | Armenian | apps that allow a word in two groups (1.0.3 after its December 2026 Expo update, and later) |
| `words-ru-2.json` | Russian | the same apps |
| `words.json` | Armenian | older apps; every older version reads it, so its address and format must not change |
| `words-ru.json` | Russian | older apps that have the Russian language |

The `-2` files are the real lists. In them, a word may be in two groups on purpose (for
example «սֆինքս» in cat breeds and in Egypt); the app never deals those two groups on the
same board. Older apps reject a file with such a repeat, so `words.json` and
`words-ru.json` hold the same lists with each repeated word kept in one group only.

**Don't edit the four files by hand.** They are made from the app's `data/words.json` and
`data/words-ru.json` by `scripts/old-app-words.py` in the app repository:

```
python3 scripts/old-app-words.py <this folder>
```

The app downloads its files in the background and uses each **from the next app start**.

The Russian file is a translation of the Armenian one:
- the same group ids, tiers and families;
- the same word order: Russian word *i* of a group is the translation of Armenian word *i*;
- the same `version`.

## Editing

1. Edit `data/words.json` and/or `data/words-ru.json` in the app repository (one group
   or family per line), keeping the two aligned.
2. **Increase `version` by 1 in both.** Apps only take a file whose `version` is higher
   than the one they have, so an edit without a new version is never picked up.
3. Leave `schema` at `1`. It changes only if the file format changes; apps ignore
   formats they don't know.
4. Run `scripts/old-app-words.py` with this folder, then push all four files.

The app rejects the whole file (and keeps its current words) if anything is wrong:

- a word is at most 14 letters, and appears only once within its group
  (in the `-2` files it may also be in one other group; in `words.json` it must be unique);
- every group needs an `id` without `:`, a `name` and at least 5 words;
- there must be at least 25 groups;
- every family needs at least 5 member groups, each existing and listed in `symbols`.

A word written as `["խնձոր", "food-apple"]` can appear as a picture card. The icon is
a [Material Community Icons](https://pictogrammers.com/library/mdi/) name; an unknown
name only drops the picture, the word stays.

When the board's words change, players who are in the middle of a level get a newly
dealt board at the same level number.
