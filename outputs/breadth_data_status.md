# Breadth Data Status

Generated at: 2026-12-02T17:56:04.873303+00:00

Provider available: True
True breadth available: False
True breadth symbols: SPY, DIA
Proxy-only symbols: IWM
Average breadth quality score: 67.0
Stale data: True

## Market Internal Resonance

- resonance_score: 71.73
- resonance_state: aligned
- label: market_internal_resonance
- aligned_symbols: none
- surface_only_symbols: QQQ
- sector_score: 80.0
- equal_weight_vs_cap_weight_20d: 0.022505
- small_cap_vs_large_cap_20d: 0.009413

## Universe Status

### SPY

- status: available
- source: wikipedia-sp500
- latest_date: 2026-11-30
- true_breadth: True
- proxy: False
- constituents used / expected: 503 / 503
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.5089 / 0.6275 / 0.576
- advancers / decliners / A-D ratio: 226 / 275 / 0.8218
- new highs/lows 20d: 26 / 7
- new highs/lows 52w: 7 / 0
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 47.76 / 96.18 / 36.3 / 100.0
- internal_resonance: mixed / score 82.67 / SPY 内部信号分歧：成分股/行业有部分支持，但等权、小盘或新高新低没有完全确认。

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
- internal_resonance: surface_only / score 13.41 / QQQ 指数表面强但内部没充分跟上：confirmation 9，conflict 69，RSP/SPY 2.25%，IWM/SPY 0.94%。

### DIA

- status: available
- source: static-dow30-list
- latest_date: 2026-11-30
- true_breadth: True
- proxy: False
- constituents used / expected: 30 / 30
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.5 / 0.6 / 0.6667
- advancers / decliners / A-D ratio: 16 / 14 / 1.1429
- new highs/lows 20d: 4 / 0
- new highs/lows 52w: 2 / 0
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 63.32 / 94.93 / 48.13 / 100.0
- internal_resonance: mixed / score 79.54 / DIA 内部信号分歧：成分股/行业有部分支持，但等权、小盘或新高新低没有完全确认。

### IWM

- status: proxy
- source: iwm-spy-relative-strength-proxy
- latest_date: 2026-12-02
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
- improvement / deterioration / confirmation / conflict / quality: 66.87 / 48.44 / 66.15 / 45.33 / 64
- internal_resonance: mixed / score 52.99 / IWM 内部信号分歧：成分股/行业有部分支持，但等权、小盘或新高新低没有完全确认。

## Notes

- IWM is explicitly proxy-only until a stable Russell 2000 constituent feed is added.
- Cached data may be used only when marked; stale breadth is not treated as fresh evidence.
- This report does not change Alpha v1 threshold or status.
