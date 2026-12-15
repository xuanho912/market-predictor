# Options / Volatility Structure Status

Generated at: `2026-12-15T15:41:18.565694+00:00`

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

- VIX: `24.639999389648438`
- VIX9D: `24.940000534057617`
- VIX3M: `25.280000686645508`
- VIX6M: `25.739999771118164`
- VVIX: `104.11000061035156`
- SKEW: `143.61000061035156`
- term_structure_state: `normal`
- volatility_reversal_score: `0.6301`
- panic_release_score: `0.5693`
- tail_risk_score: `0.5178`
- option_stress_score: `0.5996`
- failed_bounce_options_risk: `0.593`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-14 | 143.61000061035156 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-15 | 24.639999389648438 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-15 | 25.280000686645508 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-15 | 25.739999771118164 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-15 | 24.940000534057617 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-15 | 104.11000061035156 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
