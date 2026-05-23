---
tags: [strategy, planned, data-blocked]
---

# FX Carry (deferred)

**Status:** Methodology attempted, blocked on rate data.

## Concept
Long high-rate G10 currencies, short low-rate, cross-sectional. Documented in [[Carry KMPV Paper|Koijen-Moskowitz-Pedersen-Vrugt 2018]].

## What was tried
Yahoo ETF-vs-spot residual approach: foreign rate ≈ (ETF_return − sign·spot_return)×252. Failed in practice — ETF tracking-error noise drowned the actual rate signal. Backtest produced Sharpe −3.22 (blew up).

FRED OECD interbank series (`IR3TIB01XXM156N`) returned 404 — discontinued.

## To unlock
Clean G10 short-rate data:
- [[Norgate]] (~$40/mo) includes rate series
- Per-central-bank CSV scrape (ECB / BoE / BoJ / RBA / BoC / SNB — free, fiddly)
- Or CME FX-futures multi-month curves (your bundle, once enough contracts loaded)

## Expected if data lands
- Standalone Sharpe ~0.3–0.4 (post-2008 decay; pre-2008 was 0.6–0.8)
- Crash risk premium — long carry crashes in vol spikes
- Diversifying vs [[Cross-Asset Trend]] and [[Bond Curve Carry]]

## Related
[[Bond Curve Carry]] · [[Commodity Carry]] · [[Norgate]] · [[Carry KMPV Paper]]
