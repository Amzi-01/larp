# Achievements

larp can show the title's achievements while you play. larp has no Xbox Live, so without this
the title's awards go nowhere.

- **Popup:** when an achievement unlocks, a notice with its icon slides in at the top right,
  with a short chime.
- **F5:** shows or hides a page with every achievement: what is unlocked (and when), progress
  bars for the progressive ones, and hidden ones masked until unlocked.
- **Force on-foot mode** (keyboard driving) moved from F5 to **F4**.

## Setting it up

larp ships no achievement names or icons. Build the list once from your own copy of the
title's trophy set (a folder with `tropconf.json`, `tropmeta_<language>.json` and
`tropNNNN.png`):

```pwsh
pwsh tools\achievements-pack\make-pack.ps1 -Source <trophy folder> -Out <larp folder>\achievements
```

`-Language` picks the names' language (default `en-US`). The `achievements` folder goes
beside larp's `bin` folder. Without it, nothing is hooked and nothing changes.

The script also copies the popup sound (`tools/achievements-pack/sound.wav`) into the
folder as `sound.wav`. Replace that file with any `.wav` to use your own sound, or delete
it to hear the built-in chime.

## How it works

- larp watches the entry of the title's award routine (build 1.0.2.1 only; checked by its
  first bytes, so other builds simply skip it). Its arguments give the achievement's number and
  percent.
- Progress is kept in `achievements\progress.txt`. **Save files are never opened.** Loading a
  save credits what it has earned, because the title awards those again on load. Several at
  once show as one "credited" notice.
- The platinum is given when every other achievement is unlocked.
