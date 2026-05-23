---
tags: [data, source, free]
---

# Yahoo Finance Data

Free, clean, fast. The substrate for [[Cross-Asset Trend]] + [[Bond Curve Carry]].

## API
Yahoo v8 chart endpoint:
```
https://query1.finance.yahoo.com/v8/finance/chart/{TICKER}?range=20y&interval=1d
```

Headers: standard `User-Agent`. No key needed. Returns JSON with timestamps + OHLCV + adjclose.

## What works
- US/intl equity ETFs (SPY, QQQ, EFA, EEM, VGK, EWJ, EWZ, IWM)
- Bond ETFs (TLT, IEF, LQD, HYG, TIP)
- Commodity ETFs (GLD, SLV, USO, UNG, DBA, DBB)
- FX ETFs (FXE, FXY, FXB, FXA, FXC, FXF, UUP)
- Spot FX (EURUSD=X, USDJPY=X, etc.)
- US rate indices (^IRX, ^TNX)
- Commodity continuous front (CL=F, NG=F, GC=F — front only, no curves)

## Limits
- Continuous front only — no deferred contract series
- Adjusted close handles dividends, but commodity ETFs (USO/UNG) carry contango bleed
- Rate-limited if hammered — be polite with delays

## Used in
[[Cross-Asset Trend]] · [[Bond Curve Carry]] · [[Carry Book]]

## Related
[[FRED Data]] · [[Sierra Chart Setup]] · [[Norgate]]
