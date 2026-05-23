---
tags: [architecture]
---

# Project Sequence

Build order. Evidence-locked priorities.

## Done ✓
1. [[Cross-Asset Trend]] — Sharpe 0.62
2. [[Bond Curve Carry]] — Sharpe 0.50
3. [[Trend + Bond Carry Portfolio]] — combined ~0.73
4. [[Cross-Asset Trend v2 Ablation]] — tested expansion tweaks, all dead, v1 stands
5. [[Validate Carry|Validate carry methodology]] — CLM26 vs CLN26 proof

## In progress
6. Multi-year commodity curve data — blocked on [[Norgate|Norgate sub]] / [[CME Subscription|Sierra historical upgrade]] / [[CME Scraper|CME scraper bypass]]

## Next when data unblocks
7. [[Commodity Carry]] — cross-sectional, target standalone Sharpe ~0.5
8. Combined trend + 2 carry sleeves → portfolio Sharpe ~0.80

## Later (optional)
9. [[FX Carry]] — needs rate data
10. [[Quality QMJ|Quality equity]] sleeve — needs Sharadar fundamentals
11. Live deployment on own capital (small, leverage by drawdown tolerance)

## Will NOT do
- [[GEX Dead|GEX as systematic signal]]
- [[Failed Breakout Dead|Failed-breakout retry]]
- Hunt more intraday-ES edges
- HFT (see [[HFT Wall]])
- Trend tweaks beyond v1 (see [[Cross-Asset Trend v2 Ablation]])
- Unvalidatable inputs into the systematic core

## Why this sequence
Each step is independently validated. Each adds genuine uncorrelated breadth (see [[Diversification Math]]). Nothing is added that hasn't cleared the [[Validation MOC|honest validation bar]].

## Related
[[Portfolio Composition]] · [[Realistic Sharpe Target]] · [[Strategies MOC]] · [[Data MOC]]
