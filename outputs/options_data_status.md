# Options / Volatility Structure Status

Generated at: `2026-12-12T12:01:30.846017+00:00`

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

- VIX: `23.25`
- VIX9D: `23.290000915527344`
- VIX3M: `24.219999313354492`
- VIX6M: `24.889999389648438`
- VVIX: `106.25`
- SKEW: `140.9199981689453`
- term_structure_state: `normal`
- volatility_reversal_score: `0.5429`
- panic_release_score: `0.4854`
- tail_risk_score: `0.4657`
- option_stress_score: `0.5767`
- failed_bounce_options_risk: `0.5376`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-11 | 140.9199981689453 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-11 | 23.25 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-11 | 24.219999313354492 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-11 | 24.889999389648438 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-11 | 23.290000915527344 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-11 | 106.25 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
