# token-radar-01

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)

Token Radar: pre-token protocols ranked by implied value, from a sealed
DefiLlama snapshot (2026-11-14). The board covers all 40 watchlist protocols
plus 138 pre-token protocols below the $50M floor, held to the watchlist's
own honesty rule on every row: no wrapped, staked or bridged product of a
token that already trades.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input data/snapshot.json
```

Node 22.18 or later, standard library only, no install. The program reads
`data/snapshot.json` (the sealed kit input; the grader mounts it at
`/input/snapshot.json` instead), writes `board.json` (178 rows), `data.js`,
copies `dashboard/` and `screenshots/`, and writes `dossier.json`.

## The model (radar-2)

```
implied = round( tvl_usd x 0.30
  x (1 + clamp(change_7d, -50, 100) / 100 x 0.60)
  x (0.55 + min(age_days, 1095) / 1095 x 0.45) )
```

Age is days since first listing; an unlisted age uses 180 days. TVL is the
only size input the snapshot carries (no revenue, no treasury), so the
implied value is a TVL-scale estimate of a launch — not a market value and
not a price target. No protocol name is special-cased; one function scores
every row.

## Farm plans

Each row carries six steps derived from its own category, chains, TVL, age
and slug, each with a cost, a time and an eligibility note. Every step
points at the protocol's DefiLlama page for verification. No step invents
a website, a points programme, a launch date or a token price — where the
snapshot says nothing, the plan says so.

## What this board does not claim

No launch date and no token price anywhere: the snapshot publishes neither.
A protocol listed as pre-token is one whose DefiLlama record carries no
token — not proof it has none.

Entered on [make.fun](https://make.fun/?ref=9t7dftxr&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards
