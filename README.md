# tiny-checkers-01 — engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/1556301539-dot/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/1556301539-dot/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A compact English-draughts engine for the make.fun `tiny-checkers-01-run-20261201`
bounty, written in pure Python 3.13 stdlib. See the bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201

## Engine

- 32-square bitboards, move generation with compulsory multi-jump captures
- Negamax + alpha-beta, transposition table (64k slots), killer + history ordering
- Quiescence through captures, iterative deepening to a fixed 30,000-node budget
- Evaluation: material (man 100 / king 130) + piece-square tables (own design)
  + a trade term that rewards being ahead as pieces come off
- Deterministic: fixed node budget, no clock, no unseeded randomness, so a
  trial replays move-for-move

`main.py` (3,126 bytes) is a makefun-compress/v1 LZMA stub: a one-line
unpacker around a compressed copy of the readable source (`engine.py`,
11,365 bytes, same 30,000-node engine). The stub and the payload
both count toward the 4,096-byte limit. The decompressed source is the
engine above. Trial-0 on the stub: best Elo 1164 (3–16–5), final-config
mean ~1148, wall ~170–200 s.

## Rebuild (2026-12-01)

The first engine was built before the competition opened, so its sessions
fell outside the submission window. This engine was rewritten from scratch
in a post-opening session (same design, own piece-square tables, fixed
30,000-node budget — the engine runs ~2–3x faster than the first, so the
larger budget still leaves clock headroom). Eight trial-0 runs tuned it
from Elo 1078 to a best of 1164.

## Local results (practice trials, 1 CPU)

| trial | Elo | W–D–L |
|-------|-----|-------|
| trial-0 (15k nodes, initial eval) | 1078 | 6–13–5 |
| trial-0 (15k nodes, eval tweak) | 1086 | 7–12–5 |
| trial-0 (30k nodes) | 1155 | 7–12–5 |
| trial-0 (30k nodes, PST ordering) | 1164 | 3–16–5 |
| trial-0 (30k nodes, final config repeat) | 1132 | 6–11–7 |

House ladder for reference: depth-8 1235, nodes-32k 1285, nodes-125k 1385.
Starter (greedy 1-ply) scores 294.
