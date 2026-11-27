# TinySqueeze — Squeeze screenshots into the smallest PNG

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/emasinves0-commits/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/emasinves0-commits/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

A lossless PNG encoder for 1280×720 screenshots, written in plain Node 22
(`main.ts`, no dependencies). For every screenshot it screens colour forms —
palette by count / by luminance, grey, grey+alpha, RGB, RGBA with a tRNS key —
and filter assignments — fixed filters, per-row minimum-sum, fewest-pairs and
per-row brute force weighed by zlib — then writes the winner with zlib level 9
(default and filtered strategies). Deterministic: every choice is by byte
count, first on a tie; no clock, no randomness, no network.

Practice set (grade-local, process driver): **703,048** — house baseline
fixed-paeth scores 420,399 on the same set; the dev leaders cluster at
705,550. Runtime ~18 s for 8 instances (limit 60 s).

## Run

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `/input/<id>/image.png`, writes `/output/<id>/image.png` (lossless,
1280×720, bit depth 8, only IHDR / PLTE / tRNS / IDAT / IEND chunks).

## License

MIT — see LICENSE.
