# Options / Volatility Structure Status

Generated at: `2026-12-15T16:19:07.169956+00:00`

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

- VIX: `25.299999237060547`
- VIX9D: `25.709999084472656`
- VIX3M: `25.670000076293945`
- VIX6M: `26.020000457763672`
- VVIX: `104.68000030517578`
- SKEW: `143.61000061035156`
- term_structure_state: `normal`
- volatility_reversal_score: `0.5655`
- panic_release_score: `0.537`
- tail_risk_score: `0.5201`
- option_stress_score: `0.6081`
- failed_bounce_options_risk: `0.6153`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-14 | 143.61000061035156 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-15 | 25.299999237060547 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-15 | 25.670000076293945 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-15 | 26.020000457763672 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-15 | 25.709999084472656 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-15 | 104.68000030517578 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
