# Options / Volatility Structure Status

Generated at: `2026-12-05T02:34:00.945724+00:00`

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

- VIX: `21.670000076293945`
- VIX9D: `22.549999237060547`
- VIX3M: `22.540000915527344`
- VIX6M: `23.479999542236328`
- VVIX: `101.44000244140625`
- SKEW: `152.22999572753906`
- term_structure_state: `normal`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.9264`
- tail_risk_score: `0.6468`
- option_stress_score: `0.4686`
- failed_bounce_options_risk: `0.4801`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-04 | 152.22999572753906 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-04 | 21.670000076293945 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-04 | 22.540000915527344 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-04 | 23.479999542236328 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-04 | 22.549999237060547 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-04 | 101.44000244140625 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
