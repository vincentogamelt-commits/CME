---
tags: [killed, lesson, v8]
---

# V8 Contamination — the lesson

**The original project.** XGBoost ML bot for ES intraday HIGH-vol VWAP mean-reversion. Looked spectacular. Was a bug.

## The "result" that lied
- 96% win rate
- Profit factor 25
- Idealised Monte-Carlo + PBO all "passed"
- About to deploy on Apex prop

## The bug
`historical_es_dom.csv` stitched 10 quarterly contracts with `drop_duplicates(keep="last")` → kept latest-listed contract per minute, not front-month. **16% of bars were the wrong contract.** Jul–Sep 2025: 17,732 December bars spliced into a period that should have been 100% September.

Wrong-contract prices = ~30–60 pts off (calendar spread) → series whipsawed → `vol_240` feature inflated **~9× (up to 19.8× in roll months)**. V8's HIGH-vol regime triggers fired on the artificial spikes.

**The "edge" was the bug.**

## The autopsy
- `build_clean_es.py` — correct daily volume-based front-month roll → `historical_es_clean.csv`
- `v8_clean_retrain_oos.py` — honest expanding-window walk-forward, labels purged
- Retrained V8 on clean data: **0 trades, every OOS fold.** Max OOS confidence 0.71–0.76, never hit 0.85 trigger
- Re-confirmed on separate 12-year dataset (2014–2026): 0 trades, all 7 yearly folds

## What it cost
**$0.** Discipline caught it before deployment.

## The artifact
- `POSTMORTEM_CASE_STUDY.md` — polished write-up
- `RESEARCH_LOG.md` — full chronology
- Git branch: `claude/v8-research-archive`
- Status: archived as ✓ massive fail, good lesson

## Related
[[Failed Breakout Dead]] · [[Killed L2 Bot Sharpe -0.03]] · [[Walk-Forward OOS]] · [[Backtest Overfitting]] · [[Right Data For Horizon]]
