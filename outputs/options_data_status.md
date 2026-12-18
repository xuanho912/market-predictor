# Options / Volatility Structure Status

Generated at: `2026-12-18T10:04:17.271845+00:00`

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

- VIX: `20.809999465942383`
- VIX9D: `19.479999542236328`
- VIX3M: `22.010000228881836`
- VIX6M: `23.34000015258789`
- VVIX: `92.98999786376953`
- SKEW: `141.00999450683594`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.8788`
- tail_risk_score: `0.284`
- option_stress_score: `0.2995`
- failed_bounce_options_risk: `0.2715`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-17 | 141.00999450683594 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-18 | 20.809999465942383 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-17 | 22.010000228881836 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-17 | 23.34000015258789 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-17 | 19.479999542236328 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-17 | 92.98999786376953 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
