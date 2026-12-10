# Options / Volatility Structure Status

Generated at: `2026-12-10T18:57:48.226302+00:00`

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

- VIX: `26.420000076293945`
- VIX9D: `28.719999313354492`
- VIX3M: `26.079999923706055`
- VIX6M: `25.989999771118164`
- VVIX: `119.2300033569336`
- SKEW: `137.02000427246094`
- term_structure_state: `stress`
- volatility_reversal_score: `0.1933`
- panic_release_score: `0.3908`
- tail_risk_score: `0.6607`
- option_stress_score: `0.833`
- failed_bounce_options_risk: `1.0`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-09 | 137.02000427246094 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-10 | 26.420000076293945 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-10 | 26.079999923706055 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-10 | 25.989999771118164 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-10 | 28.719999313354492 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-10 | 119.2300033569336 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
