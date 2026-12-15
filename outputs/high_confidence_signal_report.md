# High Confidence Signal Report

Generated at: `2026-12-15T16:19:21.700817+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.3750`, avg `-0.0045`, median `-0.0027`, brier `0.4293`, calibration_gap `0.4344`
- 5d: hit_rate `0.2500`, avg `-0.0054`, median `-0.0070`, brier `0.5059`, calibration_gap `0.5594`
- 10d: hit_rate `0.3750`, avg `-0.0008`, median `-0.0016`, brier `0.4145`, calibration_gap `0.4344`
- 20d: hit_rate `0.6250`, avg `0.0058`, median `0.0153`, brier `0.2772`, calibration_gap `0.1844`
- 60d: hit_rate `1.0000`, avg `0.0701`, median `0.0703`, brier `0.0365`, calibration_gap `-0.1906`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0036`, median `-0.0026`, brier `0.3827`, calibration_gap `0.3639`
- 5d: hit_rate `0.3125`, avg `-0.0027`, median `-0.0070`, brier `0.4579`, calibration_gap `0.4889`
- 10d: hit_rate `0.3750`, avg `0.0006`, median `-0.0017`, brier `0.4114`, calibration_gap `0.4264`
- 20d: hit_rate `0.6875`, avg `0.0120`, median `0.0074`, brier `0.2332`, calibration_gap `0.1139`
- 60d: hit_rate `0.9375`, avg `0.0626`, median `0.0649`, brier `0.0763`, calibration_gap `-0.1361`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0076`, median `0.0119`, brier `0.2247`, calibration_gap `-0.0883`
- 5d: hit_rate `0.6875`, avg `0.0150`, median `0.0181`, brier `0.2223`, calibration_gap `-0.0883`
- 10d: hit_rate `0.7500`, avg `0.0236`, median `0.0397`, brier `0.2091`, calibration_gap `-0.1508`
- 20d: hit_rate `0.4375`, avg `0.0166`, median `-0.0089`, brier `0.2777`, calibration_gap `0.1617`
- 60d: hit_rate `0.8125`, avg `0.0763`, median `0.1006`, brier `0.1939`, calibration_gap `-0.2133`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
