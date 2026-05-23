---
tags: [data, source, free]
---

# FRED Data (St. Louis Fed)

Free economic / financial time series. Tried for [[FX Carry]] rate data.

## What works
- US Treasury yields: `DGS10`, `DGS2`, `DGS3MO`, `DGS30` (daily)
- Fed Funds: `DFF` (daily)
- Indicators: CPI, unemployment, M2, etc.

## What FAILED for FX carry
- OECD 3-month interbank series: `IR3TIB01EZM156N`, `IR3TIB01JPM156N`, `IR3TIB01GBM156N`, etc. all returned 404
- Appears discontinued / renamed; couldn't find current equivalents quickly

## Fetch API
```
https://fred.stlouisfed.org/graph/fredgraph.csv?id={SERIES_ID}
```
Returns CSV directly. No key needed for basic series.

## Alternative for FX carry
- [[Norgate]] includes rate series
- Per-central-bank CSV scrape (ECB / BoE / BoJ / RBA / BoC / SNB)

## Related
[[Yahoo Finance Data]] · [[FX Carry]] · [[Norgate]]
