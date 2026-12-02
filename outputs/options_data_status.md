# Options / Volatility Structure Status

Generated at: `2026-12-02T17:02:44.189894+00:00`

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

- VIX: `18.790000915527344`
- VIX9D: `18.350000381469727`
- VIX3M: `20.6299991607666`
- VIX6M: `22.25`
- VVIX: `89.69999694824219`
- SKEW: `152.5800018310547`
- term_structure_state: `contango`
- volatility_reversal_score: `0.9729`
- panic_release_score: `0.8104`
- tail_risk_score: `0.4306`
- option_stress_score: `0.3211`
- failed_bounce_options_risk: `0.3127`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-01 | 152.5800018310547 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-02 | 18.790000915527344 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-02 | 20.6299991607666 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-02 | 22.25 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-02 | 18.350000381469727 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-02 | 89.69999694824219 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
