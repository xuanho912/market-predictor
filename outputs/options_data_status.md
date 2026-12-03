# Options / Volatility Structure Status

Generated at: `2026-12-03T21:10:44.210218+00:00`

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

- VIX: `18.6200008392334`
- VIX9D: `18.190000534057617`
- VIX3M: `20.5`
- VIX6M: `22.06999969482422`
- VVIX: `89.4800033569336`
- SKEW: `152.8000030517578`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.7836`
- tail_risk_score: `0.4319`
- option_stress_score: `0.3127`
- failed_bounce_options_risk: `0.3084`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-02 | 152.8000030517578 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-03 | 18.6200008392334 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-03 | 20.5 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-03 | 22.06999969482422 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-03 | 18.190000534057617 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-03 | 89.4800033569336 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
