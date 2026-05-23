---
tags: [moc, validation]
---

# 🟡 Validation MOC

Honest methodology — the discipline that catches the V8s. Back to [[🧠 CME MOC]].

## Core principles
- [[Walk-Forward OOS]] — purged, expanding window, no leakage
- [[Bonferroni]] — multiple-testing correction, t≥3.0 hurdle
- [[Bootstrap Edge Test]] — Grimes — bootstrap significance vs random baseline
- [[Aronson Protocol]] — 70/30 IS/OOS, ≥100 OOS trades, ≤3 params
- [[Deflated Sharpe]] — Bailey/López de Prado — penalise # of configs tested
- [[Backtest Overfitting]] — why most backtests lie

## The bar (any strategy must clear all 5)
1. Real — documented, mechanistic, not folklore
2. Validatable with data we have
3. Uncorrelated to existing sleeves
4. Worth the effort
5. t-stat ≥ 3.0 (Bonferroni-adjusted for trials)

## What this discipline has done
- Killed [[V8 Contamination|V8]] before $1 was risked
- Killed [[Failed Breakout Dead|failed-breakout]] cleanly (0/30 sig tests)
- Killed [[GEX Dead|GEX]] (settled by external pre-registered backtest)
- Killed [[Cross-Asset Trend v2 Ablation|trend tweaks]] (all 3 made it worse)
- Validated [[Cross-Asset Trend]] (Sharpe 0.62 holds both OOS halves)
- Validated [[Bond Curve Carry]] (Sharpe 0.50 over 20 years)

= 8 dead, 2 live, $0 lost.
