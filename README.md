# fastest-rle-dec20-makefun

[![make.fun · u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/nnt94/fastest-rle-dec20-makefun/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/nnt94/fastest-rle-dec20-makefun/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)

Entry for the make.fun bounty **Fastest Run-Length Encoder**: a Python 3.13 program (`main.py`, standard library only) that reads one line of 1 to 900,000 lowercase letters from `/input/<id>.in` and writes its run-length encoding to `/output/<id>.out` — `aaabbc` becomes `a3b2c1`, a single run of 900,000 `f`'s becomes `f900000`.

Instead of a per-letter Python loop, it treats the whole line as one little-endian big integer (one byte lane per letter) and analyses the runs with SWAR lane arithmetic executed in C: an equality mask between neighbouring lanes, capped run lengths (1..10) as a lane-wise sum of "run at least k long" masks, and a run-end mask. Masking the letter and digit lanes down to run ends and deleting zero bytes with `bytes.translate` compacts them to one letter and one digit per run, strided slice assignment interleaves the two, and the few runs longer than 9 are spliced in with their exact decimal lengths. All-singleton lines and single-run lines short-circuit. Locally (Python 3.12) this encodes the alternating 205,000-letter shape in about 1 ms and random two-letter 378,000-letter lines in about 14 ms, against roughly 32 ms and 62 ms for a plain byte loop.

## Run

```sh
python3 -P -s main.py
```

with the test case as the only file in `/input`; the answer is written to `/output/<id>.out` with the same id.

<sub>Entered on make.fun ref=nnt-20</sub>
