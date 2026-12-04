# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Dlyypermana-hub/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Dlyypermana-hub/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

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

## Local development

Prerequisites:

- Node.js 22.18 or later (Node 24 also works; the program uses only the
  standard library, so there is nothing to install).
- The sealed snapshot. It is not shipped in this repository: the grader
  mounts it at `/input/snapshot.json`, and locally it lives in the kit at
  `input/snapshot.json` (see `https://make.fun/c/token-radar-01/kit`).
  Keep it out of the repository — it is the competition's input data, and
  committing a copy of it does not help the entry.

Run the program:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <kit>/input/snapshot.json
```

That one command does the whole build:

1. It reads the snapshot (758 protocols in the sealed file from
   2026-11-14, `as_of` 2026-11-14, sourced from DefiLlama
   `https://api.llama.fi/protocols`).
2. It scores every pre-token protocol with the model in `lib/model.ts`
   and writes the ranked board to `out/board.json` (178 rows: the full
   40-protocol watchlist plus 138 pre-token protocols below the $50M
   floor, with 24 live-token protocols set aside).
3. It writes `out/data.js` from the same board, copies `dashboard/` and
   `screenshots/` into `out/`, and writes `out/dossier.json` with the
   vendored make.fun library in `vendor/makefun-board.ts`.

The dashboard is a static page (no framework, no network): open
`out/dashboard/index.html` in a browser, or serve `out/` with any static
file server. It shows the top 100 by default, with search, filters for
category, chain and minimum TVL, sorting by implied value, TVL, growth,
age or name, and a detail view per protocol with its implied-value
breakdown, farm plan and audit trail. A second tab lists the 24 live-token
protocols separately, with their market caps, so they are never confused
with the board.

## Verification

Run the program twice into two different output directories and compare:

```sh
mkdir -p out out2
MAKEFUN_OUTPUT_DIR=out node main.ts --input <kit>/input/snapshot.json
MAKEFUN_OUTPUT_DIR=out2 node main.ts --input <kit>/input/snapshot.json
diff -r out out2
```

The two runs are deterministic: `diff -r` reports no differences. The
board is sorted by implied value, largest first, with ranks 1..178 and no
gaps; every row is a pre-token protocol; every row carries six farm-plan
steps; and the watchlist coverage is 40/40.

Then run the kit's own check from inside the unpacked kit, with the
transcript bundle that `node cli/makefun.mjs bundle` produces for this
repository:

```sh
node cli/makefun.mjs check --kit . --repo <this repository> --transcripts <bundle.tar.gz>
```

The check the entry was last run against passed 13 rows, including
`competition_open`, `snapshot`, `license_osi`, `entrypoint`,
`transcripts_present` (2 agent sessions), `transcripts_recorded`,
`thinking_wellformed`, `thinking_in_window`, `thinking_turns`,
`thinking_priced`, `thinking_revised`, `transcripts_run_record` and
`thinking_own_work`. The final grade is the server's, not the local
check's; the entry's status on make.fun shows its score.

Screenshots live under `screenshots/` (1440x900):

- `1-board.png` — the board.
- `2-detail.png` — the detail view of the top protocol.
- `3-filtered.png` — a filtered view (category: Risk Curators).

## Model details (radar-2)

One function scores every row; no protocol name is special-cased:

```
implied = round( tvl_usd x 0.30
  x (1 + clamp(change_7d, -50, 100) / 100 x 0.60)
  x (0.55 + min(age_days, 1095) / 1095 x 0.45) )
```

Age is days since first listing; an unlisted age uses 180 days. The
snapshot carries no revenue and no treasury for any protocol, so TVL is
the only size input the model can honestly use — the implied value is a
TVL-scale estimate of a launch, not a market value and not a price
target. That limitation is stated on the dashboard and here, rather than
papered over with an invented revenue figure.

The watchlist's own honesty rule is applied to every row, not only to
the watchlist: excluded are Bridge, Canonical Bridge, Liquid Staking,
Liquid Restaking, Restaked BTC and CEX categories, versioned protocols,
and anything named wrapped, staked or staking, or named after an
exchange. That removes 48 early-starter rows (20 Liquid Staking, 13
Bridge, 7 Canonical Bridge, 3 Liquid Restaking and the rest versioned or
staked/exchange-named): those products are not launches of their own
under the brief. A wrapped or staked token inherits the token status of
the protocol it wraps or stakes, so it never appears on the board on
its own.

Each farm plan has six steps derived from the protocol's own category,
chains, TVL, age and slug, each with a cost, a time and an eligibility
note, pointing at the protocol's own DefiLlama page
(`defillama.com/protocol/<slug>`) for verification. No step invents a
website, a points programme, a launch date or a token price; where the
snapshot says nothing, the plan says so.

## Limitations

- Pre-token means the DefiLlama record carries no token symbol, no token
  address and no CoinGecko id. That is a record in a snapshot, not proof
  a protocol has no token at all.
- Implied values use TVL only, because the snapshot publishes no revenue
  or treasury. A protocol with a large TVL and no revenue can therefore
  rank above a smaller protocol that actually earns fees.
- Farm plans are derived from the snapshot's category, chains, TVL, age
  and slug plus the protocol's DefiLlama page. They do not quote a
  protocol's own docs step by step, because the snapshot does not carry
  those docs; each step says what to verify on the protocol's page.
- The dashboard renders with no network, so it cannot fetch live prices
  or fresh TVL. The numbers it shows are the sealed snapshot's, dated
  2026-11-14.

Entered on [make.fun](https://make.fun/?ref=9t7dftxr&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards
