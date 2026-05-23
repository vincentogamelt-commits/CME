---
tags: [validation, methodology]
---

# Walk-Forward OOS

Standard honest validation: train on past, test on future, never peek.

## Setup
- Expanding window (or rolling fixed-size)
- Train fold → test fold → roll forward
- Embargo + purge at boundaries (drop labels overlapping train/test)
- Costs realistic
- Nothing optimised on the test fold

## Why purge matters
Triple-barrier labels look forward N bars. If train ends at t=1000 and test starts at t=1001, training samples at t=999 have labels using t=999+N — which OVERLAPS test fold. Drop those samples (purge) + embargo a buffer.

## In this project
- [[Cross-Asset Trend]]: a-priori signals (63/126/252d), no fitting → every year is OOS by construction
- [[Bond Curve Carry]]: same — a-priori threshold, no fit
- [[V8 Contamination]]: `v8_clean_retrain_oos.py` did proper purged walk-forward → killed V8 with 0 trades every OOS fold
- [[Failed Breakout Dead]]: `study_failed_breakout.py` did per-year OOS

## Practical OOS split for stability
Half-and-half split + check both halves Sharpe > 0. [[Cross-Asset Trend]] passed (0.54 / 0.71).

## Related
[[Bonferroni]] · [[Aronson Protocol]] · [[Backtest Overfitting]] · [[V8 Contamination]]
