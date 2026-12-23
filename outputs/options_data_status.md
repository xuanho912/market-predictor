# Options / Volatility Structure Status

Generated at: `2026-12-23T03:09:09.077218+00:00`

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

- VIX: `17.350000381469727`
- VIX9D: `15.0`
- VIX3M: `20.1299991607666`
- VIX6M: `22.190000534057617`
- VVIX: `87.3499984741211`
- SKEW: `152.33999633789062`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.78`
- tail_risk_score: `0.3929`
- option_stress_score: `0.2417`
- failed_bounce_options_risk: `0.2615`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-22 | 152.33999633789062 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-22 | 17.350000381469727 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-22 | 20.1299991607666 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-22 | 22.190000534057617 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-22 | 15.0 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-22 | 87.3499984741211 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
