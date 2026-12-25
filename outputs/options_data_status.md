# Options / Volatility Structure Status

Generated at: `2026-12-25T01:45:18.433090+00:00`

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

- VIX: `14.819999694824219`
- VIX9D: `11.710000038146973`
- VIX3M: `18.709999084472656`
- VIX6M: `21.139999389648438`
- VVIX: `79.12000274658203`
- SKEW: `152.3699951171875`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.78`
- tail_risk_score: `0.346`
- option_stress_score: `0.0956`
- failed_bounce_options_risk: `0.1718`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-24 | 152.3699951171875 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-24 | 14.819999694824219 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-24 | 18.709999084472656 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-24 | 21.139999389648438 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-24 | 11.710000038146973 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-24 | 79.12000274658203 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
