---
tags: [validation, methodology]
---

# Deflated Sharpe Ratio

Bailey & López de Prado (2014). Penalises Sharpe for number of configurations tested.

## Why needed
Test 7 backtest configurations on random noise → you'll find one with Sharpe > 1.0. Test 100 configs → Sharpe ≈ 2.5. Raw Sharpe lies about edge if you searched many configs.

## The formula
Deflated Sharpe accounts for:
- Number of trials N
- Sample variance + skew + kurtosis of strategy returns
- Backtest length

Result: a Sharpe value that, after adjustment, you can compare honestly to a true-null hypothesis.

## Practical rule
- ~7 configs tried → discount raw Sharpe by ~30%
- ~100 configs → discount ~60%
- Raw Sharpe > 2 from many trials ≈ likely zero true edge

## Applied here
- [[Cross-Asset Trend]]: zero configs tested (a-priori), Sharpe 0.62 reads ~as-is
- [[Cross-Asset Trend v2 Ablation]]: 4 configs tested — even the BEST (0.61) doesn't beat v1 baseline, so no question of overfitting
- Refused to permute trend configs hunting for winners — that's the trap

## Related
[[Backtest Overfitting]] · [[Bonferroni]] · [[Walk-Forward OOS]] · [[Harvey Factor Zoo]]
