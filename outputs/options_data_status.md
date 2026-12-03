# Options / Volatility Structure Status

Generated at: `2026-12-03T03:09:07.498222+00:00`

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

- VIX: `18.3799991607666`
- VIX9D: `17.760000228881836`
- VIX3M: `20.25`
- VIX6M: `21.8799991607666`
- VVIX: `86.94999694824219`
- SKEW: `152.8000030517578`
- term_structure_state: `contango`
- volatility_reversal_score: `0.9657`
- panic_release_score: `0.7657`
- tail_risk_score: `0.3882`
- option_stress_score: `0.2938`
- failed_bounce_options_risk: `0.2892`

## Sources

| symbol | status | latest_date | latest_value | source | real_data | stale |
|---|---|---|---:|---|---:|---:|
| ^SKEW | available | 2026-12-02 | 152.8000030517578 | yahoo-chart | True | False |
| ^VIX | available | 2026-12-02 | 18.3799991607666 | yahoo-chart | True | False |
| ^VIX3M | available | 2026-12-02 | 20.25 | yahoo-chart | True | False |
| ^VIX6M | available | 2026-12-02 | 21.8799991607666 | yahoo-chart | True | False |
| ^VIX9D | available | 2026-12-02 | 17.760000228881836 | yahoo-chart | True | False |
| ^VVIX | available | 2026-12-02 | 86.94999694824219 | yahoo-chart | True | False |

## Guardrails

- If only VIX term data is available, options coverage is partial, not full.
- Missing put/call and gamma are explicit missing evidence; they are not inferred.
- Options structure can change path weights and risk, but it does not change Alpha v1.
