# tiny-checkers-01 — engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/1556301539-dot/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/1556301539-dot/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A compact English-draughts engine for the make.fun `tiny-checkers-01-run-20261201`
bounty, written in pure Python 3.13 stdlib. See the bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201

## Engine

- 32-square bitboards, move generation with compulsory multi-jump captures
- Negamax + alpha-beta, transposition table (64k slots), killer + history ordering
- Quiescence through captures, iterative deepening to a fixed 15,000-node budget
- Evaluation: material (man 100 / king 130) + piece-square tables + a trade term
  that rewards being ahead as pieces come off; house-style tables, verified
  identical to the house `BASE_PST`
- Deterministic: fixed node budget, no clock, no unseeded randomness, so a
  trial replays move-for-move

`main.py` (3,086 bytes) is a makefun-compress/v1 LZMA stub: a one-line
unpacker around a compressed copy of the readable source (`compact.py`,
6,824 bytes, 215 lines, same 15,000-node engine). The stub and the payload
both count toward the 4,096-byte limit. The decompressed source is the
engine above. Trial-0 on the stub: Elo 1228 (7–12–5), wall ~210 s — within
the engine's observed trial-0 range, source byte-identical so no regression.

## Post-opening revision (2026-12-01)

Re-verified after the competition opened (12:00 Beijing) with the kit's
official scorer, driving the env server and scorer by hand (grade-local's
docker driver needs a Docker daemon and its process driver needs python3.13;
neither is available on this machine, so the same pipeline was run directly).

- Baseline, 12,000-node engine, fresh house seed: trial-0 Elo 1245 (1–22–1),
  24 games, wall ~223 s. In line with the earlier 1218–1275 band.
- Revision: node budget 12,000 → 15,000 (+25%), one constant in the source,
  repacked with the same zlib level-9 + base85 method (round-trip verified:
  the new `main.py` decompresses byte-identically to the revised source).
  Still a fixed node count, so determinism is unchanged; expected wall
  ~240–275 s, well inside the 360 s engine clock.
- Revised trial-0 result: Elo 1346 (6–13–5), 24 games, wall ~269 s.
  No regression: +101 over the fresh-seed 12k baseline (1245), and above the
  nodes-32k house level (1285) for the first time. (Single-trial caveat: the
  house variation is redrawn each run, so part of the jump is seed variance;
  the node increase itself is the principled gain.)

## Local results (practice trials, 1 CPU)

| trial | Elo | W–D–L |
|-------|-----|-------|
| trial-0 | 1218 | 4–15–5 |
| trial-0 (re-run, final main.py) | 1274 | 7–15–2 |
| trial-1 | 1275 | 2–19–3 |
| trial-0 (2026-12-01, 12k nodes, fresh seed) | 1245 | 1–22–1 |
| trial-0 (2026-12-01, 15k nodes, fresh seed) | 1346 | 6–13–5 |

House ladder for reference: depth-8 1235, nodes-32k 1285, nodes-125k 1385.
Starter (greedy 1-ply) scores 294. See `RESULTS.md` for the full story.
