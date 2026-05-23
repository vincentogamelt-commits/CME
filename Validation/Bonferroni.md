---
tags: [validation, methodology]
---

# Bonferroni Correction

Multiple-testing correction. If you test N strategies, the bar for any individual one is `α/N`, not `α`.

## Why
Run 20 backtests with random noise → ~1 will show p < 0.05 by pure luck. With more tests, more false positives.

## Bar this project uses
- For ad-hoc backtests: Bonferroni `α / n_tests`
- [[Harvey Factor Zoo|Harvey/Liu/Zhu (2016)]]: with proper multiple-testing math the credible **t-stat bar is 3.0**, not 1.96. Only ~9 of 316 published factors clear it.

## Applied in this project
- [[Failed Breakout Dead]]: 30 significance tests run → required p < 0.05/30 = **0.0017**. 0 passed.
- General principle: don't permute backtest configs hunting for a winner — that IS the trap.

## Related fact
- [[McLean Pontiff]]: anomalies decay 26% OOS, 58% post-publication. So even surviving Bonferroni isn't enough — decay further hits.

## Related
[[Walk-Forward OOS]] · [[Backtest Overfitting]] · [[Harvey Factor Zoo]] · [[McLean Pontiff]]
