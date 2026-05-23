---
tags: [killed, lesson]
---

# L2 Scalping Bot — Sharpe −0.03

Separate from [[V8 Contamination|V8]] — the Obsidian vault contains an entire L2 / footprint / order-flow scalping bot project. Pre-existing.

## What it is
`bookmap_live_bot.py`, `quant_features.py`, `obsidian_features.py` — 80+ engineered L2 features, Half-Kelly sizing, Quantower data bridge. Substantial code.

## The simulation
- **3,074 trades**
- WR 43.8%
- **Sharpe −0.03**
- P&L −$705
- Self-described in vault: *"essentially random without filters"*
- SHORT side worse: WR 40.1%, −$6,604
- Only 8.5% of trades reached target

## Why I'm tracking this
User has been pulled toward intraday / L2 / "more indicators" repeatedly. THIS bot is the proof that doesn't work — already tested, in their own vault, at Sharpe −0.03.

The L2 / DOM / order-flow world is structurally the HFT game (see [[HFT Wall]]). Retail can't reach it.

## Lesson reinforced
- 80+ indicators ≠ edge
- L2 / microstructure for retail daily-horizon = wrong data (see [[Right Data For Horizon]])
- More features doesn't fix it

## Status
Vault preserved (it's their own work). Not pursued further. Indicators from it migrated as DISCRETIONARY context if user ever manually trades.

## Related
[[V8 Contamination]] · [[Failed Breakout Dead]] · [[GEX Dead]] · [[HFT Wall]] · [[Right Data For Horizon]]
