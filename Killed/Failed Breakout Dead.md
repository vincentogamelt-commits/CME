---
tags: [killed, lesson]
---

# Failed Breakout — dead on ES

**Was the vault's BEST candidate.** Six independent sources (Aronson, Grimes, Connors-Raschke, Wyckoff, Brooks, AMT) all converge on this one pattern as "the confirmed edge." Tested honestly → dead.

## The test
`study_failed_breakout.py`. Turtle Soup (20-bar, a-priori, no fitting).
- 5-min clean ES (prop context)
- Daily clean ES (live context)
- Both long + short
- Also tested + ORDERFLOW (net-delta) confirmation as filter

## Results

| Run | Trades | WR | Net PnL | PF |
|---|---|---|---|---|
| 5-min long (prop) | 5,590 | 39.9% | **−$158,154** | 0.81 |
| 5-min short (prop) | 6,099 | 37.8% | **−$240,954** | 0.72 |
| 5-min + delta long (orderflow) | 2,658 | 39.8% | **−$66,064** | 0.84 |
| 5-min + delta short (orderflow) | 2,891 | 39.1% | **−$101,233** | 0.76 |
| daily long (live) | 94 | 50.0% | +$26,170 | 1.16 (false positive*) |
| daily short (live) | 183 | 31.1% | **−$98,822** | 0.65 |

\* daily long "+$26k" = 94 trades / 12yr, 59% from 2015 alone, drawdown bigger than profit, no significant event-study p-value. Just SPY beta + small-sample noise.

## Bonferroni verdict
**0 of 30** significance tests beat the p < 0.0017 bar. Forward return after a failed breakout is statistically indistinguishable from a random bar.

## Orderflow finding (specific lesson)
Net-delta confirmation did NOT help. Cut losses only by cutting trade count (less cost paid). Retail order flow as confirmation = no directional edge here.

## Killer fact
Gross of cost, 5-min long is +$0.70/trade — pure noise. 5-min short is NEGATIVE gross. Costs turn coin flips into losses; there's nothing under the costs.

## Status
Killed. Vault's master extract `Notes/Prop Indicator — Math Master Extract.md` updated with this result.

## Related
[[V8 Contamination]] · [[Killed L2 Bot Sharpe -0.03]] · [[Bootstrap Edge Test]] · [[Bonferroni]] · [[GEX Dead]]
