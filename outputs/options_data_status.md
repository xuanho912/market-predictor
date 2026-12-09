# Options / Volatility Structure Status

Generated at: `2026-12-09T12:51:28.220535+00:00`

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

- VIX: `22.639999389648438`
- VIX9D: `23.3700008392334`
- VIX3M: `22.81999969482422`
- VIX6M: `23.690000534057617`
- VVIX: `100.77999877929688`
- SKEW: `145.27000427246094`
- term_structure_state: `normal`
- volatility_reversal_score: `0.5429`
- panic_release_score: `0.4854`
- tail_risk_score: `0.5213`
- option_stress_score: `0.5979`
- failed_bounce_options_risk: `0.6317`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-08 | 145.27000427246094 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-09 | 22.639999389648438 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-08 | 22.81999969482422 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-08 | 23.690000534057617 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-08 | 23.3700008392334 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-08 | 100.77999877929688 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
