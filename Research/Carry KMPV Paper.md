---
tags: [research, carry]
---

# Carry — KMPV 2018

Koijen, Moskowitz, Pedersen & Vrugt, *Carry*. Journal of Financial Economics.

## The unified theory
Carry defined consistently across **all asset classes** — futures roll yield (commodities, bonds), interest rate differential (FX), dividend yield − financing (equities).

## The findings
- Per-asset-class Sharpe ~0.5–0.8 in-sample
- Diversified cross-asset Sharpe ~1.0–1.2 in-sample
- Real economic mechanism (storage/inventory for commodities, term-premium for bonds, etc.)
- ~Uncorrelated to trend (different failure modes)

## Live haircut
AQR's QSPIX (live style premia fund including carry) **10-year live Sharpe ~0.37** — about half of the backtest. Expect this gap.

## Sub-strategies usability
- **Commodity carry** (front vs deferred futures spread) — strongest documented, best for retail
- Bond carry (yield + roll-down) — moderate, what [[Bond Curve Carry]] uses
- FX carry — decayed; pre-2008 Sharpe ~0.6–0.8, post ~0.29
- Equity carry — weakest

## Status in this project
- [[Bond Curve Carry]] — built (Sharpe 0.50) ✓
- [[Commodity Carry]] — planned, data-blocked
- [[FX Carry]] — planned, data-blocked

## Related
[[Trend AQR Paper]] · [[Bond Curve Carry]] · [[Commodity Carry]] · [[FX Carry]]
