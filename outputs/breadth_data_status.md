# Breadth Data Status

Generated at: 2026-12-06T20:34:22.491984+00:00

Provider available: True
True breadth available: False
True breadth symbols: SPY, DIA
Proxy-only symbols: IWM
Average breadth quality score: 67.0
Stale data: True

## Market Internal Resonance

- resonance_score: 69.33
- resonance_state: mixed
- label: partial_resonance
- aligned_symbols: SPY
- surface_only_symbols: QQQ
- sector_score: 76.0
- equal_weight_vs_cap_weight_20d: 0.02013
- small_cap_vs_large_cap_20d: 0.024499

## Universe Status

### SPY

- status: available
- source: wikipedia-sp500
- latest_date: 2026-12-04
- true_breadth: True
- proxy: False
- constituents used / expected: 503 / 503
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.6501 / 0.6454 / 0.604
- advancers / decliners / A-D ratio: 299 / 203 / 1.4729
- new highs/lows 20d: 78 / 13
- new highs/lows 52w: 25 / 0
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 40.09 / 96.79 / 30.46 / 100.0
- internal_resonance: aligned / score 78.58 / SPY 内部共振：成分股 20d 上方比例 65%，行业参与 80%，confirmation 97 高于 conflict 30。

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
- internal_resonance: surface_only / score 13.41 / QQQ 指数表面强但内部没充分跟上：confirmation 9，conflict 69，RSP/SPY 2.01%，IWM/SPY 2.45%。

### DIA

- status: available
- source: static-dow30-list
- latest_date: 2026-12-04
- true_breadth: True
- proxy: False
- constituents used / expected: 30 / 30
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.6 / 0.6 / 0.6333
- advancers / decliners / A-D ratio: 16 / 14 / 1.1429
- new highs/lows 20d: 4 / 1
- new highs/lows 52w: 2 / 0
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 45.82 / 96.33 / 34.82 / 100.0
- internal_resonance: mixed / score 75.21 / DIA 内部信号分歧：成分股/行业有部分支持，但等权、小盘或新高新低没有完全确认。

### IWM

- status: proxy
- source: iwm-spy-relative-strength-proxy
- latest_date: 2026-12-04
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
- improvement / deterioration / confirmation / conflict / quality: 64.03 / 35.75 / 64.03 / 35.82 / 64
- internal_resonance: mixed / score 54.19 / IWM 内部信号分歧：成分股/行业有部分支持，但等权、小盘或新高新低没有完全确认。

## Notes

- IWM is explicitly proxy-only until a stable Russell 2000 constituent feed is added.
- Cached data may be used only when marked; stale breadth is not treated as fresh evidence.
- This report does not change Alpha v1 threshold or status.
