---
tags: [killed, lesson]
---

# GEX — dead as a systematic signal

**Settled. By evidence, not opinion.**

## The user's interest
User had set up a manual GEX entry pipeline (`gex_manual.json`, free-flow.site daily). Wanted GEX as a regime signal for trading.

## The honest evidence (researched 2026-05-23)

The only **pre-registered** 8-year backtest (FlashAlpha, SPY):
- GEX vs next-day realized vol raw correlation: ρ = **−0.36**
- After controlling for VIX: ρ = **−0.14**
- After adding ATM implied vol: **ρ = −0.03 (p=0.18)**

**GEX is VIX in disguise.** Once you control for VIX, GEX has zero independent signal.

Directional return prediction: zero (p=0.97).

## Structural break
0DTE flow (>50% of SPX volume post-2022) broke the old gamma-regime model. The mechanism that made GEX vaguely interesting before doesn't apply now.

## Historical GEX data
$1,200–1,500/month from FlashAlpha or institutional sources. No free history. Even with history, see above — VIX captures all the signal.

## Verdict
- GEX as a systematic signal: **dead** (controlled-test evidence)
- GEX as live discretionary context: fine, but unvalidatable
- Do NOT revisit. Don't pursue historical GEX data. It's VIX with extra steps.

## Lesson connection
This is the [[Validation MOC|validation discipline]] in action — outside research definitively settled what looked promising. Saves time + money.

## Related
[[VRP Vol Selling]] · [[Failed Breakout Dead]] · [[Bonferroni]] · [[Killed L2 Bot Sharpe -0.03]]
