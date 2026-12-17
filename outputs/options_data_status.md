# Options / Volatility Structure Status

Generated at: `2026-12-17T02:55:39.194326+00:00`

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

- VIX: `23.770000457763672`
- VIX9D: `23.25`
- VIX3M: `24.510000228881836`
- VIX6M: `25.09000015258789`
- VVIX: `99.88999938964844`
- SKEW: `139.52000427246094`
- term_structure_state: `normal`
- volatility_reversal_score: `0.6228`
- panic_release_score: `0.5407`
- tail_risk_score: `0.3908`
- option_stress_score: `0.551`
- failed_bounce_options_risk: `0.5447`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-16 | 139.52000427246094 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-16 | 23.770000457763672 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-16 | 24.510000228881836 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-16 | 25.09000015258789 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-16 | 23.25 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-16 | 99.88999938964844 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
