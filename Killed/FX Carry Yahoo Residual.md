---
tags: [killed, methodology-failed]
---

# FX Carry via Yahoo Residual — failed approach

Attempted clever workaround. Failed in practice.

## The idea
FX ETFs (FXE, FXY, FXB, FXA, FXC, FXF) total returns include the foreign currency cash yield. Subtracting spot return from ETF return should leave just the foreign rate:

```
foreign_rate ≈ (ETF_return - sign × spot_return) × 252 × 100  [%/yr]
```

Then cross-section rank → carry signal. All free Yahoo data, no FRED needed.

## Theoretically sound
Math checks out: FXE NAV ≈ EUR cash × spot → return ≈ spot_return + EUR_rate. Residual extracts the rate.

## Failed in practice
- Sharpe **−3.22**, maxDD **−100%** (blew up)
- ETF tracking-error / NAV-market-price noise drowns the actual rate signal
- Annualisation amplifies noise more than signal
- Cross-sectional rank ends up random

## What actually works
Need clean per-currency short-term rates. [[FRED Data|FRED OECD interbank]] series 404'd. Options remain:
- [[Norgate]] — has rate series
- Per-central-bank CSV scrape

## Lesson
Clever data tricks don't replace the actual data you need. Variance from microstructure noise dominates when the underlying signal is ~3-4 vol points across 5,000 daily observations.

## Related
[[FX Carry]] · [[Yahoo Finance Data]] · [[FRED Data]] · [[Norgate]]
