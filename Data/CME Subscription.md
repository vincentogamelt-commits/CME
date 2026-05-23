---
tags: [data, subscription, sierra]
---

# CME Subscription (current: Package 11)

User's Sierra Chart subscription.

## Tier
Sierra Package 11 + CME Group exchange data bundle (CME / CBOT / COMEX / NYMEX).

## Historical depth (as observed)
- Commodities: ~1 year per symbol
- ES: 6 months (continuous), ~1 year specific contracts
- NQ: 1 year specific contracts
- "Returned to 2023" on one chart = 3 years max for that symbol

= **NOT enough for a multi-year Sharpe backtest** of [[Commodity Carry]].

## Coverage gaps
- ZC (corn), ZW (wheat) → no access
- ZS (soybeans) → works
- GC/HO/RB → empty, won't auto-download

## Options to fix
| Option | Cost | Pro | Con |
|---|---|---|---|
| Sierra Historical add-on | ~$15/mo | single-vendor | only CME |
| [[Norgate]] | ~$40/mo | cross-asset, clean, 20+yr | new vendor |
| Force-download via right-click | $0 | free test | may hit hard cap |

## Related
[[Sierra Chart Setup]] · [[Norgate]] · [[Commodity Carry]] · [[FX Carry]]
