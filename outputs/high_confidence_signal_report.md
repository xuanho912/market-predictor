# High Confidence Signal Report

Generated at: `2026-12-08T08:08:47.554109+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.3750`, avg `-0.0049`, median `-0.0087`, brier `0.4099`, calibration_gap `0.4142`
- 5d: hit_rate `0.3750`, avg `-0.0110`, median `-0.0192`, brier `0.4099`, calibration_gap `0.4142`
- 10d: hit_rate `0.1250`, avg `-0.0135`, median `-0.0149`, brier `0.5533`, calibration_gap `0.6642`
- 20d: hit_rate `0.7500`, avg `0.0279`, median `0.0308`, brier `0.1880`, calibration_gap `0.0392`
- 60d: hit_rate `1.0000`, avg `0.0689`, median `0.0727`, brier `0.0446`, calibration_gap `-0.2108`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0051`, median `-0.0084`, brier `0.4006`, calibration_gap `0.4045`
- 5d: hit_rate `0.3750`, avg `-0.0125`, median `-0.0215`, brier `0.4009`, calibration_gap `0.4045`
- 10d: hit_rate `0.2500`, avg `-0.0072`, median `-0.0109`, brier `0.4724`, calibration_gap `0.5295`
- 20d: hit_rate `0.7500`, avg `0.0299`, median `0.0330`, brier `0.1885`, calibration_gap `0.0295`
- 60d: hit_rate `0.8750`, avg `0.0631`, median `0.0686`, brier `0.1168`, calibration_gap `-0.0955`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `0.0043`, median `0.0031`, brier `0.2336`, calibration_gap `-0.0042`
- 5d: hit_rate `0.5000`, avg `0.0098`, median `-0.0009`, brier `0.2638`, calibration_gap `0.1208`
- 10d: hit_rate `0.3750`, avg `0.0057`, median `-0.0185`, brier `0.2956`, calibration_gap `0.2458`
- 20d: hit_rate `0.7500`, avg `0.0183`, median `0.0199`, brier `0.2066`, calibration_gap `-0.1292`
- 60d: hit_rate `0.6250`, avg `0.0445`, median `0.0748`, brier `0.2326`, calibration_gap `-0.0042`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
