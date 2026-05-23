---
tags: [killed, infrastructure-failed]
---

# CME Scraper — blocked by Cloudflare

Built `cme_scraper.py`. Failed at HTTP layer.

## What was built
Python script hitting CME's public JSON settlement endpoint:
```
https://www.cmegroup.com/CmeWS/mvc/Settlements/Futures/Settlements/{pid}/FUT
```

Proper User-Agent + Accept + Referer headers, polite 3-second delays.

## Result
**HTTP 403 across all 10 markets.** Cloudflare WAF detects urllib regardless of headers.

## Why
CME's settlement data has commercial value. They protect it via Cloudflare's TLS/JS fingerprinting. Plain urllib's TLS handshake is identifiable as a script.

## Possible fixes (not pursued)
| Fix | Verdict |
|---|---|
| `cloudscraper` library | maybe works, arms race ongoing |
| Headless browser (Playwright) | heavy, JS execution overhead |
| TLS fingerprint spoofing (`curl_cffi`) | possible, fragile |
| CME DataMine subscription | paid (= same as Norgate roughly) |

## Verdict
Not worth fighting Cloudflare. Use [[Norgate]] (~$40/mo) — cleaner, multi-asset, drop-in.

## File preserved
`C:\Users\vince\trading\cme_scraper.py` — kept as reference. Could retry if/when CME's anti-bot relaxes.

## Related
[[Commodity Carry]] · [[Norgate]] · [[CME Subscription]]
