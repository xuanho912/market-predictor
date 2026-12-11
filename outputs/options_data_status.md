# Options / Volatility Structure Status

Generated at: `2026-12-11T10:29:08.415440+00:00`

## Summary

- options_available: `True`
- options_partial: `False`
- options_missing: `False`
- options_stale: `False`
- options_source: `market_data_cache/yahoo/stooq`
- vix_term_available: `True`
- vvix_available: `True`
- skew_available: `True`
- put_call_available: `False`
- gamma_available: `False`
- options_quality_score: `92`

## Market Snapshot

- VIX: `26.600000381469727`
- VIX9D: `28.34000015258789`
- VIX3M: `25.829999923706055`
- VIX6M: `25.84000015258789`
- VVIX: `115.5199966430664`
- SKEW: `140.11000061035156`
- term_structure_state: `stress`
- volatility_reversal_score: `0.1933`
- panic_release_score: `0.3908`
- tail_risk_score: `0.6844`
- option_stress_score: `0.8398`
- failed_bounce_options_risk: `0.9637`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-10 | 140.11000061035156 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-11 | 26.600000381469727 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-10 | 25.829999923706055 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-10 | 25.84000015258789 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-10 | 28.34000015258789 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-10 | 115.5199966430664 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
