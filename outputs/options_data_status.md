# Options / Volatility Structure Status

Generated at: `2026-12-08T14:55:48.903911+00:00`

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

- VIX: `22.020000457763672`
- VIX9D: `23.81999969482422`
- VIX3M: `22.959999084472656`
- VIX6M: `23.799999237060547`
- VVIX: `101.5`
- SKEW: `146.92999267578125`
- term_structure_state: `normal`
- volatility_reversal_score: `0.5419`
- panic_release_score: `0.4794`
- tail_risk_score: `0.5785`
- option_stress_score: `0.6201`
- failed_bounce_options_risk: `0.6245`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-07 | 146.92999267578125 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-08 | 22.020000457763672 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-08 | 22.959999084472656 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-08 | 23.799999237060547 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-08 | 23.81999969482422 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-08 | 101.5 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
