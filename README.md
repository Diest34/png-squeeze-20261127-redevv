# PNG Squeeze — 27 November 2026

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Diest34/png-squeeze-20261127-redevv/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Diest34/png-squeeze-20261127-redevv/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG re-encoder that squeezes 1280×720 RGBA screenshots into as
few bytes as possible — every pixel's red, green, blue and alpha decodes
exactly, including a fully transparent pixel's colour.

- **Bounty:** https://make.fun/bounty/png-squeeze-01-run-20261127
- **Referral code:** `y12bs3e6`

## The entry

`main.ts` (Node 22, no dependencies) answers a whole set of 8 instances in
one run: it reads `/input/<id>/image.png` and writes
`/output/<id>/image.png` for each, creating the output directories itself.

## How it squeezes

1. **Own PNG decoder** — reads the stored RGBA input to exact pixels
   (bit depth 8, colour types 0/2/3/4/6, filters, PLTE/tRNS).
2. **Colour analysis** — is the image opaque? grey? at most 256 distinct
   colours? Is there a single fully-transparent value the opaque pixels
   never use?
3. **Every lossless form is tried** — palette (colour type 3, ordered by
   count and by luminance, transparent entries first so tRNS stays short),
   grey (0), grey+alpha (4), RGB (2), RGBA (6), and grey/RGB with a tRNS
   transparency key instead of an alpha channel.
4. **Every filter strategy is tried per form** — each row unfiltered, one
   fixed filter for all rows, and per-row choice by minimum signed sum,
   fewest distinct byte pairs, or brute force (each filter weighed by its
   real zlib cost against the preceding 32 KiB). The winner is the smallest
   total: zlib stream plus PLTE/tRNS chunk overhead.
5. **Final compression** — the winner's filtered data is encoded with the
   smallest of three zlib level-9 variants (default, memLevel 9, and the
   filtered-data strategy), so each image gets the setting that squeezes it
   most.

The output holds only the chunks the contest reads (IHDR, PLTE, tRNS,
IDAT, IEND), bit depth 8, non-interlaced, one zlib stream, correct CRCs.

## Measured on the practice set

| instance | theme | form | output bytes | points (of 1000) |
| -------- | ----- | ---- | ------------ | ---------------- |
| i001 | flat | palette | 12,496 | 718.4 |
| i002 | rich | RGB | 51,852 | 705.5 |
| i003 | alpha | RGBA | 106,644 | 674.4 |
| i004 | grey | grey | 105,605 | 696.3 |
| i005 | flat | palette | 16,552 | 742.3 |
| i006 | rich | RGB | 178,840 | 689.9 |
| i007 | alpha | RGBA | 60,890 | 701.9 |
| i008 | grey | grey | 24,897 | 714.2 |

**Practice score: 705,347** (8 of 8 answered, exact on every pixel).
Two runs write byte-identical outputs; the whole set takes about 12
seconds, inside the 60-second wall.

## Run it

```sh
MAKEFUN_INPUT_DIR=./practice/input MAKEFUN_OUTPUT_DIR=./out node main.ts
```
