# High Confidence Signal Report

Generated at: `2026-12-04T04:49:59.916554+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.0000`, avg `-0.0140`, median `-0.0101`, brier `0.6356`, calibration_gap `0.7971`
- 5d: hit_rate `0.1250`, avg `-0.0176`, median `-0.0200`, brier `0.5629`, calibration_gap `0.6721`
- 10d: hit_rate `0.2500`, avg `-0.0132`, median `-0.0105`, brier `0.4856`, calibration_gap `0.5471`
- 20d: hit_rate `0.3750`, avg `0.0062`, median `-0.0070`, brier `0.4194`, calibration_gap `0.4221`
- 60d: hit_rate `0.3750`, avg `0.0106`, median `-0.0325`, brier `0.4194`, calibration_gap `0.4221`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1250`, avg `-0.0136`, median `-0.0115`, brier `0.5477`, calibration_gap `0.6603`
- 5d: hit_rate `0.1875`, avg `-0.0181`, median `-0.0215`, brier `0.5113`, calibration_gap `0.5978`
- 10d: hit_rate `0.1250`, avg `-0.0142`, median `-0.0141`, brier `0.5419`, calibration_gap `0.6603`
- 20d: hit_rate `0.3750`, avg `0.0022`, median `-0.0051`, brier `0.4069`, calibration_gap `0.4103`
- 60d: hit_rate `0.5000`, avg `0.0095`, median `-0.0096`, brier `0.3377`, calibration_gap `0.2853`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.4500`, avg `0.0024`, median `-0.0014`, brier `0.2900`, calibration_gap `0.1950`
- 5d: hit_rate `0.4500`, avg `0.0022`, median `-0.0042`, brier `0.2895`, calibration_gap `0.1950`
- 10d: hit_rate `0.5500`, avg `0.0098`, median `0.0011`, brier `0.2609`, calibration_gap `0.0950`
- 20d: hit_rate `0.6000`, avg `0.0323`, median `0.0401`, brier `0.2452`, calibration_gap `0.0450`
- 60d: hit_rate `0.5500`, avg `0.0105`, median `0.0331`, brier `0.2622`, calibration_gap `0.0950`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0117`, median `0.0280`, brier `0.2506`, calibration_gap `0.0592`
- 5d: hit_rate `0.6875`, avg `0.0202`, median `0.0339`, brier `0.2221`, calibration_gap `-0.0658`
- 10d: hit_rate `0.6250`, avg `0.0291`, median `0.0358`, brier `0.2349`, calibration_gap `-0.0033`
- 20d: hit_rate `0.6250`, avg `0.0498`, median `0.0529`, brier `0.2322`, calibration_gap `-0.0033`
- 60d: hit_rate `0.7500`, avg `0.0614`, median `0.0759`, brier `0.2039`, calibration_gap `-0.1283`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
