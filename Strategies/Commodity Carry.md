---
tags: [strategy, planned, data-blocked]
---

# Commodity Carry (planned)

**Status:** Methodology validated, blocked on multi-year curve data.

## Concept
Cross-sectional carry across commodities. Long backwardated (positive carry, futures curve down-sloping), short contangoed (negative carry). Signal = `(front - deferred) / deferred / months_apart` annualised, z-scored cross-sectionally.

## Expected if data lands
- Standalone Sharpe ~0.4–0.7 ([[Gorton Rouwenhorst|Gorton & Rouwenhorst]] documented)
- Combined with [[Cross-Asset Trend]] + [[Bond Curve Carry]] → portfolio Sharpe ~0.75–0.85

## Validation done (Path A)
`validate_carry.py` ran on CLM26 + CLN26 (Jun + Jul 2026):
- 283 overlap days, +14% annualised carry mean
- 69% days in backwardation
- Pipeline `.scid` → daily → carry signal works

## Blocker
Need ~10y of FRONT + DEFERRED continuous series per commodity. Sierra sub gives ~1y. Options: [[Sierra Subscription|upgrade Sierra historical add-on]] · [[Norgate]] · [[CME Scraper|CME scraper if Cloudflare beaten]].

## Universe (target — 10 markets)
CL · NG · HO · RB (NYMEX) · GC · SI · HG (COMEX) · ZC · ZS · ZW (CBOT — partial access).

## Related
[[Bond Curve Carry]] · [[FX Carry]] · [[Sierra Chart Setup]] · [[Norgate]] · [[CME Scraper]] · [[scid_fast]]
