# Breadth Data Status

Generated at: 2026-12-31T19:53:26.291375+00:00

Provider available: True
True breadth available: False
True breadth symbols: SPY, DIA
Proxy-only symbols: IWM
Average breadth quality score: 67.0
Stale data: True

## Market Internal Resonance

- resonance_score: 46.35
- resonance_state: surface_only
- label: index_surface_strength
- aligned_symbols: none
- surface_only_symbols: SPY, QQQ, DIA, IWM
- sector_score: 16.0
- equal_weight_vs_cap_weight_20d: -0.007785
- small_cap_vs_large_cap_20d: -0.040565

## Universe Status

### SPY

- status: available
- source: wikipedia-sp500
- latest_date: 2026-12-28
- true_breadth: True
- proxy: False
- constituents used / expected: 503 / 503
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.6561 / 0.5169 / 0.578
- advancers / decliners / A-D ratio: 246 / 256 / 0.9609
- new highs/lows 20d: 47 / 8
- new highs/lows 52w: 10 / 0
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 32.48 / 97.4 / 24.69 / 100.0
- internal_resonance: surface_only / score 59.3 / SPY 指数表面强但内部没充分跟上：confirmation 97，conflict 25，RSP/SPY -0.78%，IWM/SPY -4.06%。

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
- internal_resonance: surface_only / score 3.21 / QQQ 指数表面强但内部没充分跟上：confirmation 9，conflict 69，RSP/SPY -0.78%，IWM/SPY -4.06%。

### DIA

- status: available
- source: static-dow30-list
- latest_date: 2026-12-28
- true_breadth: True
- proxy: False
- constituents used / expected: 30 / 30
- coverage_ratio: 1.0
- stale_constituents: False
- stale_price_data: False
- percent_above_20d / 50d / 200d: 0.7333 / 0.3667 / 0.7
- advancers / decliners / A-D ratio: 12 / 18 / 0.6667
- new highs/lows 20d: 2 / 0
- new highs/lows 52w: 0 / 0
- improvement / deterioration / confirmation / conflict / quality: 100.0 / 49.64 / 96.03 / 37.73 / 100.0
- internal_resonance: surface_only / score 60.64 / DIA 指数表面强但内部没充分跟上：confirmation 96，conflict 38，RSP/SPY -0.78%，IWM/SPY -4.06%。

### IWM

- status: proxy
- source: iwm-spy-relative-strength-proxy
- latest_date: 2026-12-31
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
- improvement / deterioration / confirmation / conflict / quality: 27.39 / 82.18 / 36.54 / 70.64 / 64
- internal_resonance: surface_only / score 19.12 / IWM 指数表面强但内部没充分跟上：confirmation 37，conflict 71，RSP/SPY -0.78%，IWM/SPY -4.06%。

## Notes

- IWM is explicitly proxy-only until a stable Russell 2000 constituent feed is added.
- Cached data may be used only when marked; stale breadth is not treated as fresh evidence.
- This report does not change Alpha v1 threshold or status.
