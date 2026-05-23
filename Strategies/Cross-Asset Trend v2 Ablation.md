---
tags: [strategy, tested, dead-end]
---

# Cross-Asset Trend v2 — Ablation (tested, all failed)

**Result: all 3 evidence-backed improvements REDUCED Sharpe. v1 wins.**

## Tests + result

| Config | Sharpe |
|---|---|
| A — v1 baseline (13 markets, equal, binary) | +0.61 |
| B — + more markets (24 ETFs) | +0.57 |
| C — + cluster risk-parity weighting | +0.53 |
| D — + continuous trend-strength signal | +0.43 |

## Why each failed

**More markets (13→24):** the added 11 ETFs are mostly equity-beta in disguise — VGK/EWJ/EWZ ≈ developed/EM equity, VNQ/RWX = REITs ≈ equity, HYG/LQD = credit ≈ equity, FXE ≈ −UUP (duplicate). Adding correlated markets is redundancy + cost, not diversification.

**Cluster risk-parity:** over-promoted weak clusters (REITs, FX duplicates), under-weighted strong diversifiers (commodities, FX).

**Continuous signal:** estimation noise > signal gain. Binary sign() proved robust.

## Real lesson

"More markets" works ONLY when markets are genuinely uncorrelated. ETFs cap at ~20 distinct edges because most are equity-beta. Real CTA breadth needs **distinct futures** (50–100 markets: cocoa, copper, cattle, lumber, many rates/FX). That requires futures data (see [[Norgate]] / [[Sierra Chart Setup]]).

## Discipline note

3 a-priori tests, all failed, **stopped** — did NOT permute configs hunting for marginal winners. That's the [[Backtest Overfitting|overfitting trap]] the meta-research warned about.

## Related
[[Cross-Asset Trend]] · [[Backtest Overfitting]] · [[Walk-Forward OOS]] · [[Commodity Carry]] (the real lever for more markets)
