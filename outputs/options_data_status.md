# Options / Volatility Structure Status

Generated at: `2026-12-01T17:27:43.678005+00:00`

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

- VIX: `19.8700008392334`
- VIX9D: `20.25`
- VIX3M: `21.190000534057617`
- VIX6M: `22.639999389648438`
- VVIX: `92.97000122070312`
- SKEW: `148.4600067138672`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.8788`
- tail_risk_score: `0.4344`
- option_stress_score: `0.3471`
- failed_bounce_options_risk: `0.3301`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-11-30 | 148.4600067138672 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-01 | 19.8700008392334 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-01 | 21.190000534057617 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-01 | 22.639999389648438 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-01 | 20.25 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-01 | 92.97000122070312 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
