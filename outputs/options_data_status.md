# Options / Volatility Structure Status

Generated at: `2026-12-16T14:53:57.670536+00:00`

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

- VIX: `24.450000762939453`
- VIX9D: `24.229999542236328`
- VIX3M: `25.329999923706055`
- VIX6M: `25.860000610351562`
- VVIX: `105.87000274658203`
- SKEW: `135.6300048828125`
- term_structure_state: `normal`
- volatility_reversal_score: `0.5572`
- panic_release_score: `0.5131`
- tail_risk_score: `0.4027`
- option_stress_score: `0.5637`
- failed_bounce_options_risk: `0.5711`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-15 | 135.6300048828125 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-16 | 24.450000762939453 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-16 | 25.329999923706055 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-16 | 25.860000610351562 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-16 | 24.229999542236328 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-16 | 105.87000274658203 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
