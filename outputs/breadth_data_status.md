# Breadth Data Status

Generated at: 2026-12-08T06:48:57.660240+00:00

Provider available: True
True breadth available: False
True breadth symbols: SPY, DIA
Proxy-only symbols: IWM
Average breadth quality score: 67.0
Stale data: True

## Market Internal Resonance

- resonance_score: 64.18
- resonance_state: mixed
- label: partial_resonance
- aligned_symbols: SPY
- surface_only_symbols: none
- sector_score: 62.0
- equal_weight_vs_cap_weight_20d: 0.027251
- small_cap_vs_large_cap_20d: 0.011096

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
- percent_above_20d / 50d / 200d: 0.6342 / 0.6414 / 0.598
- advancers / decliners / A-D ratio: 279 / 223 / 1.2511
- new highs/lows 20d: 76 / 19
- new highs/lows 52w: 29 / 2
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 52.19 / 95.82 / 39.67 / 100.0
- internal_resonance: aligned / score 73.02 / SPY 内部共振：成分股 20d 上方比例 63%，行业参与 70%，confirmation 96 高于 conflict 40。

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
- internal_resonance: weak / score 23.71 / QQQ 暂无内部共振：成分股参与度、行业参与或等权/小盘代理不足。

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
- percent_above_20d / 50d / 200d: 0.5667 / 0.6 / 0.7
- advancers / decliners / A-D ratio: 15 / 15 / 1.0
- new highs/lows 20d: 6 / 2
- new highs/lows 52w: 2 / 0
- improvement / deterioration / confirmation / conflict / quality: 96.2 / 53.33 / 93.0 / 40.53 / 100.0
- internal_resonance: mixed / score 69.92 / DIA 内部信号分歧：成分股/行业有部分支持，但等权、小盘或新高新低没有完全确认。

### IWM

- status: proxy
- source: iwm-spy-relative-strength-proxy
- latest_date: 2026-12-07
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
- improvement / deterioration / confirmation / conflict / quality: 56.82 / 47.6 / 58.61 / 44.7 / 64
- internal_resonance: weak / score 49.59 / IWM 暂无内部共振：成分股参与度、行业参与或等权/小盘代理不足。

## Notes

- IWM is explicitly proxy-only until a stable Russell 2000 constituent feed is added.
- Cached data may be used only when marked; stale breadth is not treated as fresh evidence.
- This report does not change Alpha v1 threshold or status.
