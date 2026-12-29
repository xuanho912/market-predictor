# Options / Volatility Structure Status

Generated at: `2026-12-29T11:42:53.750812+00:00`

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

- VIX: `16.040000915527344`
- VIX9D: `13.369999885559082`
- VIX3M: `18.25`
- VIX6M: `20.950000762939453`
- VVIX: `78.61000061035156`
- SKEW: `153.72999572753906`
- term_structure_state: `contango`
- volatility_reversal_score: `0.96`
- panic_release_score: `0.78`
- tail_risk_score: `0.3599`
- option_stress_score: `0.1658`
- failed_bounce_options_risk: `0.2132`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-28 | 153.72999572753906 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-29 | 16.040000915527344 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-28 | 18.25 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-28 | 20.950000762939453 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-28 | 13.369999885559082 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-28 | 78.61000061035156 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
