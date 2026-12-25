# Swell Rush remote settings

`levels.json` is downloaded by the Swell Rush app (from `https://eyalmagen.github.io/swell-levels/levels.json`).
A new file is saved on one launch and used from the next, so a level never changes while it is being played.
The debug switch is the exception: it applies as soon as it arrives. No network, or a broken file: the app keeps
the last good copy, or the built-in levels.

This repo is public: anyone can read it, only its owner can change it. **Never put a password or a key in it.**

**Before every push**, check the file from the game repo:

    dotnet run -c Release --project tools/LevelCheck -- ../swell-levels/levels.json

## Format

Every key except `format` can be left out; missing = the built-in value. A file with an out-of-range value is
rejected whole.

| key | built-in | range | meaning |
|---|---|---|---|
| format | | 3 | required |
| version | | text | shows in logs |
| debug | false | true / false | every level open for **every player**. Must be false once the game is public |
| testers | [] | list of codes | every level open only on these phones (code: Settings, next to the version) |
| speedFirst / speedLast | 10 / 12.5 | 6..14 / 6..16 | wave speed, level 1 -> 100 (m/s) |
| cuesFirst / cuesLast | 6 / 24 | 3..30 / 3..60 | moves asked in a level |
| gapFirst / gapLast | 7 / 3.6 | 3..16 | beats between moves |
| windowFirst / windowLast | 1.3 / 0.85 | 0.6..2 | room for bad timing |
| star2 / star3 | 6 / 8 | 1..9 / 2..9.9 | judges' score for the stars |
| seedOffset | 0 | 0..100000 | a different set of waves |
| adFirstLevel / adFirstFreeRuns | 8 / 5 | 3..100 / 1..100 | no full-screen ads below this level / before this many Free Surf runs |
| adRunsBetween | 2 | 2..50 | run ends between two ads (2 = at most every 3rd) |
| adMinGapSeconds / adSessionGrace | 150 / 120 | 60..3600 / 30..3600 | least time between ads / no ads this long after opening |
