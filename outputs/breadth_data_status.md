# Breadth Data Status

Generated at: 2026-12-23T19:02:57.748157+00:00

Provider available: True
True breadth available: False
True breadth symbols: SPY, DIA
Proxy-only symbols: IWM
Average breadth quality score: 67.0
Stale data: True

## Market Internal Resonance

- resonance_score: 50.72
- resonance_state: surface_only
- label: index_surface_strength
- aligned_symbols: none
- surface_only_symbols: SPY, QQQ, DIA, IWM
- sector_score: 76.0
- equal_weight_vs_cap_weight_20d: -0.001269
- small_cap_vs_large_cap_20d: -0.011909

## Universe Status

### SPY

- status: available
- source: wikipedia-sp500
- latest_date: 2026-12-21
- true_breadth: True
- proxy: False
- constituents used / expected: 503 / 503
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.4215 / 0.4195 / 0.5
- advancers / decliners / A-D ratio: 406 / 96 / 4.2292
- new highs/lows 20d: 56 / 12
- new highs/lows 52w: 8 / 5
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 68.63 / 94.51 / 52.16 / 100.0
- internal_resonance: surface_only / score 59.12 / SPY 指数表面强但内部没充分跟上：confirmation 95，conflict 52，RSP/SPY -0.13%，IWM/SPY -1.19%。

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
- internal_resonance: surface_only / score 11.14 / QQQ 指数表面强但内部没充分跟上：confirmation 9，conflict 69，RSP/SPY -0.13%，IWM/SPY -1.19%。

### DIA

- status: available
- source: static-dow30-list
- latest_date: 2026-12-18
- true_breadth: True
- proxy: False
- constituents used / expected: 30 / 30
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.4333 / 0.3667 / 0.7
- advancers / decliners / A-D ratio: 26 / 4 / 6.5
- new highs/lows 20d: 3 / 1
- new highs/lows 52w: 1 / 1
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 70.66 / 94.35 / 53.7 / 100.0
- internal_resonance: surface_only / score 57.19 / DIA 指数表面强但内部没充分跟上：confirmation 94，conflict 54，RSP/SPY -0.13%，IWM/SPY -1.19%。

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
- improvement / deterioration / confirmation / conflict / quality: 55.27 / 54.06 / 57.45 / 49.54 / 64
- internal_resonance: surface_only / score 35.86 / IWM 指数表面强但内部没充分跟上：confirmation 57，conflict 50，RSP/SPY -0.13%，IWM/SPY -1.19%。

## Notes

- IWM is explicitly proxy-only until a stable Russell 2000 constituent feed is added.
- Cached data may be used only when marked; stale breadth is not treated as fresh evidence.
- This report does not change Alpha v1 threshold or status.
