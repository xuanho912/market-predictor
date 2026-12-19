# Options / Volatility Structure Status

Generated at: `2026-12-19T06:18:30.161787+00:00`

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

- VIX: `17.389999389648438`
- VIX9D: `14.289999961853027`
- VIX3M: `20.290000915527344`
- VIX6M: `22.31999969482422`
- VVIX: `87.58000183105469`
- SKEW: `147.38999938964844`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.78`
- tail_risk_score: `0.3383`
- option_stress_score: `0.2304`
- failed_bounce_options_risk: `0.2444`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-18 | 147.38999938964844 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-18 | 17.389999389648438 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-18 | 20.290000915527344 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-18 | 22.31999969482422 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-18 | 14.289999961853027 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-18 | 87.58000183105469 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
