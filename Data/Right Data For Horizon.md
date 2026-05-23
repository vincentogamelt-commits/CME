---
tags: [data, principle]
---

# Right Data For Horizon

**Daily strategies need daily data. DOM is wrong tool for daily horizon.**

## The match

| Strategy horizon | Right data | Wrong data |
|---|---|---|
| Daily (trend, carry) | daily settlements (KB) | DOM (TB) |
| Intraday (1-15 min) | minute bars + tick | daily |
| Microstructure (HFT) | tick + L2 DOM | minute bars |

## Storage reality

| Data type | Per market per year | 10 markets × 10 yr |
|---|---|---|
| Daily settlements | ~50 KB | ~5 MB |
| Daily OHLC | ~500 KB | ~50 MB |
| Minute bars | ~50 MB | ~5 GB |
| Tick + DOM | ~5–50 GB | **0.5–5 TB** |

DOM is ~6 orders of magnitude bigger than daily. Zero alpha gain on a daily strategy.

## V8 lesson connection

[[V8 Contamination]] had massive tick + DOM data. The fix wasn't more data — it was the **right** data (clean daily front-month roll). Data hoarding does not produce alpha.

## Application to current build
- [[Cross-Asset Trend]] = daily ETF → KB
- [[Bond Curve Carry]] = daily ETF + yields → KB
- [[Commodity Carry]] = daily settlements (front + deferred) → KB
- DOM for any of these = waste

## Related
[[V8 Contamination]] · [[Sierra Chart Setup]] · [[Killed L2 Bot Sharpe -0.03]]
