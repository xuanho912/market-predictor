# Options / Volatility Structure Status

Generated at: `2026-12-30T19:35:39.308139+00:00`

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

- VIX: `17.079999923706055`
- VIX9D: `14.960000038146973`
- VIX3M: `19.350000381469727`
- VIX6M: `21.549999237060547`
- VVIX: `86.93000030517578`
- SKEW: `149.9499969482422`
- term_structure_state: `contango`
- volatility_reversal_score: `0.763`
- panic_release_score: `0.5048`
- tail_risk_score: `0.3521`
- option_stress_score: `0.2443`
- failed_bounce_options_risk: `0.2548`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-29 | 149.9499969482422 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-30 | 17.079999923706055 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-30 | 19.350000381469727 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-30 | 21.549999237060547 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-30 | 14.960000038146973 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-30 | 86.93000030517578 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
