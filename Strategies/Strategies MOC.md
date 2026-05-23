---
tags: [moc, strategy]
---

# 🟢 Strategies MOC

All sleeves — live, planned, deferred. Back to [[🧠 CME MOC]].

## Live (built + validated)
- [[Cross-Asset Trend]] — Sharpe 0.62, 19y, 13-market ETF universe
- [[Bond Curve Carry]] — Sharpe 0.50, 20y, US 10Y-3M slope

## Combined
- [[Trend + Bond Carry Portfolio]] — combined ≈ 0.73 (at ρ≈0.2)

## Planned (data-blocked)
- [[Commodity Carry]] — needs deeper futures data
- [[FX Carry]] — needs clean G10 rate data

## Deferred (decayed/risky)
- [[VRP Vol Selling]] — real but decayed, short-convexity tail risk

## Tested + dropped
- [[Cross-Asset Trend v2 Ablation]] — ETF expansion + cluster weighting + continuous signal all FAILED to improve v1
