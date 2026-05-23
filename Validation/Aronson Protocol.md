---
tags: [validation, methodology]
---

# Aronson Protocol

David Aronson, *Evidence-Based Technical Analysis* (2007).

## Rules
1. **70/30 IS/OOS split** — train on 70%, test once on remaining 30%
2. **OOS touched ONCE** — looking and re-tuning = peeking
3. **>30% IS→OOS degradation = overfit** — toss it
4. **≥100 OOS trades** — fewer is statistical noise
5. **≤3 params optimised** — more = curve-fit
6. **Hypothesis defined BEFORE testing** — not data-mined post hoc
7. **Multiple-testing correction** (see [[Bonferroni]])

## Confirmed-real per Aronson
Only ~4 patterns Aronson marks as statistically validated:
- Volume-spike + price move
- Opening-range breakout
- Mean reversion from >2σ extreme
- **Failed breakouts** ← which we tested ourselves, and even THIS turned out dead on clean ES (see [[Failed Breakout Dead]])

Reality check: even the "few real" things from a careful skeptic are weak / decayed in our data.

## Related
[[Walk-Forward OOS]] · [[Bonferroni]] · [[Bootstrap Edge Test]] · [[Failed Breakout Dead]] · [[Harvey Factor Zoo]]
