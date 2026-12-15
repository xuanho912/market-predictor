# High Confidence Signal Report

Generated at: `2026-12-15T10:07:03.049041+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0085`, median `-0.0069`, brier `0.5045`, calibration_gap `0.5630`
- 5d: hit_rate `0.1250`, avg `-0.0115`, median `-0.0079`, brier `0.5839`, calibration_gap `0.6880`
- 10d: hit_rate `0.5000`, avg `0.0043`, median `0.0004`, brier `0.3462`, calibration_gap `0.3130`
- 20d: hit_rate `0.5000`, avg `-0.0003`, median `-0.0023`, brier `0.3498`, calibration_gap `0.3130`
- 60d: hit_rate `1.0000`, avg `0.0681`, median `0.0730`, brier `0.0350`, calibration_gap `-0.1870`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0036`, median `-0.0046`, brier `0.4206`, calibration_gap `0.4275`
- 5d: hit_rate `0.2500`, avg `-0.0092`, median `-0.0077`, brier `0.4966`, calibration_gap `0.5525`
- 10d: hit_rate `0.4375`, avg `0.0018`, median `-0.0016`, brier `0.3779`, calibration_gap `0.3650`
- 20d: hit_rate `0.7500`, avg `0.0098`, median `0.0064`, brier `0.1965`, calibration_gap `0.0525`
- 60d: hit_rate `0.9375`, avg `0.0601`, median `0.0705`, brier `0.0752`, calibration_gap `-0.1350`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `0.0037`, median `0.0035`, brier `0.2330`, calibration_gap `-0.0018`
- 5d: hit_rate `0.5625`, avg `0.0084`, median `0.0032`, brier `0.2525`, calibration_gap `0.0607`
- 10d: hit_rate `0.5000`, avg `-0.0102`, median `0.0008`, brier `0.2668`, calibration_gap `0.1232`
- 20d: hit_rate `0.3750`, avg `-0.0015`, median `-0.0055`, brier `0.3002`, calibration_gap `0.2482`
- 60d: hit_rate `1.0000`, avg `0.0884`, median `0.0841`, brier `0.1420`, calibration_gap `-0.3768`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
