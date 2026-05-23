---
tags: [moc, architecture]
---

# 🟠 Architecture MOC

Portfolio plan + realistic targets + sequence. Back to [[🧠 CME MOC]].

## Core docs
- [[Portfolio Composition]] — how the sleeves stack
- [[Realistic Sharpe Target]] — 0.7–0.85 honest, ~1.3 stretch ceiling
- [[Diversification Math]] — why uncorrelated sleeves compound
- [[HFT Wall]] — why Sharpe 3+ is structurally closed
- [[Project Sequence]] — execution order

## Frame
Goal = a **portfolio of validated, uncorrelated edges on own capital.** Not a prop firm. Not a magic single signal.

## What we have NOW (validated)
[[Cross-Asset Trend]] (0.62) + [[Bond Curve Carry]] (0.50) → combined ~0.73 at ρ≈0.2.

## What unlocks higher target
[[Commodity Carry]] OR [[FX Carry]] as third sleeve → push toward 0.80–0.85.

## What does NOT change the answer
- More indicators
- More signal types on existing markets (see [[Cross-Asset Trend v2 Ablation]])
- HFT-style fast trading (see [[HFT Wall]])
- GEX / unvalidatable inputs (see [[GEX Dead]])

## The real "rocket"
**Compounding × time × validated edge × not blowing up.** Sharpe 0.8 at modest leverage compounded 15–20 years = real wealth. The "rocket" is not the Sharpe number — it's survival × time.
