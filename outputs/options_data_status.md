# Options / Volatility Structure Status

Generated at: `2026-12-17T17:57:29.610978+00:00`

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

- VIX: `20.6200008392334`
- VIX9D: `19.31999969482422`
- VIX3M: `22.350000381469727`
- VIX6M: `23.600000381469727`
- VVIX: `91.30000305175781`
- SKEW: `139.52000427246094`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.8729`
- tail_risk_score: `0.2357`
- option_stress_score: `0.283`
- failed_bounce_options_risk: `0.2528`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-16 | 139.52000427246094 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-17 | 20.6200008392334 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-17 | 22.350000381469727 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-17 | 23.600000381469727 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-17 | 19.31999969482422 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-17 | 91.30000305175781 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
