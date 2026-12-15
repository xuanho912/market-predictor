# High Confidence Signal Report

Generated at: `2026-12-15T20:23:20.682412+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.3750`, avg `-0.0042`, median `-0.0027`, brier `0.4352`, calibration_gap `0.4414`
- 5d: hit_rate `0.1250`, avg `-0.0085`, median `-0.0070`, brier `0.5889`, calibration_gap `0.6914`
- 10d: hit_rate `0.5000`, avg `0.0053`, median `0.0005`, brier `0.3420`, calibration_gap `0.3164`
- 20d: hit_rate `0.7500`, avg `0.0054`, median `0.0074`, brier `0.2049`, calibration_gap `0.0664`
- 60d: hit_rate `1.0000`, avg `0.0676`, median `0.0674`, brier `0.0340`, calibration_gap `-0.1836`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0068`, median `-0.0045`, brier `0.4234`, calibration_gap `0.4314`
- 5d: hit_rate `0.2500`, avg `-0.0094`, median `-0.0077`, brier `0.5002`, calibration_gap `0.5564`
- 10d: hit_rate `0.3125`, avg `-0.0050`, median `-0.0020`, brier `0.4512`, calibration_gap `0.4939`
- 20d: hit_rate `0.7500`, avg `0.0077`, median `0.0073`, brier `0.1973`, calibration_gap `0.0564`
- 60d: hit_rate `0.9375`, avg `0.0529`, median `0.0611`, brier `0.0746`, calibration_gap `-0.1311`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0059`, median `0.0104`, brier `0.2281`, calibration_gap `-0.0843`
- 5d: hit_rate `0.6875`, avg `0.0197`, median `0.0242`, brier `0.2258`, calibration_gap `-0.0843`
- 10d: hit_rate `0.6875`, avg `0.0202`, median `0.0396`, brier `0.2243`, calibration_gap `-0.0843`
- 20d: hit_rate `0.5000`, avg `0.0195`, median `0.0017`, brier `0.2656`, calibration_gap `0.1032`
- 60d: hit_rate `0.9375`, avg `0.0874`, median `0.0918`, brier `0.1688`, calibration_gap `-0.3343`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
