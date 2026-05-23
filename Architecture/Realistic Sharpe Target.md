---
tags: [architecture]
---

# Realistic Sharpe Target

**0.7–0.8 with 2 sleeves. 0.85 stretch with 3. No higher honestly.**

## Where the number comes from

Two roughly uncorrelated streams combine via:
```
Sharpe_combined = ((S1 + S2)/2) / sqrt((1 + ρ)/2)
```

| Inputs | Combined |
|---|---|
| Trend 0.6 + Carry 0.4, ρ=0 | 0.71 |
| Trend 0.62 + Bond 0.50, ρ=0.2 | **0.73** ← shipped |
| Trend 0.6 + Carry 0.45 + 3rd 0.5, ρ≈0 | ~0.85 |

## What 0.7–0.8 IS

What real systematic funds deliver **live, net of fees**:
- AQR, Winton, Man AHL ≈ 0.6–1.0
- SG Trend Index (CTAs) net of 2/20 fees: 0.37
- You — retail, no fee drag — can land 0.7+ realistically

**Genuinely professional.** Most who try systematic trading never get a *validated* positive Sharpe.

## What 0.7 is NOT
- ~25–30% drawdowns are normal
- Multi-year flat / down stretches happen ([[Trend AQR Paper|trend had Sharpe ~0 from 2011–2019]])
- Sharpe = quality of the ride, not smoothness

## Why not higher
- Sharpe 1.0+ live = top-decile, rare, usually fades
- Sharpe 2–3 = HFT / market-making (see [[HFT Wall]]), or backtest lie, or short lucky run
- AQR's QSPIX live = 0.37 (vs 0.9+ backtested) — the haircut is real

## Sharpe → return
Scale-invariant. Return depends on leverage:
- 15% vol → ~10–12% / yr
- 30% vol → ~20% / yr, with deeper drawdowns

## Related
[[Portfolio Composition]] · [[HFT Wall]] · [[Diversification Math]] · [[Trend AQR Paper]] · [[Carry KMPV Paper]]
