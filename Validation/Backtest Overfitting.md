---
tags: [validation, methodology]
---

# Backtest Overfitting

The single biggest reason backtests lie.

## Why backtests overfit
- Multiple hypothesis testing (try 100 things, one wins by luck)
- Parameter optimisation (fit the past, not the future)
- Survivorship bias in universe
- Look-ahead bias in features
- Selection bias (only report the winners)

## Real numbers
- [[McLean Pontiff]]: anomaly returns **−58% post-publication**
- [[Hou Xue Zhang]]: of 452 anomalies, **82% fail** proper replication
- [[Harvey Factor Zoo]]: of 316 published factors, **~9 survive** the t≥3.0 bar

= most of finance research is overfit.

## The V8 case study
[[V8 Contamination]] — 96% backtest win rate, profit factor 25. ALL of it was a `drop_duplicates(keep="last")` bug that spliced wrong contracts into the data. Zero edge after fix.

## Defenses (used in this project)
- [[Walk-Forward OOS]] purged
- [[Bonferroni]] correction
- [[Bootstrap Edge Test]]
- [[Deflated Sharpe]]
- [[Aronson Protocol]]
- A-priori hypothesis (no post-hoc parameter hunting)

## Related
[[McLean Pontiff]] · [[Harvey Factor Zoo]] · [[Hou Xue Zhang]] · [[V8 Contamination]] · [[Cross-Asset Trend v2 Ablation]]
