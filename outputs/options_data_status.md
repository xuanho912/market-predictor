# Options / Volatility Structure Status

Generated at: `2026-12-15T23:51:20.250262+00:00`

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
- VIX9D: `26.040000915527344`
- VIX3M: `25.829999923706055`
- VIX6M: `26.100000381469727`
- VVIX: `105.81999969482422`
- SKEW: `135.6300048828125`
- term_structure_state: `normal`
- volatility_reversal_score: `0.556`
- panic_release_score: `0.5337`
- tail_risk_score: `0.4075`
- option_stress_score: `0.5774`
- failed_bounce_options_risk: `0.5798`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-15 | 135.6300048828125 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-15 | 25.399999618530273 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-15 | 25.829999923706055 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-15 | 26.100000381469727 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-15 | 26.040000915527344 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-15 | 105.81999969482422 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
