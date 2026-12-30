# Options / Volatility Structure Status

Generated at: `2026-12-30T03:28:45.974209+00:00`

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

- VIX: `15.550000190734863`
- VIX9D: `13.079999923706055`
- VIX3M: `18.450000762939453`
- VIX6M: `20.959999084472656`
- VVIX: `81.0`
- SKEW: `149.9499969482422`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.78`
- tail_risk_score: `0.316`
- option_stress_score: `0.1272`
- failed_bounce_options_risk: `0.1831`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-29 | 149.9499969482422 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-29 | 15.550000190734863 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-29 | 18.450000762939453 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-29 | 20.959999084472656 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-29 | 13.079999923706055 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-29 | 81.0 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
