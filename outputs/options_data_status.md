# Options / Volatility Structure Status

Generated at: `2026-12-09T17:23:27.711887+00:00`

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

- VIX: `21.709999084472656`
- VIX9D: `23.739999771118164`
- VIX3M: `22.690000534057617`
- VIX6M: `23.6200008392334`
- VVIX: `103.51000213623047`
- SKEW: `145.27000427246094`
- term_structure_state: `normal`
- volatility_reversal_score: `0.5405`
- panic_release_score: `0.4705`
- tail_risk_score: `0.5628`
- option_stress_score: `0.6139`
- failed_bounce_options_risk: `0.6336`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-08 | 145.27000427246094 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-09 | 21.709999084472656 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-09 | 22.690000534057617 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-09 | 23.6200008392334 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-09 | 23.739999771118164 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-09 | 103.51000213623047 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
