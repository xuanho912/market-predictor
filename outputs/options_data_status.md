# Options / Volatility Structure Status

Generated at: `2027-01-01T01:32:43.303932+00:00`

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

- VIX: `17.690000534057617`
- VIX9D: `15.279999732971191`
- VIX3M: `19.799999237060547`
- VIX6M: `21.93000030517578`
- VVIX: `88.19000244140625`
- SKEW: `148.1999969482422`
- term_structure_state: `contango`
- volatility_reversal_score: `0.5709`
- panic_release_score: `0.3731`
- tail_risk_score: `0.3554`
- option_stress_score: `0.4064`
- failed_bounce_options_risk: `0.3948`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-31 | 148.1999969482422 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-31 | 17.690000534057617 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-31 | 19.799999237060547 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-31 | 21.93000030517578 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-31 | 15.279999732971191 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-31 | 88.19000244140625 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
