# Breadth Data Status

Generated at: 2026-12-18T17:45:39.776956+00:00

Provider available: True
True breadth available: False
True breadth symbols: SPY, DIA
Proxy-only symbols: IWM
Average breadth quality score: 67.0
Stale data: True

## Market Internal Resonance

- resonance_score: 28.32
- resonance_state: surface_only
- label: index_surface_strength
- aligned_symbols: none
- surface_only_symbols: SPY, QQQ, DIA
- sector_score: 56.0
- equal_weight_vs_cap_weight_20d: 0.004854
- small_cap_vs_large_cap_20d: -0.002247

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
- improvement / deterioration / confirmation / conflict / quality: 5.51 / 100.0 / 23.97 / 85.0 / 100.0
- internal_resonance: surface_only / score 17.93 / SPY 指数表面强但内部没充分跟上：confirmation 24，conflict 85，RSP/SPY 0.49%，IWM/SPY -0.22%。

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
- internal_resonance: surface_only / score 9.56 / QQQ 指数表面强但内部没充分跟上：confirmation 9，conflict 69，RSP/SPY 0.49%，IWM/SPY -0.22%。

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
- improvement / deterioration / confirmation / conflict / quality: 9.57 / 100.0 / 26.89 / 85.0 / 100.0
- internal_resonance: surface_only / score 20.12 / DIA 指数表面强但内部没充分跟上：confirmation 27，conflict 85，RSP/SPY 0.49%，IWM/SPY -0.22%。

### IWM

- status: proxy
- source: iwm-spy-relative-strength-proxy
- latest_date: 2026-12-18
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
- improvement / deterioration / confirmation / conflict / quality: 54.08 / 47.84 / 56.56 / 44.88 / 64
- internal_resonance: weak / score 46.91 / IWM 暂无内部共振：成分股参与度、行业参与或等权/小盘代理不足。

## Notes

- IWM is explicitly proxy-only until a stable Russell 2000 constituent feed is added.
- Cached data may be used only when marked; stale breadth is not treated as fresh evidence.
- This report does not change Alpha v1 threshold or status.
