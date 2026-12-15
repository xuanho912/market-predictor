# High Confidence Signal Report

Generated at: `2026-12-15T15:04:36.187036+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0062`, median `-0.0045`, brier `0.5162`, calibration_gap `0.5697`
- 5d: hit_rate `0.1250`, avg `-0.0112`, median `-0.0077`, brier `0.5945`, calibration_gap `0.6947`
- 10d: hit_rate `0.5000`, avg `0.0053`, median `0.0005`, brier `0.3444`, calibration_gap `0.3197`
- 20d: hit_rate `0.7500`, avg `0.0058`, median `0.0074`, brier `0.2041`, calibration_gap `0.0697`
- 60d: hit_rate `1.0000`, avg `0.0658`, median `0.0619`, brier `0.0327`, calibration_gap `-0.1803`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3125`, avg `-0.0078`, median `-0.0047`, brier `0.4637`, calibration_gap `0.4962`
- 5d: hit_rate `0.1875`, avg `-0.0117`, median `-0.0083`, brier `0.5404`, calibration_gap `0.6212`
- 10d: hit_rate `0.3125`, avg `-0.0040`, median `-0.0020`, brier `0.4543`, calibration_gap `0.4962`
- 20d: hit_rate `0.6875`, avg `0.0053`, median `0.0049`, brier `0.2348`, calibration_gap `0.1212`
- 60d: hit_rate `0.9375`, avg `0.0532`, median `0.0611`, brier `0.0729`, calibration_gap `-0.1288`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0058`, median `0.0155`, brier `0.2300`, calibration_gap `-0.0905`
- 5d: hit_rate `0.6250`, avg `0.0186`, median `0.0242`, brier `0.2377`, calibration_gap `-0.0280`
- 10d: hit_rate `0.6250`, avg `0.0154`, median `0.0114`, brier `0.2386`, calibration_gap `-0.0280`
- 20d: hit_rate `0.3750`, avg `0.0067`, median `-0.0090`, brier `0.2885`, calibration_gap `0.2220`
- 60d: hit_rate `0.9375`, avg `0.0759`, median `0.0693`, brier `0.1737`, calibration_gap `-0.3405`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
