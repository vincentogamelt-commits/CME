---
tags: [moc, data]
---

# 🔵 Data MOC

Sources, parsers, infrastructure. Back to [[🧠 CME MOC]].

## Sources used
- [[Yahoo Finance Data]] — free, clean adjusted close, used for [[Cross-Asset Trend]] + [[Bond Curve Carry]]
- [[Sierra Chart Setup]] — local .scid binary, used via [[scid_fast]]
- [[FRED Data]] — tested, OECD interbank series 404 (no go for [[FX Carry]])

## Data subscriptions explored
- [[CME Subscription]] — current Package 11 gives ~1 year historical depth for commodities
- [[Norgate]] — recommended ~$40/mo for deep multi-asset futures
- [[CME Scraper]] — built but blocked by Cloudflare 403

## Parsers + tools
- [[scid_fast]] — Sierra .scid binary parser
- [[monitor]] — live test progress monitor

## Stuff we explicitly DON'T need
- Full DOM / L2 — overkill for daily-horizon strategies. See [[Right Data For Horizon]].
