# High Confidence Signal Report

Generated at: `2026-12-16T06:17:04.045701+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.5000`, avg `-0.0071`, median `-0.0077`, brier `0.2868`, calibration_gap `0.1900`
- 5d: hit_rate `0.3750`, avg `-0.0073`, median `-0.0075`, brier `0.3348`, calibration_gap `0.3150`
- 10d: hit_rate `0.3750`, avg `-0.0163`, median `-0.0169`, brier `0.3359`, calibration_gap `0.3150`
- 20d: hit_rate `0.1250`, avg `-0.0408`, median `-0.0316`, brier `0.4284`, calibration_gap `0.5650`
- 60d: hit_rate `0.8750`, avg `0.0399`, median `0.0346`, brier `0.1441`, calibration_gap `-0.1850`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `-0.0014`, median `0.0023`, brier `0.2857`, calibration_gap `0.1811`
- 5d: hit_rate `0.3750`, avg `-0.0048`, median `-0.0140`, brier `0.3303`, calibration_gap `0.3061`
- 10d: hit_rate `0.3125`, avg `-0.0132`, median `-0.0244`, brier `0.3521`, calibration_gap `0.3686`
- 20d: hit_rate `0.2500`, avg `-0.0229`, median `-0.0291`, brier `0.3778`, calibration_gap `0.4311`
- 60d: hit_rate `0.8125`, avg `0.0420`, median `0.0346`, brier `0.1694`, calibration_gap `-0.1314`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0087`, median `0.0133`, brier `0.2507`, calibration_gap `-0.1914`
- 5d: hit_rate `0.7500`, avg `0.0138`, median `0.0172`, brier `0.2517`, calibration_gap `-0.2539`
- 10d: hit_rate `0.5625`, avg `0.0197`, median `0.0195`, brier `0.2550`, calibration_gap `-0.0664`
- 20d: hit_rate `0.4375`, avg `0.0014`, median `-0.0286`, brier `0.2530`, calibration_gap `0.0586`
- 60d: hit_rate `1.0000`, avg `0.1091`, median `0.1139`, brier `0.2540`, calibration_gap `-0.5039`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
