# High Confidence Signal Report

Generated at: `2026-12-09T17:23:36.058306+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0092`, median `-0.0101`, brier `0.4377`, calibration_gap `0.4977`
- 5d: hit_rate `0.2500`, avg `-0.0175`, median `-0.0218`, brier `0.4377`, calibration_gap `0.4977`
- 10d: hit_rate `0.2500`, avg `-0.0088`, median `-0.0060`, brier `0.4352`, calibration_gap `0.4977`
- 20d: hit_rate `0.3750`, avg `0.0043`, median `-0.0094`, brier `0.3750`, calibration_gap `0.3727`
- 60d: hit_rate `0.3750`, avg `0.0123`, median `-0.0352`, brier `0.3750`, calibration_gap `0.3727`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.2500`, avg `-0.0107`, median `-0.0101`, brier `0.4305`, calibration_gap `0.4919`
- 5d: hit_rate `0.3125`, avg `-0.0121`, median `-0.0108`, brier `0.4010`, calibration_gap `0.4294`
- 10d: hit_rate `0.4375`, avg `0.0001`, median `-0.0038`, brier `0.3412`, calibration_gap `0.3044`
- 20d: hit_rate `0.4375`, avg `0.0073`, median `-0.0039`, brier `0.3402`, calibration_gap `0.3044`
- 60d: hit_rate `0.5000`, avg `0.0253`, median `0.0237`, brier `0.3111`, calibration_gap `0.2419`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `0.0086`, median `0.0120`, brier `0.2364`, calibration_gap `-0.0309`
- 5d: hit_rate `0.8125`, avg `0.0177`, median `0.0145`, brier `0.1997`, calibration_gap `-0.2184`
- 10d: hit_rate `0.5625`, avg `0.0053`, median `0.0098`, brier `0.2478`, calibration_gap `0.0316`
- 20d: hit_rate `0.3750`, avg `-0.0126`, median `-0.0148`, brier `0.2797`, calibration_gap `0.2191`
- 60d: hit_rate `0.5000`, avg `0.0114`, median `-0.0022`, brier `0.2597`, calibration_gap `0.0941`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
