---
tags: [architecture]
---

# Diversification Math

Why uncorrelated sleeves compound to higher Sharpe.

## The formula (two equal-vol streams, equal-weight)
```
Sharpe_combined = ((S1 + S2) / 2) / sqrt((1 + ρ) / 2)
```

## Examples

| S1 | S2 | ρ | Combined |
|---|---|---|---|
| 0.6 | 0.6 | 0 | 0.85 |
| 0.6 | 0.6 | 0.5 | 0.69 |
| 0.6 | 0.4 | 0 | 0.71 |
| 0.62 | 0.50 | 0.2 | **0.73** ← us |
| 0.5 | 0.5 | 0 (×3 streams) | 0.87 |

## Key intuition
- ρ = 0 → combined Sharpe scales by `sqrt(2)` ≈ 1.41
- ρ = 1 → combined = average (no benefit, fully correlated)
- ρ < 0 → combined > sqrt(2) — best case

## Why this is the whole game
- One signal at Sharpe 1.5 = noise (most likely overfit)
- 80 signals at Sharpe 0.2 each, uncorrelated → combined Sharpe ~1.8

This is how Renaissance Medallion ([[HFT Wall|see HFT Wall]]) actually compounds to 2–3 — thousands of weak fast independent signals.

## For our 2-sleeve book
Trend + Bond Carry at ρ ≈ 0.2 → 0.73. Adding Commodity Carry (ρ ≈ 0 to trend/bond) at standalone 0.5 → portfolio jumps to ~0.85. **The mechanism by which we hit the [[Realistic Sharpe Target]].**

## What kills diversification
[[Cross-Asset Trend v2 Ablation|Adding correlated sleeves]] — looks like "more markets" but if they're all equity-beta the correlation kills the benefit. Diversification is REAL ρ < 0.5, not headcount of markets.

## Related
[[Portfolio Composition]] · [[Realistic Sharpe Target]] · [[Cross-Asset Trend]] · [[Bond Curve Carry]] · [[Cross-Asset Trend v2 Ablation]]
