# BarKap word lists

The word content of the BarKap (ԲառԿապ) app, one file per app language:

- `words.json`: Armenian. Every app version reads this file, so its address and format
  must not change.
- `words-ru.json`: Russian, read only by apps that have the Russian language (1.0.2 and
  later after their update). Older apps never ask for it.

The app downloads both in the background and uses each **from the next app start**.

`words-ru.json` is a translation of `words.json`: the same group ids, tiers, families
and word order (Russian word *i* of a group is the translation of Armenian word *i*).
When you change a group in one file, make the same change at the same position in the
other, and keep both files at the same `version`.

## Editing

1. Edit `words.json` and/or `words-ru.json` (one group or family per line).
2. **Increase `version` by 1.** Apps only take a file whose `version` is higher than the
   one they have, so an edit without a new version is never picked up.
3. Leave `schema` at `1`. It changes only if the file format changes; apps ignore
   formats they don't know.

The app rejects the whole file (and keeps its current words) if anything is wrong:

- every word must be unique across all groups (case-insensitive) and at most 14 letters;
- every group needs an `id` without `:`, a `name` and at least 5 words;
- there must be at least 25 groups;
- every family needs at least 5 member groups, each existing and listed in `symbols`.

A word written as `["խնձոր", "food-apple"]` can appear as a picture card. The icon is
a [Material Community Icons](https://pictogrammers.com/library/mdi/) name; an unknown
name only drops the picture, the word stays.

When the board's words change, players who are in the middle of a level get a newly
dealt board at the same level number.
