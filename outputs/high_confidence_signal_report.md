# High Confidence Signal Report

Generated at: `2026-12-02T22:48:36.692686+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0099`, median `-0.0097`, brier `0.5585`, calibration_gap `0.6684`
- 5d: hit_rate `0.2500`, avg `-0.0128`, median `-0.0166`, brier `0.4857`, calibration_gap `0.5434`
- 10d: hit_rate `0.1250`, avg `-0.0153`, median `-0.0110`, brier `0.5565`, calibration_gap `0.6684`
- 20d: hit_rate `0.3750`, avg `0.0076`, median `-0.0017`, brier `0.4120`, calibration_gap `0.4184`
- 60d: hit_rate `0.5000`, avg `0.0182`, median `-0.0020`, brier `0.3410`, calibration_gap `0.2934`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1250`, avg `-0.0138`, median `-0.0115`, brier `0.5422`, calibration_gap `0.6573`
- 5d: hit_rate `0.2500`, avg `-0.0177`, median `-0.0215`, brier `0.4731`, calibration_gap `0.5323`
- 10d: hit_rate `0.1250`, avg `-0.0133`, median `-0.0124`, brier `0.5423`, calibration_gap `0.6573`
- 20d: hit_rate `0.4375`, avg `0.0062`, median `-0.0017`, brier `0.3675`, calibration_gap `0.3448`
- 60d: hit_rate `0.5000`, avg `0.0076`, median `-0.0096`, brier `0.3302`, calibration_gap `0.2823`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0103`, median `0.0216`, brier `0.2532`, calibration_gap `0.0687`
- 5d: hit_rate `0.6250`, avg `0.0135`, median `0.0239`, brier `0.2396`, calibration_gap `0.0062`
- 10d: hit_rate `0.5000`, avg `0.0159`, median `0.0005`, brier `0.2733`, calibration_gap `0.1312`
- 20d: hit_rate `0.5625`, avg `0.0278`, median `0.0371`, brier `0.2537`, calibration_gap `0.0687`
- 60d: hit_rate `0.6250`, avg `0.0379`, median `0.0637`, brier `0.2361`, calibration_gap `0.0062`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
