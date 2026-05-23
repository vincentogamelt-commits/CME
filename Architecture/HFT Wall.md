---
tags: [architecture, wall]
---

# HFT Wall — why Sharpe 3+ is structurally closed

The reason there's no "rocket" for retail.

## Who actually has Sharpe 3+
- **HFT / market-makers** (Citadel Sec, Jane Street, Jump, Virtu, HRT): real Sharpe **5–10+**. Virtu disclosed *1 losing day in 1,238*.
- **Renaissance Medallion**: Sharpe ~2–3 net sustained 30+ years. Closed (employees only), the best quant team in history, never replicated.

## How HFT does it
Not prediction — **market-making.** Earn the spread millions of times a day, hold inventory for milliseconds, diversify across millions of independent tiny trades. Law of large numbers smooths the aggregate.

## What HFT requires
- **Colocation** ($tens of K/month per cabinet inside CME Aurora / NYSE Mahwah)
- **Direct market data feeds** ($tens of K/month)
- **Latency hardware** — FPGAs, custom NICs, microwave links between Chicago + NJ (towers cost $tens of M)
- **Exchange membership + broker-dealer registration + clearing**
- **$10M+** capital before first dollar of profit
- **50–500 person team** — low-latency C++ / FPGA engineers, network engineers, quants

= different industry. Era of the lone HFT genius ended ~2010.

## Why retail can't reach it
Wall is physical (microseconds, colocation) + financial ($millions of capex) + organizational (a firm, not a person).

## What this means for the build
**Stop measuring against Sharpe 3.** Aim at 0.7–1.0 ([[Realistic Sharpe Target]]). That's the real game.

## The honest analogy
"What car reaches the moon" — a car doesn't, that's a rocket. Different machine.

## The honest career fork
If genuinely want the HFT world: **join one** (low-latency C++ → prop shop / market maker). That's a career, not a project this vault tracks.

## Related
[[Realistic Sharpe Target]] · [[Portfolio Composition]] · [[Killed L2 Bot Sharpe -0.03]] · [[V8 Contamination]]
