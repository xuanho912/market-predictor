# High Confidence Signal Report

Generated at: `2026-12-02T18:10:33.203529+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0112`, median `-0.0097`, brier `0.5568`, calibration_gap `0.6668`
- 5d: hit_rate `0.2500`, avg `-0.0145`, median `-0.0189`, brier `0.4840`, calibration_gap `0.5418`
- 10d: hit_rate `0.1250`, avg `-0.0127`, median `-0.0110`, brier `0.5544`, calibration_gap `0.6668`
- 20d: hit_rate `0.3750`, avg `0.0072`, median `-0.0017`, brier `0.4102`, calibration_gap `0.4168`
- 60d: hit_rate `0.5000`, avg `0.0160`, median `-0.0020`, brier `0.3399`, calibration_gap `0.2918`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1250`, avg `-0.0127`, median `-0.0115`, brier `0.5400`, calibration_gap `0.6554`
- 5d: hit_rate `0.3125`, avg `-0.0152`, median `-0.0192`, brier `0.4380`, calibration_gap `0.4679`
- 10d: hit_rate `0.1250`, avg `-0.0138`, median `-0.0124`, brier `0.5398`, calibration_gap `0.6554`
- 20d: hit_rate `0.4375`, avg `0.0038`, median `-0.0017`, brier `0.3658`, calibration_gap `0.3429`
- 60d: hit_rate `0.5000`, avg `0.0044`, median `-0.0096`, brier `0.3296`, calibration_gap `0.2804`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0095`, median `0.0209`, brier `0.2530`, calibration_gap `0.0699`
- 5d: hit_rate `0.5625`, avg `0.0102`, median `0.0120`, brier `0.2539`, calibration_gap `0.0699`
- 10d: hit_rate `0.4375`, avg `0.0111`, median `-0.0141`, brier `0.2882`, calibration_gap `0.1949`
- 20d: hit_rate `0.5000`, avg `0.0169`, median `0.0034`, brier `0.2685`, calibration_gap `0.1324`
- 60d: hit_rate `0.6250`, avg `0.0362`, median `0.0506`, brier `0.2361`, calibration_gap `0.0074`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
