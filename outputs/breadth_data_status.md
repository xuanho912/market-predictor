# Breadth Data Status

Generated at: 2026-12-24T00:34:01.420085+00:00

Provider available: True
True breadth available: False
True breadth symbols: SPY, DIA
Proxy-only symbols: IWM
Average breadth quality score: 67.0
Stale data: True

## Market Internal Resonance

- resonance_score: 57.92
- resonance_state: surface_only
- label: index_surface_strength
- aligned_symbols: none
- surface_only_symbols: QQQ, IWM
- sector_score: 82.0
- equal_weight_vs_cap_weight_20d: -0.011972
- small_cap_vs_large_cap_20d: -0.023172

## Universe Status

### SPY

- status: available
- source: wikipedia-sp500
- latest_date: 2026-12-23
- true_breadth: True
- proxy: False
- constituents used / expected: 503 / 503
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.503 / 0.4612 / 0.542
- advancers / decliners / A-D ratio: 410 / 93 / 4.4086
- new highs/lows 20d: 59 / 5
- new highs/lows 52w: 8 / 0
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 47.32 / 96.21 / 35.96 / 100.0
- internal_resonance: mixed / score 69.22 / SPY 内部信号分歧：成分股/行业有部分支持，但等权、小盘或新高新低没有完全确认。

### QQQ

- status: missing
- source: wikipedia-nasdaq100
- latest_date: None
- true_breadth: False
- proxy: False
- constituents used / expected: 0 / 6
- coverage_ratio: 0.0
- stale_constituents: False
- stale_price_data: True
- percent_above_20d / 50d / 200d: None / None / None
- advancers / decliners / A-D ratio: 0 / 0 / 0.0
- new highs/lows 20d: 0 / 0
- new highs/lows 52w: 0 / 0
- improvement / deterioration / confirmation / conflict / quality: 8.67 / 70.67 / 9.39 / 69.07 / 4.0
- internal_resonance: surface_only / score 10.91 / QQQ 指数表面强但内部没充分跟上：confirmation 9，conflict 69，RSP/SPY -1.20%，IWM/SPY -2.32%。

### DIA

- status: available
- source: static-dow30-list
- latest_date: 2026-12-23
- true_breadth: True
- proxy: False
- constituents used / expected: 30 / 30
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.5 / 0.3667 / 0.7
- advancers / decliners / A-D ratio: 27 / 3 / 9.0
- new highs/lows 20d: 4 / 1
- new highs/lows 52w: 2 / 0
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 63.36 / 94.93 / 48.15 / 100.0
- internal_resonance: mixed / score 71.01 / DIA 内部信号分歧：成分股/行业有部分支持，但等权、小盘或新高新低没有完全确认。

### IWM

- status: proxy
- source: iwm-spy-relative-strength-proxy
- latest_date: 2026-12-23
- true_breadth: False
- proxy: True
- constituents used / expected: None / None
- coverage_ratio: None
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: None / None / None
- advancers / decliners / A-D ratio: None / None / None
- new highs/lows 20d: None / None
- new highs/lows 52w: None / None
- improvement / deterioration / confirmation / conflict / quality: 47.69 / 59.62 / 51.77 / 53.71 / 64
- internal_resonance: surface_only / score 33.52 / IWM 指数表面强但内部没充分跟上：confirmation 52，conflict 54，RSP/SPY -1.20%，IWM/SPY -2.32%。

## Notes

- IWM is explicitly proxy-only until a stable Russell 2000 constituent feed is added.
- Cached data may be used only when marked; stale breadth is not treated as fresh evidence.
- This report does not change Alpha v1 threshold or status.
