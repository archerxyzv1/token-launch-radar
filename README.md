# token-launch-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/archerxyzv1/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/archerxyzv1/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

**Which pre-token protocol is worth farming next — and what exactly should you do about it?**

A token launch radar that prices every pre-token protocol in the snapshot as an
*expected value*, not a size contest. The biggest protocol is rarely the best
farm: a $2.8B curator firm can carry real expected value while almost never
dropping a token of its own, and a naive TVL ranking would send you to farm it
first. This radar separates the two questions.

## How it works

Every row is scored by the same function (`lib/model.ts`, model `radar-ev-3`);
no protocol name is ever special-cased.

```
implied (expected value) =
    effective TVL        $100M × (TVL / $100M)^0.6    (exponent picked by leave-one-out, below)
  × category multiple    calibrated from this snapshot's own live-token peers
  × launch probability   category prior (DEXs 85% … Risk Curators 16%)
  × momentum             1 + 0.30·tanh(change_7d / 20)   (bounded: artefacts can't win)
  × launch window        inverted-U in age (unproven young, never-launching old)
  × reach                1 + 0.05·log2(chains, ≤16)
```

- **Calibration, not constants — and validated.** Category multiples come
  from the snapshot itself: live-token peers with ≥ $25M TVL, ratios to
  effective TVL winsorised to [0.01, 2.0], each category median shrunk toward
  the global median in log space so one loud peer cannot set a price. The
  calibration is checked leave-one-out on those peers (each priced from the
  others): median log error 1.16, a typical miss of about ×3.2 with 35%
  priced within 2×, against 1.28 / 25% for the naive baseline of linear TVL ×
  one global multiple. That remaining spread is real, so every row carries
  an **expected-value band** from its category peers' interquartile multiples
  instead of pretending to a precise number, plus plain-language **risk
  flags** (low launch prior, falling TVL, young/old, single chain, thin
  calibration, snapshot gaps).
- **Launch probability is the insight.** User-facing protocols that need
  governance or liquidity incentives launch as a matter of course. Curator and
  allocator firms sell a service to other protocols; RWA and CeDeFi issuers
  answer to regulators and equity holders first. "Value if it launches" is
  shown next to expected value so the discount is never hidden.
- **Farm Score (0–100)** is the second lens: 35 launch probability +
  20 expected-value percentile + 15 momentum + 10 launch window + 10 reach +
  10 uncrowdedness (airdrop pools dilute across depositors) — a farm that
  never drops pays nothing however large the protocol, so probability leads.
  The headline "farm this next" pick is gated to proven scale *and* a
  plausible launch (prior ≥ 55%), so a giant low-probability firm can never
  headline; early rows below the floor surface as early gems instead.
- **The board reads past the floor.** All 40 watchlist protocols plus every
  clean pre-token protocol below the $50M floor (wrapped/staked/bridged and
  versioned products of existing tokens excluded) — 178 rows on the sealed
  snapshot.
- **Every protocol gets a farm plan** derived from its own record: category
  decides the core action, TVL decides capital, age decides the holding
  window, chain count decides whether a second chain is worth its gas, and a
  falling 7-day TVL adds an explicit caution step instead of pretending all
  is well.

## The dashboard

Static, no framework, no network, no external assets (`dashboard/`):
headline pick with its reasoning, top 5 by Farm Score, expected-value-by-
category and momentum-vs-value charts (inline SVG), a searchable/filterable/
sortable board (category, chain, watchlist/early, five sort orders), a detail
drawer per protocol with the full price breakdown and farm plan, and a
methodology section that states every constant the code runs. Deep links work:
`#detail=<slug>`, `#cat=Lending&sort=farm_score`.

## Run it

Node 22, standard library only, no build step, no install.

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

In the grader's container it reads `/input/snapshot.json` and writes
`/output/board.json`, `/output/data.js`, `/output/dashboard/`,
`/output/screenshots/` and `/output/dossier.json` (via the vendored
`vendor/makefun-board.ts`, byte-identical to the kit's). Open
`out/dashboard/index.html` after a local run to browse the radar.

## Layout

| Path | What |
| --- | --- |
| `main.ts` | CLI contract: snapshot in, board + dashboard + dossier out |
| `lib/model.ts` | The expected-value model, calibration, farm plans, gate checks |
| `dashboard/` | The static radar page (`index.html`, `app.css`, `app.js`) |
| `screenshots/` | Board, protocol detail and filtered views |
| `SKILL.md` | The same method packaged as an agent skill |
| `vendor/makefun-board.ts` | make.fun dossier library, copied byte-identical |

## License

MIT — see [LICENSE](LICENSE). A model, not financial advice: a launch may
never happen, and any position can lose value.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
