# High Confidence Signal Report

Generated at: `2026-12-02T16:17:49.467456+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0099`, median `-0.0097`, brier `0.5629`, calibration_gap `0.6718`
- 5d: hit_rate `0.2500`, avg `-0.0128`, median `-0.0166`, brier `0.4899`, calibration_gap `0.5468`
- 10d: hit_rate `0.1250`, avg `-0.0153`, median `-0.0110`, brier `0.5612`, calibration_gap `0.6718`
- 20d: hit_rate `0.3750`, avg `0.0076`, median `-0.0017`, brier `0.4137`, calibration_gap `0.4218`
- 60d: hit_rate `0.5000`, avg `0.0182`, median `-0.0020`, brier `0.3416`, calibration_gap `0.2968`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1250`, avg `-0.0138`, median `-0.0115`, brier `0.5459`, calibration_gap `0.6602`
- 5d: hit_rate `0.2500`, avg `-0.0177`, median `-0.0215`, brier `0.4766`, calibration_gap `0.5352`
- 10d: hit_rate `0.1250`, avg `-0.0133`, median `-0.0124`, brier `0.5460`, calibration_gap `0.6602`
- 20d: hit_rate `0.4375`, avg `0.0062`, median `-0.0017`, brier `0.3696`, calibration_gap `0.3477`
- 60d: hit_rate `0.5000`, avg `0.0076`, median `-0.0096`, brier `0.3315`, calibration_gap `0.2852`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0099`, median `0.0181`, brier `0.2542`, calibration_gap `0.0732`
- 5d: hit_rate `0.6875`, avg `0.0160`, median `0.0279`, brier `0.2218`, calibration_gap `-0.0518`
- 10d: hit_rate `0.5625`, avg `0.0183`, median `0.0101`, brier `0.2566`, calibration_gap `0.0732`
- 20d: hit_rate `0.6250`, avg `0.0311`, median `0.0371`, brier `0.2358`, calibration_gap `0.0107`
- 60d: hit_rate `0.6875`, avg `0.0425`, median `0.0638`, brier `0.2179`, calibration_gap `-0.0518`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
