# Options / Volatility Structure Status

Generated at: `2026-12-04T20:54:19.795323+00:00`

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

- VIX: `21.809999465942383`
- VIX9D: `22.690000534057617`
- VIX3M: `22.329999923706055`
- VIX6M: `23.309999465942383`
- VVIX: `100.18000030517578`
- SKEW: `155.07000732421875`
- term_structure_state: `normal`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.9294`
- tail_risk_score: `0.6566`
- option_stress_score: `0.4725`
- failed_bounce_options_risk: `0.4842`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-03 | 155.07000732421875 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-04 | 21.809999465942383 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-04 | 22.329999923706055 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-04 | 23.309999465942383 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-04 | 22.690000534057617 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-04 | 100.18000030517578 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
