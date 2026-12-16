# High Confidence Signal Report

Generated at: `2026-12-16T09:49:54.807411+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.6250`, avg `0.0009`, median `0.0069`, brier `0.2459`, calibration_gap `0.0768`
- 5d: hit_rate `0.5000`, avg `-0.0049`, median `-0.0057`, brier `0.2938`, calibration_gap `0.2018`
- 10d: hit_rate `0.2500`, avg `-0.0258`, median `-0.0339`, brier `0.3938`, calibration_gap `0.4518`
- 20d: hit_rate `0.1250`, avg `-0.0335`, median `-0.0308`, brier `0.4395`, calibration_gap `0.5768`
- 60d: hit_rate `0.8750`, avg `0.0440`, median `0.0489`, brier `0.1370`, calibration_gap `-0.1732`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0048`, median `-0.0030`, brier `0.3118`, calibration_gap `0.2547`
- 5d: hit_rate `0.3750`, avg `-0.0070`, median `-0.0146`, brier `0.3358`, calibration_gap `0.3172`
- 10d: hit_rate `0.3125`, avg `-0.0189`, median `-0.0288`, brier `0.3626`, calibration_gap `0.3797`
- 20d: hit_rate `0.1250`, avg `-0.0331`, median `-0.0308`, brier `0.4304`, calibration_gap `0.5672`
- 60d: hit_rate `0.8125`, avg `0.0347`, median `0.0339`, brier `0.1648`, calibration_gap `-0.1203`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.7500`, avg `0.0150`, median `0.0168`, brier `0.2482`, calibration_gap `-0.2423`
- 5d: hit_rate `0.8125`, avg `0.0237`, median `0.0361`, brier `0.2467`, calibration_gap `-0.3048`
- 10d: hit_rate `0.6875`, avg `0.0348`, median `0.0584`, brier `0.2518`, calibration_gap `-0.1798`
- 20d: hit_rate `0.5625`, avg `0.0151`, median `0.0052`, brier `0.2535`, calibration_gap `-0.0548`
- 60d: hit_rate `1.0000`, avg `0.1140`, median `0.1187`, brier `0.2425`, calibration_gap `-0.4923`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
