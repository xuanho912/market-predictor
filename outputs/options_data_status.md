# Options / Volatility Structure Status

Generated at: `2026-12-10T03:06:37.689763+00:00`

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

- VIX: `20.729999542236328`
- VIX9D: `21.690000534057617`
- VIX3M: `22.079999923706055`
- VIX6M: `23.18000030517578`
- VVIX: `99.33000183105469`
- SKEW: `137.02000427246094`
- term_structure_state: `contango`
- volatility_reversal_score: `0.5362`
- panic_release_score: `0.4437`
- tail_risk_score: `0.3185`
- option_stress_score: `0.4859`
- failed_bounce_options_risk: `0.4457`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-09 | 137.02000427246094 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-09 | 20.729999542236328 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-09 | 22.079999923706055 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-09 | 23.18000030517578 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-09 | 21.690000534057617 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-09 | 99.33000183105469 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
