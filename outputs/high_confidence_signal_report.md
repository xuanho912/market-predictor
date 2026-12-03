# High Confidence Signal Report

Generated at: `2026-12-03T15:06:17.261427+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.0000`, avg `-0.0121`, median `-0.0101`, brier `0.6601`, calibration_gap `0.8123`
- 5d: hit_rate `0.1250`, avg `-0.0194`, median `-0.0200`, brier `0.5864`, calibration_gap `0.6873`
- 10d: hit_rate `0.2500`, avg `-0.0101`, median `-0.0082`, brier `0.5023`, calibration_gap `0.5623`
- 20d: hit_rate `0.2500`, avg `-0.0019`, median `-0.0124`, brier `0.5044`, calibration_gap `0.5623`
- 60d: hit_rate `0.2500`, avg `-0.0058`, median `-0.0362`, brier `0.5044`, calibration_gap `0.5623`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1250`, avg `-0.0122`, median `-0.0101`, brier `0.5668`, calibration_gap `0.6735`
- 5d: hit_rate `0.1875`, avg `-0.0175`, median `-0.0215`, brier `0.5299`, calibration_gap `0.6110`
- 10d: hit_rate `0.1250`, avg `-0.0150`, median `-0.0141`, brier `0.5591`, calibration_gap `0.6735`
- 20d: hit_rate `0.3750`, avg `0.0025`, median `-0.0051`, brier `0.4177`, calibration_gap `0.4235`
- 60d: hit_rate `0.5000`, avg `0.0124`, median `-0.0096`, brier `0.3465`, calibration_gap `0.2985`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.5500`, avg `0.0057`, median `0.0020`, brier `0.2596`, calibration_gap `0.0943`
- 5d: hit_rate `0.5000`, avg `0.0036`, median `-0.0015`, brier `0.2725`, calibration_gap `0.1443`
- 10d: hit_rate `0.5000`, avg `0.0067`, median `-0.0063`, brier `0.2704`, calibration_gap `0.1443`
- 20d: hit_rate `0.5500`, avg `0.0226`, median `0.0072`, brier `0.2578`, calibration_gap `0.0943`
- 60d: hit_rate `0.4500`, avg `-0.0028`, median `-0.0251`, brier `0.2879`, calibration_gap `0.1943`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0074`, median `0.0041`, brier `0.2511`, calibration_gap `0.0624`
- 5d: hit_rate `0.6250`, avg `0.0116`, median `0.0120`, brier `0.2377`, calibration_gap `-0.0001`
- 10d: hit_rate `0.5000`, avg `0.0123`, median `-0.0051`, brier `0.2695`, calibration_gap `0.1249`
- 20d: hit_rate `0.4375`, avg `0.0334`, median `-0.0095`, brier `0.2814`, calibration_gap `0.1874`
- 60d: hit_rate `0.5625`, avg `0.0262`, median `0.0360`, brier `0.2510`, calibration_gap `0.0624`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
