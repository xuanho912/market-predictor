# Options / Volatility Structure Status

Generated at: `2026-12-03T21:53:39.033746+00:00`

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

- VIX: `18.459999084472656`
- VIX9D: `17.989999771118164`
- VIX3M: `20.309999465942383`
- VIX6M: `21.90999984741211`
- VVIX: `88.18000030517578`
- SKEW: `152.8000030517578`
- term_structure_state: `contango`
- volatility_reversal_score: `1.0`
- panic_release_score: `0.7806`
- tail_risk_score: `0.4093`
- option_stress_score: `0.305`
- failed_bounce_options_risk: `0.2996`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-02 | 152.8000030517578 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-03 | 18.459999084472656 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-03 | 20.309999465942383 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-03 | 21.90999984741211 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-03 | 17.989999771118164 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-03 | 88.18000030517578 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
