---
tags: [strategy, deferred, decayed]
---

# VRP / Volatility Selling (deferred)

**Status:** Real but decayed; small-sleeve-only if pursued.

## What it is
Variance Risk Premium harvesting — implied vol > realized vol systematically. Sell options / short variance, harvest the spread.

## Honest numbers (researched 2026-05-23)
- VIX avg 19.6 vs realized 15.5 (1990–2024) = ~4 vol-point gap, REAL
- **But decayed:** Chicago Fed WP 2025-17 — option alphas statistically zero over the past ~15 years
- Short-vol standalone Sharpe ~0.66 (CBOE PUT index) = ~equity beta with catastrophic tail
- **XIV −97% in one day** (Feb 2018). SVXY −50% in 2 weeks (Mar 2020).

## Why deferred
- Standalone barely beats SPY buy-and-hold
- Short-convexity = the trend book is structurally a much better core
- Tail risk is brutal — accounts that ran naked vol-selling are wiped

## If pursued
- Defined-risk spreads ONLY (put credit spreads, iron condors — capped loss)
- Vol-targeted sizing
- Regime filters (only sell in contango per [[VIX Term Structure]])
- Small allocation
- [[Cross-Asset Trend]] overlay cushions the tail (convexity opposites)

## Related
[[Cross-Asset Trend]] · [[GEX Dead]] · [[Realistic Sharpe Target]]
