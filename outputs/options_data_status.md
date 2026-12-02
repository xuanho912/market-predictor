# Options / Volatility Structure Status

Generated at: `2026-12-02T16:17:40.586020+00:00`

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

- VIX: `18.899999618530273`
- VIX9D: `18.649999618530273`
- VIX3M: `20.670000076293945`
- VIX6M: `22.299999237060547`
- VVIX: `89.72000122070312`
- SKEW: `152.5800018310547`
- term_structure_state: `contango`
- volatility_reversal_score: `0.9743`
- panic_release_score: `0.8193`
- tail_risk_score: `0.4321`
- option_stress_score: `0.3245`
- failed_bounce_options_risk: `0.3149`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-01 | 152.5800018310547 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-02 | 18.899999618530273 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-02 | 20.670000076293945 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-02 | 22.299999237060547 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-02 | 18.649999618530273 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-02 | 89.72000122070312 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
