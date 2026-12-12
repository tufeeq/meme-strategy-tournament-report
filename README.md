# Meme Strategy Tournament Report

24 paper-trading strategy variants. One brutal year of real prices
(Dec 2025 – Dec 2026: Bitcoin −47%, DOGE −65%). Every variant lost money —
this report shows **which settings lost least, what actually helped, and
what we changed**, with the full leaderboard published and every number
traceable to the tournament engine and CoinGecko market data.

Built for the CoinGecko × Superteam **Long Tail** hackathon,
**Analytics, Data & Media** track, by TAG with AI coding assistance.

> Simulation and education only — not financial advice. Past performance
> does not predict future results.

## What it does

- **Full 24-agent leaderboard** — sortable table: full-year return,
  second-half return, max drawdown, win rate, trades, final equity, and a
  "robustness" column (worst half-year) that keeps everyone honest.
- **Risk visuals** — return-vs-drawdown scatter and final-equity bars,
  computed live from the leaderboard data.
- **Live market strip** — BTC/DOGE/PEPE/BONK/WIF from CoinGecko
  `/coins/markets`, with a labeled Dec 12, 2026 snapshot fallback.
- **Daily brief generator** — one click assembles a publishable markdown
  brief from the tournament data + market strip (the media output).
- **Live paper league** — all 24 agents trade forward on real prices
  ($10,000 paper each, started Dec 12, 2026); the report frames the
  30-day forward test and publishes league state in the repo.

## How CoinGecko API is used

- Historical market data (prices for the Solana-centered meme universe)
  powers the tournament backtests: 24 variants over Dec 2025 – Dec 2026
  daily series with 0.1% fees.
- `/coins/markets` powers the live market strip and the brief's market
  section.
- CoinGecko attribution appears in the header, strip, brief and footer.
  Engine-computed figures are tagged [Tournament engine]; market figures
  are tagged [CoinGecko].

## How Solana is used

- The strategy universe is Solana-native: BONK, WIF, POPCAT, BOME, MEW
  (plus core DOGE/SHIB/PEPE/FLOKI/PENGU), with scout screening built for
  Solana meme markets via CoinGecko onchain Solana data.
- League accounting is denominated for USDC-on-Solana deployment after the
  forward test proves a variant; no real funds move during the league.

## What was built from Dec 1 onwards (existing-project disclosure)

The tournament **engine** (24-variant backtester + paper league) was built
Dec 12, 2026 inside the hackathon window. **New on Dec 13, 2026** — the
clearly separate feature this entry ships: this public analytics/media
surface (live report page rendering the engine's exact output, risk
visualizations, CoinGecko live strip, and the one-click daily brief
generator). `data.js` is generated mechanically from `leaderboard.csv` —
no hand-typed numbers. This is a distinct project from the same builder's
Trading-track entry (Meme Momentum Terminal, a trading desk): this entry
is a published data report people read, not a tool people trade with.

## Setup

Zero build — static files:

```bash
npx serve .   # or open index.html via any static server
```

Regenerate `data.js` from the engine output:

```bash
python3 -c "import csv,json; rows=list(csv.DictReader(open('leaderboard.csv'))); ..."  # see repo script notes
```

The repo includes `leaderboard.csv` (all 24 agents) and
`strategy-tournament-summary.md` (plain-language findings).

## Screenshots

- `screenshots/01-report.png` — headline findings + live market strip
- `screenshots/02-leaderboard.png` — full 24-agent leaderboard + charts
- `screenshots/03-brief.png` — generated daily brief

## License

MIT — see LICENSE.
