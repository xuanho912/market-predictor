# Options / Volatility Structure Status

Generated at: `2026-12-11T20:07:56.358359+00:00`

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

- VIX: `23.219999313354492`
- VIX9D: `23.200000762939453`
- VIX3M: `24.1200008392334`
- VIX6M: `24.690000534057617`
- VVIX: `106.76000213623047`
- SKEW: `140.11000061035156`
- term_structure_state: `normal`
- volatility_reversal_score: `0.5429`
- panic_release_score: `0.4854`
- tail_risk_score: `0.4542`
- option_stress_score: `0.573`
- failed_bounce_options_risk: `0.5322`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-10 | 140.11000061035156 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-11 | 23.219999313354492 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-11 | 24.1200008392334 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-11 | 24.690000534057617 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-11 | 23.200000762939453 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-11 | 106.76000213623047 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
