# High Confidence Signal Report

Generated at: `2026-12-17T02:22:08.863090+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.3750`, avg `-0.0060`, median `-0.0092`, brier `0.3314`, calibration_gap `0.3038`
- 5d: hit_rate `0.1250`, avg `-0.0160`, median `-0.0154`, brier `0.4172`, calibration_gap `0.5538`
- 10d: hit_rate `0.0000`, avg `-0.0386`, median `-0.0369`, brier `0.4609`, calibration_gap `0.6788`
- 20d: hit_rate `0.2500`, avg `-0.0204`, median `-0.0234`, brier `0.3673`, calibration_gap `0.4288`
- 60d: hit_rate `0.6250`, avg `0.0389`, median `0.0647`, brier `0.2286`, calibration_gap `0.0538`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0064`, median `-0.0070`, brier `0.3222`, calibration_gap `0.2919`
- 5d: hit_rate `0.2500`, avg `-0.0128`, median `-0.0154`, brier `0.3651`, calibration_gap `0.4169`
- 10d: hit_rate `0.1875`, avg `-0.0259`, median `-0.0288`, brier `0.3878`, calibration_gap `0.4794`
- 20d: hit_rate `0.1875`, avg `-0.0320`, median `-0.0307`, brier `0.3788`, calibration_gap `0.4794`
- 60d: hit_rate `0.8125`, avg `0.0364`, median `0.0346`, brier `0.1738`, calibration_gap `-0.1456`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.7500`, avg `0.0070`, median `0.0114`, brier `0.2641`, calibration_gap `-0.2781`
- 5d: hit_rate `0.7500`, avg `0.0097`, median `0.0092`, brier `0.2641`, calibration_gap `-0.2781`
- 10d: hit_rate `0.5000`, avg `0.0065`, median `0.0033`, brier `0.2532`, calibration_gap `-0.0281`
- 20d: hit_rate `0.3750`, avg `-0.0076`, median `-0.0361`, brier `0.2454`, calibration_gap `0.0969`
- 60d: hit_rate `1.0000`, avg `0.1101`, median `0.1136`, brier `0.2790`, calibration_gap `-0.5281`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
