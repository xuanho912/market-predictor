# Options / Volatility Structure Status

Generated at: `2026-12-22T10:49:58.790743+00:00`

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

- VIX: `17.729999542236328`
- VIX9D: `14.829999923706055`
- VIX3M: `19.889999389648438`
- VIX6M: `22.18000030517578`
- VVIX: `87.37999725341797`
- SKEW: `150.6999969482422`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.78`
- tail_risk_score: `0.3756`
- option_stress_score: `0.253`
- failed_bounce_options_risk: `0.2643`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-21 | 150.6999969482422 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-22 | 17.729999542236328 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-21 | 19.889999389648438 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-21 | 22.18000030517578 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-21 | 14.829999923706055 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-21 | 87.37999725341797 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
