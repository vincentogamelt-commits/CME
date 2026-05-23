---
tags: [strategy, live, validated]
---

# Cross-Asset Trend (TSMOM)

**Status:** LIVE. Built `cross_asset_trend.py`. The first honestly-validated edge.

## Result
- **Sharpe +0.62** net of cost over 19 years (2007–2026)
- Ann return +9.4% @ 15% vol target
- maxDD −28%, Calmar 0.33
- **Correlation to SPY: −0.14** ← the entire value
- Both OOS halves positive (0.54 / 0.71)
- 16/19 years positive

## Design
- 13 markets, 5 asset classes (US/intl equity, bonds, metals, energy, FX)
- 3-lookback TSMOM blend: 63 / 126 / 252-day (a-priori, Moskowitz-Ooi-Pedersen)
- Per-market inverse-vol sizing, equal-weight combine
- Realistic costs (2bp turnover)
- Nothing fitted — every year is OOS

## Why it works
[[Trend AQR Paper|Century of evidence across 67 markets every decade since 1880]]. Crisis alpha — +14% in 2008 (SPY −38%), +9% in 2022 (SPY −18%). Half SPY's drawdown.

## Live trading
Backtested on clean ETF proxies (Yahoo adjusted). Live = trade the futures equivalents (ES/NQ/ZN/ZB/GC/SI/CL etc.) — edge is asset-class-trend, wrapper-agnostic.

## Honest caveats
- Sharpe 0.62 = real flat/down stretches (2015–16 ~flat, 2023 −10%)
- Crowded — every CTA runs this, won't improve much
- USO/UNG have contango bleed (futures cleaner live)

## Related
[[Bond Curve Carry]] · [[Trend + Bond Carry Portfolio]] · [[Cross-Asset Trend v2 Ablation]] · [[Realistic Sharpe Target]] · [[Walk-Forward OOS]]
