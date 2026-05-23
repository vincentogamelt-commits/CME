---
tags: [strategy, live, validated]
---

# Bond Curve Carry

**Status:** LIVE. Built `carry_book.py`. Second sleeve.

## Result
- **Sharpe +0.50** net of cost over 20 years (2006–2026)
- Ann return +7.5% @ 15% vol target
- maxDD −25.9%, Calmar 0.29
- 71% years positive (15/21)

## Design
- Signal: `clip(^TNX - ^IRX, -2, 4) / 4` ∈ [-0.5, 1.0]
- Long TLT when curve steep (positive roll-down)
- Fade when inverted (negative carry)
- US-only single-market sleeve (curve carry applied to long-duration ETF)
- Yahoo-only data

## Per-year notable
- Wins: 2008 +35%, 2011 +41%, 2014 +50%
- Loss: 2022 −20% (Fed hike cycle inverted curve, crushed TLT)

## Mechanism
Steep yield curve → bond rolls down to lower yield → price appreciation = positive carry. Inverted curve flips it. Sound, not data-mined.

## Tradeable
Live = ZB/UB futures via CME bundle. Backtested on TLT (Yahoo).

## Related
[[Cross-Asset Trend]] · [[Trend + Bond Carry Portfolio]] · [[Carry KMPV Paper]] · [[FX Carry]] (planned next sibling)
