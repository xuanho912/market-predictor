# Options / Volatility Structure Status

Generated at: `2026-12-31T19:53:32.611845+00:00`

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

- VIX: `18.520000457763672`
- VIX9D: `16.739999771118164`
- VIX3M: `20.1200008392334`
- VIX6M: `22.030000686645508`
- VVIX: `88.6500015258789`
- SKEW: `149.13999938964844`
- term_structure_state: `contango`
- volatility_reversal_score: `0.5133`
- panic_release_score: `0.3008`
- tail_risk_score: `0.3729`
- option_stress_score: `0.4493`
- failed_bounce_options_risk: `0.4427`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-30 | 149.13999938964844 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-31 | 18.520000457763672 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-31 | 20.1200008392334 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-31 | 22.030000686645508 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-31 | 16.739999771118164 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-31 | 88.6500015258789 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
