# Options / Volatility Structure Status

Generated at: `2026-12-31T11:36:49.768735+00:00`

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

- VIX: `17.639999389648438`
- VIX9D: `14.800000190734863`
- VIX3M: `19.1200008392334`
- VIX6M: `21.3799991607666`
- VVIX: `85.18000030517578`
- SKEW: `149.13999938964844`
- term_structure_state: `contango`
- volatility_reversal_score: `0.5745`
- panic_release_score: `0.3762`
- tail_risk_score: `0.3156`
- option_stress_score: `0.3903`
- failed_bounce_options_risk: `0.3768`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-30 | 149.13999938964844 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-31 | 17.639999389648438 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-30 | 19.1200008392334 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-30 | 21.3799991607666 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-30 | 14.800000190734863 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-30 | 85.18000030517578 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
