# Breadth Data Status

Generated at: 2026-12-15T16:42:45.835093+00:00

Provider available: True
True breadth available: False
True breadth symbols: SPY, DIA
Proxy-only symbols: IWM
Average breadth quality score: 67.0
Stale data: True

## Market Internal Resonance

- resonance_score: 33.85
- resonance_state: weak
- label: no_internal_resonance
- aligned_symbols: none
- surface_only_symbols: none
- sector_score: 6.0
- equal_weight_vs_cap_weight_20d: 0.015566
- small_cap_vs_large_cap_20d: 0.009673

## Universe Status

### SPY

- status: available
- source: wikipedia-sp500
- latest_date: 2026-12-14
- true_breadth: True
- proxy: False
- constituents used / expected: 503 / 503
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.2207 / 0.3499 / 0.466
- advancers / decliners / A-D ratio: 142 / 359 / 0.3955
- new highs/lows 20d: 9 / 141
- new highs/lows 52w: 1 / 20
- improvement / deterioration / confirmation / conflict / quality: 23.51 / 100.0 / 36.93 / 76.0 / 100.0
- internal_resonance: weak / score 30.07 / SPY 暂无内部共振：成分股参与度、行业参与或等权/小盘代理不足。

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
- internal_resonance: weak / score 16.97 / QQQ 暂无内部共振：成分股参与度、行业参与或等权/小盘代理不足。

### DIA

- status: available
- source: static-dow30-list
- latest_date: 2026-12-14
- true_breadth: True
- proxy: False
- constituents used / expected: 30 / 30
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.2333 / 0.4 / 0.6
- advancers / decliners / A-D ratio: 9 / 21 / 0.4286
- new highs/lows 20d: 1 / 12
- new highs/lows 52w: 0 / 3
- improvement / deterioration / confirmation / conflict / quality: 27.57 / 100.0 / 39.85 / 76.0 / 100.0
- internal_resonance: weak / score 32.26 / DIA 暂无内部共振：成分股参与度、行业参与或等权/小盘代理不足。

### IWM

- status: proxy
- source: iwm-spy-relative-strength-proxy
- latest_date: 2026-12-15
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
- improvement / deterioration / confirmation / conflict / quality: 45.28 / 59.18 / 49.96 / 53.39 / 64
- internal_resonance: weak / score 39.21 / IWM 暂无内部共振：成分股参与度、行业参与或等权/小盘代理不足。

## Notes

- IWM is explicitly proxy-only until a stable Russell 2000 constituent feed is added.
- Cached data may be used only when marked; stale breadth is not treated as fresh evidence.
- This report does not change Alpha v1 threshold or status.
