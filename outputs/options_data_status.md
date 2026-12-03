# Options / Volatility Structure Status

Generated at: `2026-12-03T15:06:07.911748+00:00`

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

- VIX: `19.799999237060547`
- VIX9D: `20.450000762939453`
- VIX3M: `21.09000015258789`
- VIX6M: `22.479999542236328`
- VVIX: `90.95999908447266`
- SKEW: `152.8000030517578`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.8729`
- tail_risk_score: `0.4624`
- option_stress_score: `0.3553`
- failed_bounce_options_risk: `0.342`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-02 | 152.8000030517578 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-03 | 19.799999237060547 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-03 | 21.09000015258789 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-03 | 22.479999542236328 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-03 | 20.450000762939453 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-03 | 90.95999908447266 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
