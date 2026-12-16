# Options / Volatility Structure Status

Generated at: `2026-12-16T21:06:58.374542+00:00`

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

- VIX: `23.530000686645508`
- VIX9D: `22.959999084472656`
- VIX3M: `24.350000381469727`
- VIX6M: `25.0`
- VVIX: `99.83000183105469`
- SKEW: `135.6300048828125`
- term_structure_state: `normal`
- volatility_reversal_score: `0.6459`
- panic_release_score: `0.5497`
- tail_risk_score: `0.3499`
- option_stress_score: `0.5353`
- failed_bounce_options_risk: `0.5219`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-15 | 135.6300048828125 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-16 | 23.530000686645508 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-16 | 24.350000381469727 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-16 | 25.0 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-16 | 22.959999084472656 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-16 | 99.83000183105469 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
