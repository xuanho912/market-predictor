# High Confidence Signal Report

Generated at: `2026-12-15T16:43:01.431635+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0062`, median `-0.0045`, brier `0.5109`, calibration_gap `0.5659`
- 5d: hit_rate `0.1250`, avg `-0.0112`, median `-0.0077`, brier `0.5888`, calibration_gap `0.6909`
- 10d: hit_rate `0.5000`, avg `0.0053`, median `0.0005`, brier `0.3419`, calibration_gap `0.3159`
- 20d: hit_rate `0.7500`, avg `0.0058`, median `0.0074`, brier `0.2048`, calibration_gap `0.0659`
- 60d: hit_rate `1.0000`, avg `0.0658`, median `0.0619`, brier `0.0342`, calibration_gap `-0.1841`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0054`, median `-0.0045`, brier `0.4232`, calibration_gap `0.4302`
- 5d: hit_rate `0.2500`, avg `-0.0082`, median `-0.0077`, brier `0.4996`, calibration_gap `0.5552`
- 10d: hit_rate `0.2500`, avg `-0.0054`, median `-0.0037`, brier `0.4866`, calibration_gap `0.5552`
- 20d: hit_rate `0.6875`, avg `0.0067`, median `0.0049`, brier `0.2337`, calibration_gap `0.1177`
- 60d: hit_rate `1.0000`, avg `0.0630`, median `0.0619`, brier `0.0382`, calibration_gap `-0.1948`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0058`, median `0.0155`, brier `0.2280`, calibration_gap `-0.0896`
- 5d: hit_rate `0.6250`, avg `0.0186`, median `0.0242`, brier `0.2357`, calibration_gap `-0.0271`
- 10d: hit_rate `0.6250`, avg `0.0154`, median `0.0114`, brier `0.2352`, calibration_gap `-0.0271`
- 20d: hit_rate `0.3750`, avg `0.0067`, median `-0.0090`, brier `0.2865`, calibration_gap `0.2229`
- 60d: hit_rate `0.9375`, avg `0.0759`, median `0.0693`, brier `0.1731`, calibration_gap `-0.3396`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
