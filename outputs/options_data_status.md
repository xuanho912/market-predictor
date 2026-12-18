# Options / Volatility Structure Status

Generated at: `2026-12-18T17:45:48.363826+00:00`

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

- VIX: `17.90999984741211`
- VIX9D: `15.520000457763672`
- VIX3M: `20.670000076293945`
- VIX6M: `22.68000030517578`
- VVIX: `89.63999938964844`
- SKEW: `141.00999450683594`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.78`
- tail_risk_score: `0.2267`
- option_stress_score: `0.2147`
- failed_bounce_options_risk: `0.2134`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-17 | 141.00999450683594 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-18 | 17.90999984741211 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-18 | 20.670000076293945 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-18 | 22.68000030517578 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-18 | 15.520000457763672 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-18 | 89.63999938964844 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
