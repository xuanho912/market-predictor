# Options / Volatility Structure Status

Generated at: `2026-12-02T10:57:05.506532+00:00`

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

- VIX: `19.719999313354492`
- VIX9D: `19.40999984741211`
- VIX3M: `20.780000686645508`
- VIX6M: `22.34000015258789`
- VVIX: `89.93000030517578`
- SKEW: `152.5800018310547`
- term_structure_state: `contango`
- volatility_reversal_score: `0.9829`
- panic_release_score: `0.8729`
- tail_risk_score: `0.4367`
- option_stress_score: `0.3433`
- failed_bounce_options_risk: `0.3262`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-01 | 152.5800018310547 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-02 | 19.719999313354492 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-01 | 20.780000686645508 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-01 | 22.34000015258789 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-01 | 19.40999984741211 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-01 | 89.93000030517578 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
