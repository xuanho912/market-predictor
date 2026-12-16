# Options / Volatility Structure Status

Generated at: `2026-12-16T06:10:14.571475+00:00`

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

- VIX: `25.399999618530273`
- VIX9D: `25.270000457763672`
- VIX3M: `25.059999465942383`
- VIX6M: `25.540000915527344`
- VVIX: `105.08999633789062`
- SKEW: `143.61000061035156`
- term_structure_state: `backwardation`
- volatility_reversal_score: `0.196`
- panic_release_score: `0.3737`
- tail_risk_score: `0.6356`
- option_stress_score: `0.7565`
- failed_bounce_options_risk: `0.815`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-14 | 143.61000061035156 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-15 | 25.399999618530273 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-14 | 25.059999465942383 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-14 | 25.540000915527344 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-14 | 25.270000457763672 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-14 | 105.08999633789062 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
