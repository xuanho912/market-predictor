# Options / Volatility Structure Status

Generated at: `2026-12-11T16:29:15.667359+00:00`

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

- VIX: `23.8700008392334`
- VIX9D: `24.75`
- VIX3M: `24.440000534057617`
- VIX6M: `24.829999923706055`
- VVIX: `109.0199966430664`
- SKEW: `140.11000061035156`
- term_structure_state: `normal`
- volatility_reversal_score: `0.5457`
- panic_release_score: `0.5032`
- tail_risk_score: `0.4789`
- option_stress_score: `0.592`
- failed_bounce_options_risk: `0.5694`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-10 | 140.11000061035156 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-11 | 23.8700008392334 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-11 | 24.440000534057617 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-11 | 24.829999923706055 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-11 | 24.75 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-11 | 109.0199966430664 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
