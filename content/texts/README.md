# BarKap app texts

`texts.json` holds the BarKap app's texts in Armenian (`hy`) and Russian (`ru`). The app
downloads this file in the background and uses it **from the next start**. That happens
only when the file's `version` is higher than the version of the texts built into the app.

```json
{ "schema": 1, "version": 2, "hy": { "streakHelp": "…" }, "ru": { "streakHelp": "…" } }
```

## Changing a text

1. Edit the text under `hy` and/or `ru`. Keys are the ones in the app's
   `constants/strings.ts`.
2. Raise `version` by 1. Without that, apps that already have the file keep their copy.
3. Push to the `test` branch.

## Texts with values

Some texts have values filled in by the app. Write each value as a placeholder in braces:

```json
"bestStreak": "Լավագույնը՝ {days} օր"
```

A number can also choose a word form. `{days|день|дня|дней}` writes only the word, in the
form that matches the number, so put the number in front of it yourself:

```json
"streakCount": "{days} {days|день|дня|дней}"
```

The forms are:

- **Russian:** one / few / many (1 день, 2 дня, 5 дней; 11–14 take "many").
- **Armenian:** one / other.

Each text can only use its own values:

| Key | Values |
| --- | --- |
| `watchAdLabel`, `adReward` | `points` |
| `symbolCreated`, `taskFinished` | `name` |
| `reminderStreak`, `reminderStreakTonight`, `streakDays`, `streakCount`, `bestStreak`, `nextMilestone`, `milestoneReached`, `repairBody`, `repairCta` | `days` |
| `version`, `updateBody` | `version` |
| `dailyNew`, `coinsAmount`, `purchaseThanks` | `coins` |
| `loginDay` | `day` (a number) |
| `trophyProgress`, `tasksDone` | `done`, `total` |
| `groupsFound`, `groupsProgress` | `solved`, `total` |
| `winStreakLabel` | `streak`, `next` |
| `catchUpBody` | `day` (a date, already written out), `coins` |
| `catchUpDoneBody` | `day` (a date, already written out) |
| `unlockWithCoins` | `price` |
| `tutorialStep1`, `tutorialStep2` | `from`, `to` (words) |
| `instruction` | `count` (not in the file: the app spells out 3–6 as words) |

A text with an unknown placeholder or a stray brace is ignored, and the app keeps its own
text.

These texts hold logic and are always written by the app:

- `playLevel`: "Start game" or "Continue · level N"
- `winStreakPopup`
- `trophyNeed`, `trophyEarned`
- `nextReward`
- `reminderBodies`
- dates and month names

## Rules

- You can change:
  - a text;
  - a list of texts (`praise`, `howToPlaySteps`);
  - a set of named texts (`difficulty`, `taskNames`);
  - a text with values (above).
- The file can't add new texts. A key the app doesn't have is ignored.
- You can remove a key, or a whole language; the app then keeps its own text.
- Empty texts and values of a different shape are ignored, so a mistake can't break the app.
- When the app's own texts are changed in a new app release, the app's text version is
  raised to at least this file's version, so this file doesn't undo those changes.
