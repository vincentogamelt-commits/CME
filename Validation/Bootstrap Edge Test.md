---
tags: [validation, methodology]
---

# Bootstrap Edge Test (Grimes)

Permutation test: is the strategy's forward return distinguishable from a random bar's?

## Method
1. Compute mean forward return at event bars (the "edge")
2. Build null distribution: 5,000 random samples of N bars from baseline, take mean each → null dist
3. p-value = fraction of null means ≥ event mean
4. Threshold typically p < 0.05 (or Bonferroni-adjusted)

## In this project
[[Failed Breakout Dead]] used this — 5,000 bootstrap iterations per (timeframe × side × horizon) combo. 30 tests total. **0 passed Bonferroni p < 0.0017.**

## Why bootstrap not t-test
Returns are fat-tailed, skewed, autocorrelated. Bootstrap doesn't assume normality. Cleaner.

## Min sample
Grimes: ≥30 events for any reasonable signal. Fewer = no statistical power.

## Related
[[Walk-Forward OOS]] · [[Bonferroni]] · [[Failed Breakout Dead]] · [[Aronson Protocol]]
