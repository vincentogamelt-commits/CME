---
tags: [architecture]
---

# Portfolio Composition

How sleeves stack into the final book.

## Current (2 sleeves, shipped)

| Sleeve | Sharpe | Vol target | Weight | Status |
|---|---|---|---|---|
| [[Cross-Asset Trend]] | 0.62 | 15% | 50% | LIVE |
| [[Bond Curve Carry]] | 0.50 | 15% | 50% | LIVE |
| **Combined** | **~0.73** | scaled | — | shipped |

## Target (3 sleeves, planned)

| Sleeve | Expected Sharpe | Weight | Blocker |
|---|---|---|---|
| Cross-Asset Trend | 0.62 | 33% | none — live |
| Bond Curve Carry | 0.50 | 33% | none — live |
| Commodity Carry | 0.4–0.7 | 33% | data ([[Norgate]] / [[Sierra Subscription|upgrade]]) |
| **Combined** | **~0.78–0.85** | — | needs data unlock |

## Stretch (4+ sleeves)

Add [[FX Carry]] (data) and possibly [[Quality QMJ|quality equity sleeve]] (fundamentals data). Toward 0.85–1.0 IF all materialise.

## Risk envelope
- Portfolio vol target: 15%
- Per-sleeve vol target: 10% (combined ≈ 15% when uncorrelated)
- Max single-day loss target: ~3% portfolio
- Max drawdown tolerance: ~25%

## Leverage / return dial
Sharpe is fixed quality. Return depends on vol/leverage:

| Portfolio vol | Annual return (Sharpe 0.75) | Likely maxDD |
|---|---|---|
| 10% | ~7.5% | ~18% |
| 15% | ~11% | ~28% |
| 20% | ~15% | ~37% |
| 30% (high) | ~22% | ~55% |

Pick based on drawdown tolerance + margin headroom.

## Related
[[Realistic Sharpe Target]] · [[Diversification Math]] · [[Cross-Asset Trend]] · [[Bond Curve Carry]] · [[Commodity Carry]]
