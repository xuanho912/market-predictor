# Options / Volatility Structure Status

Generated at: `2026-12-01T09:28:00.384508+00:00`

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

- VIX: `21.209999084472656`
- VIX9D: `22.889999389648438`
- VIX3M: `22.6299991607666`
- VIX6M: `23.969999313354492`
- VVIX: `100.91000366210938`
- SKEW: `148.4600067138672`
- term_structure_state: `contango`
- volatility_reversal_score: `0.9905`
- panic_release_score: `0.9205`
- tail_risk_score: `0.5497`
- option_stress_score: `0.4037`
- failed_bounce_options_risk: `0.3925`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-11-30 | 148.4600067138672 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-01 | 21.209999084472656 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-11-30 | 22.6299991607666 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-11-30 | 23.969999313354492 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-11-30 | 22.889999389648438 | yahoo-chart | True | False |
| ^VVIX | available | 2026-11-30 | 100.91000366210938 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
