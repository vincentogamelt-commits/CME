---
tags: [data, source, sierra]
---

# Sierra Chart Setup

Local trading platform with CME data subscription. Stores binary `.scid` per symbol.

## Subscription
[[CME Subscription|Package 11]] + CME Group data add-on. Currently ~1 year historical depth for commodities.

## File format
`.scid` = Sierra Chart binary tick/bar data. 56-byte header + 40-byte records (datetime int64, OHLC float32×4, NumTrades/Volume/BidVol/AskVol uint32×4).

## Continuous contracts
- Plain root symbol (e.g. `CL`) → Sierra's default continuous front-month
- Custom: Symbol Settings → Continuous Future Contract Number = 0 (front), 2+ (deferred)
- **Critical:** Adjustment = `None` for carry signal preservation

## Markets loaded (depth verified)
- CL, NG, HG, SI, ZS — ~1 year each, continuous front
- GC, HO, RB, ZC, ZW — empty (download not triggered or sub doesn't include)
- ES, NQ — ES.scid only 6 months, NQM26 specific 1 year

## Trigger deeper download
- Chart Settings → Historical Chart Data Date → 2005-01-01
- Chart Type → Daily (much smaller files)
- Right-click → Download Historical Data → Earliest

## Reads via Python
[[scid_fast]] parses `.scid` → DataFrame. Fast, vectorised.

## Related
[[CME Subscription]] · [[scid_fast]] · [[Sierra ACSIL DTC]] · [[Commodity Carry]]
