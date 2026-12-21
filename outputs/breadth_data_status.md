# Breadth Data Status

Generated at: 2026-12-21T21:07:06.439245+00:00

Provider available: True
True breadth available: False
True breadth symbols: SPY, DIA
Proxy-only symbols: IWM
Average breadth quality score: 67.0
Stale data: True

## Market Internal Resonance

- resonance_score: 46.63
- resonance_state: surface_only
- label: index_surface_strength
- aligned_symbols: none
- surface_only_symbols: SPY, QQQ, DIA, IWM
- sector_score: 52.0
- equal_weight_vs_cap_weight_20d: -0.025029
- small_cap_vs_large_cap_20d: -0.017682

## Universe Status

### SPY

- status: available
- source: wikipedia-sp500
- latest_date: 2026-12-18
- true_breadth: True
- proxy: False
- constituents used / expected: 503 / 503
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.4215 / 0.4175 / 0.496
- advancers / decliners / A-D ratio: 405 / 97 / 4.1753
- new highs/lows 20d: 56 / 12
- new highs/lows 52w: 8 / 5
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 68.71 / 94.5 / 52.22 / 100.0
- internal_resonance: surface_only / score 55.34 / SPY 指数表面强但内部没充分跟上：confirmation 94，conflict 52，RSP/SPY -2.50%，IWM/SPY -1.77%。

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
- internal_resonance: surface_only / score 7.22 / QQQ 指数表面强但内部没充分跟上：confirmation 9，conflict 69，RSP/SPY -2.50%，IWM/SPY -1.77%。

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
- internal_resonance: surface_only / score 53.27 / DIA 指数表面强但内部没充分跟上：confirmation 94，conflict 54，RSP/SPY -2.50%，IWM/SPY -1.77%。

### IWM

- status: proxy
- source: iwm-spy-relative-strength-proxy
- latest_date: 2026-12-21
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
- improvement / deterioration / confirmation / conflict / quality: 45.71 / 46.37 / 50.28 / 43.77 / 64
- internal_resonance: surface_only / score 31.27 / IWM 指数表面强但内部没充分跟上：confirmation 50，conflict 44，RSP/SPY -2.50%，IWM/SPY -1.77%。

## Notes

- IWM is explicitly proxy-only until a stable Russell 2000 constituent feed is added.
- Cached data may be used only when marked; stale breadth is not treated as fresh evidence.
- This report does not change Alpha v1 threshold or status.
