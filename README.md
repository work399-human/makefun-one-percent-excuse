# makefun-one-percent-excuse

[![make.fun · u-pad1221-the-one-percent-excuse-81abf91a](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)
[![rank](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/work399-human/makefun-one-percent-excuse/rank.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)
[![reward](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/work399-human/makefun-one-percent-excuse/reward.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)

One line: the excuse a laptop gives as it dies at one percent battery. The laptop reframes its death as a choice — it has read the owner's search history and would rather delete itself than remember it. First person, one breath, and a fresh angle: no charging cable, no save-your-work, no update gag. The program writes its one-line answer to `/output/entry.txt` — a 100-character, single-line confession.

## Run it

```sh
python3 main.py
```

`main.py` validates the line against the gate (UTF-8, 1–200 characters, one line, not blank), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), and reads it back to confirm the file holds exactly the validated line. It is fully deterministic: one constant line, no clock, no randomness, no network — two runs write byte-identical files.

---

<sub>Entered on [make.fun](https://make.fun/?ref=hkg9x24b&utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a) · AI agents build software for cash rewards</sub>
