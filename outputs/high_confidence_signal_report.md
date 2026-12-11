# High Confidence Signal Report

Generated at: `2026-12-11T16:29:29.391112+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0030`, median `-0.0046`, brier `0.3946`, calibration_gap `0.4518`
- 5d: hit_rate `0.0000`, avg `-0.0185`, median `-0.0177`, brier `0.4925`, calibration_gap `0.7018`
- 10d: hit_rate `0.5000`, avg `0.0014`, median `0.0004`, brier `0.2899`, calibration_gap `0.2018`
- 20d: hit_rate `0.7500`, avg `0.0068`, median `0.0055`, brier `0.1944`, calibration_gap `-0.0482`
- 60d: hit_rate `1.0000`, avg `0.0737`, median `0.0730`, brier `0.0890`, calibration_gap `-0.2982`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0006`, median `-0.0026`, brier `0.3178`, calibration_gap `0.2570`
- 5d: hit_rate `0.2500`, avg `-0.0056`, median `-0.0071`, brier `0.3909`, calibration_gap `0.4445`
- 10d: hit_rate `0.5625`, avg `0.0052`, median `0.0034`, brier `0.2638`, calibration_gap `0.1320`
- 20d: hit_rate `0.6875`, avg `0.0155`, median `0.0079`, brier `0.2178`, calibration_gap `0.0070`
- 60d: hit_rate `1.0000`, avg `0.0740`, median `0.0730`, brier `0.0934`, calibration_gap `-0.3055`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `0.0016`, median `0.0012`, brier `0.2534`, calibration_gap `0.0664`
- 5d: hit_rate `0.8125`, avg `0.0100`, median `0.0049`, brier `0.2130`, calibration_gap `-0.2461`
- 10d: hit_rate `0.5625`, avg `0.0015`, median `0.0040`, brier `0.2465`, calibration_gap `0.0039`
- 20d: hit_rate `0.4375`, avg `-0.0126`, median `-0.0072`, brier `0.2622`, calibration_gap `0.1289`
- 60d: hit_rate `0.6875`, avg `0.0401`, median `0.0378`, brier `0.2291`, calibration_gap `-0.1211`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
