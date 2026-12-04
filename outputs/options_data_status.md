# Options / Volatility Structure Status

Generated at: `2026-12-04T11:20:57.845045+00:00`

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

- VIX: `20.489999771118164`
- VIX9D: `17.989999771118164`
- VIX3M: `20.309999465942383`
- VIX6M: `21.90999984741211`
- VVIX: `88.18000030517578`
- SKEW: `155.07000732421875`
- term_structure_state: `backwardation`
- volatility_reversal_score: `0.9267`
- panic_release_score: `0.7367`
- tail_risk_score: `0.5847`
- option_stress_score: `0.5481`
- failed_bounce_options_risk: `0.5998`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-03 | 155.07000732421875 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-04 | 20.489999771118164 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-03 | 20.309999465942383 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-03 | 21.90999984741211 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-03 | 17.989999771118164 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-03 | 88.18000030517578 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
