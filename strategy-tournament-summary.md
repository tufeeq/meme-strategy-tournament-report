# Strategy Tournament — What 24 Paper-Trading Agents Taught Us

*Plain-language summary for TAG · 2026-12-13 · Simulation only — not financial advice. Past performance does not predict future results.*

## The honest headline

We tested 24 versions of your meme momentum strategy on a full year of real price history (Dec 2025 – Dec 2026). That year was brutal: Bitcoin fell 47%, DOGE fell 65%, most meme coins fell 60–87%. **Every version lost money.** So this tournament answers a narrower question: *which version loses least in a crash, and what settings actually help?*

## The results

- Your **current strategy** (the baseline): −40% over the year, worst peak-to-bottom fall 49%. Still far better than just holding DOGE (−65%) — the stops and cash cushion did their job.
- **Best version ("conservative")**: −13% over the year, worst fall 27%. It only trades when momentum is very strong, uses tighter stop-losses (−10% instead of −15%), and skips scout coins.
- **Recommended version ("strict_tight")**: −19% over the year, worst fall 36%, and it was *profitable* in the second half of the year (the part it wasn't tuned on) — the real test of whether a strategy is genuine.

## What actually helped

1. **Being pickier about entries** (requiring a momentum score of 70 instead of 60) was the single biggest improvement. Fewer trades, better trades.
2. **Tighter stop-losses** (−10% instead of −15%) cut losses meaningfully.
3. **Scout coins helped**, even in a crash year — removing them made results *worse*. Small, strict scout bets are worth keeping.
4. The take-profit ladder style (25% vs 33% sells) barely mattered this year because so few coins doubled. Its real test comes in a rising market.

## What we're changing

- Entry threshold: 60 → **70**
- Core stop-loss: −15% → **−10%**
- Take-profit ladder: sell **one-third** at +50% and **one-third** at +100% (this also means your original stake is fully recovered by the second rung — better math than the old 25/25 split)
- Everything else stays: 10% scout basket, 20% cash, weekly rebalance, 5% daily-loss halt

## Why you should stay skeptical

- This was one bear-market year. Strategies that "win" by barely trading look great in crashes and lazy in bull markets. That's why we picked the recommended version over the raw winner — it still trades enough to catch a real rally.
- Backtests use daily closing prices; real meme coins can plunge 30% intraday. Real drawdowns will be worse than the backtest shows.
- The test only includes coins that still exist today. The thousands that died aren't counted, which flatters the results.

## What happens next

All 24 agents are now running in a **live paper league** with $10,000 each, trading forward on real prices every day. In 30 days we'll know which settings truly work — with zero real money at risk. Only after the league proves a version works do we talk about real trades, and only with earned money.

Full numbers: `leaderboard.csv` (all 24 agents). Full technical report in the goal's tournament folder.
