---
tags: [validation, strategy]
---

# Validate Carry — Path A methodology proof

`validate_carry.py` — Path A methodology check on user's existing Sierra `.scid` files.

## What it does
Parses `CLM26-NYMEX.scid` (Jun 2026) + `CLN26-NYMEX.scid` (Jul 2026) → daily → carry signal.

## Result (engineering proof)
- 283 overlap days (2025-05-20 → 2026-05-15)
- Mean spread $+1.04
- **Mean annualised carry: +14.3% / yr**
- Current carry: +52% / yr
- 69% days in backwardation (long-friendly)

## Pipeline validated
- ✓ [[scid_fast|`.scid` parsing]] works
- ✓ daily resample works
- ✓ carry signal computes from real Sierra data
- ✗ 283 days = engineering proof, NOT statistical proof

## Limit
Sharpe NOT meaningful (too short, 1 contract pair). Real backtest waits on multi-year curve data (see [[Commodity Carry]]).

## File
`C:\Users\vince\trading\validate_carry.py` · chart `validate_carry.png`

## Related
[[Commodity Carry]] · [[scid_fast]] · [[Sierra Chart Setup]] · [[Walk-Forward OOS]]
