---
tags: [data, tool, parser]
---

# scid_fast.py — Sierra `.scid` parser

Fast vectorised parser for Sierra Chart's binary `.scid` files → 1-minute OHLCV+DOM bars.

## File location
`C:\Users\vince\trading\scid_fast.py`

## API
```python
from scid_fast import scid_minute_bars
df = scid_minute_bars("C:/SierraChart/Data/CL.scid")
# DataFrame: dt, open, high, low, close, volume, bidvol, askvol, numtrades, delta
```

## How it works
- 56-byte header + 40-byte records (datetime int64, OHLC float32×4, counts uint32×4)
- `np.fromfile` reads whole file in one shot
- `np.add.reduceat` for segmented minute aggregation
- Handles multi-GB files in seconds (pure-Python loop was unusable)

## Built originally for
[[V8 Contamination]] cleanup — `build_clean_es.py` used this to produce `historical_es_clean.csv`.

## Used now for
- [[Validate Carry]] (CLM26 vs CLN26)
- [[Commodity Carry]] (when deferred series available)
- Quick depth checks on `.scid` files

## CLI
```bash
python scid_fast.py path/to/file.scid
# prints bar count + date range
```

## Related
[[Sierra Chart Setup]] · [[V8 Contamination]] · [[Validate Carry]] · [[Commodity Carry]]
