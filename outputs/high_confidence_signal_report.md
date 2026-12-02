# High Confidence Signal Report

Generated at: `2026-12-02T17:56:22.759437+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0112`, median `-0.0097`, brier `0.5564`, calibration_gap `0.6665`
- 5d: hit_rate `0.2500`, avg `-0.0145`, median `-0.0189`, brier `0.4837`, calibration_gap `0.5415`
- 10d: hit_rate `0.1250`, avg `-0.0127`, median `-0.0110`, brier `0.5541`, calibration_gap `0.6665`
- 20d: hit_rate `0.3750`, avg `0.0072`, median `-0.0017`, brier `0.4099`, calibration_gap `0.4165`
- 60d: hit_rate `0.5000`, avg `0.0160`, median `-0.0020`, brier `0.3397`, calibration_gap `0.2915`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1250`, avg `-0.0127`, median `-0.0115`, brier `0.5397`, calibration_gap `0.6552`
- 5d: hit_rate `0.3125`, avg `-0.0152`, median `-0.0192`, brier `0.4378`, calibration_gap `0.4677`
- 10d: hit_rate `0.1250`, avg `-0.0138`, median `-0.0124`, brier `0.5395`, calibration_gap `0.6552`
- 20d: hit_rate `0.4375`, avg `0.0038`, median `-0.0017`, brier `0.3656`, calibration_gap `0.3427`
- 60d: hit_rate `0.5000`, avg `0.0044`, median `-0.0096`, brier `0.3294`, calibration_gap `0.2802`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0095`, median `0.0209`, brier `0.2530`, calibration_gap `0.0697`
- 5d: hit_rate `0.5625`, avg `0.0102`, median `0.0120`, brier `0.2537`, calibration_gap `0.0697`
- 10d: hit_rate `0.4375`, avg `0.0111`, median `-0.0141`, brier `0.2881`, calibration_gap `0.1947`
- 20d: hit_rate `0.5000`, avg `0.0169`, median `0.0034`, brier `0.2684`, calibration_gap `0.1322`
- 60d: hit_rate `0.6250`, avg `0.0362`, median `0.0506`, brier `0.2361`, calibration_gap `0.0072`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
