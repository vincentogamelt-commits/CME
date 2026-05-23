---
tags: [data, source, failed]
---

# CME Scraper (blocked)

Built `cme_scraper.py` — hits CME Group public settlement JSON endpoints. **Blocked by Cloudflare 403.**

## What was tried
- Endpoint: `https://www.cmegroup.com/CmeWS/mvc/Settlements/Futures/Settlements/{pid}/FUT`
- Proper User-Agent, Accept headers, Referer, polite delays
- All 10 markets returned HTTP 403

## Why it failed
CME's WAF detects plain urllib requests regardless of headers. Their public data has commercial value, they protect it.

## Possible fixes
- `cloudscraper` library — sometimes bypasses Cloudflare, ongoing arms race
- Playwright headless browser — heavy but works, JS execution + TLS fingerprint
- Proper CME DataMine subscription (paid)

## Verdict
Not worth fighting Cloudflare. Use [[Norgate]] (~$40/mo) instead.

## File
`C:\Users\vince\trading\cme_scraper.py` — kept as reference; if Cloudflare situation changes can retry.

## Related
[[Norgate]] · [[Commodity Carry]] · [[Yahoo Finance Data]]
