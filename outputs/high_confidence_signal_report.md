# High Confidence Signal Report

Generated at: `2026-12-31T08:01:17.274929+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.6250`, avg `0.0014`, median `0.0014`, brier `0.2568`, calibration_gap `0.1467`
- 5d: hit_rate `0.3750`, avg `-0.0051`, median `-0.0079`, brier `0.3934`, calibration_gap `0.3967`
- 10d: hit_rate `0.6250`, avg `0.0050`, median `0.0108`, brier `0.2571`, calibration_gap `0.1467`
- 20d: hit_rate `0.7500`, avg `0.0209`, median `0.0289`, brier `0.1882`, calibration_gap `0.0217`
- 60d: hit_rate `0.8750`, avg `0.0588`, median `0.0760`, brier `0.1210`, calibration_gap `-0.1033`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `-0.0011`, median `-0.0004`, brier `0.3158`, calibration_gap `0.2623`
- 5d: hit_rate `0.4375`, avg `-0.0066`, median `-0.0055`, brier `0.3524`, calibration_gap `0.3248`
- 10d: hit_rate `0.4375`, avg `-0.0019`, median `-0.0073`, brier `0.3499`, calibration_gap `0.3248`
- 20d: hit_rate `0.5625`, avg `0.0042`, median `0.0090`, brier `0.2804`, calibration_gap `0.1998`
- 60d: hit_rate `0.6875`, avg `0.0308`, median `0.0453`, brier `0.2138`, calibration_gap `0.0748`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.4167`, avg `-0.0040`, median `-0.0069`, brier `0.3213`, calibration_gap `0.2671`
- 5d: hit_rate `0.4500`, avg `-0.0044`, median `-0.0032`, brier `0.3096`, calibration_gap `0.2338`
- 10d: hit_rate `0.4833`, avg `-0.0010`, median `-0.0031`, brier `0.2959`, calibration_gap `0.2005`
- 20d: hit_rate `0.6667`, avg `0.0169`, median `0.0214`, brier `0.2309`, calibration_gap `0.0171`
- 60d: hit_rate `0.7000`, avg `0.0422`, median `0.0448`, brier `0.2206`, calibration_gap `-0.0162`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0040`, median `0.0064`, brier `0.2518`, calibration_gap `0.0734`
- 5d: hit_rate `0.5625`, avg `0.0048`, median `0.0092`, brier `0.2525`, calibration_gap `0.0734`
- 10d: hit_rate `0.6250`, avg `0.0087`, median `0.0143`, brier `0.2351`, calibration_gap `0.0109`
- 20d: hit_rate `0.8750`, avg `0.0497`, median `0.0404`, brier `0.1702`, calibration_gap `-0.2391`
- 60d: hit_rate `0.9375`, avg `0.1017`, median `0.0868`, brier `0.1494`, calibration_gap `-0.3016`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
