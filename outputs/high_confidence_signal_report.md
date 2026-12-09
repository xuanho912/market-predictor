# High Confidence Signal Report

Generated at: `2026-12-09T12:51:37.028208+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0146`, median `-0.0140`, brier `0.5333`, calibration_gap `0.6493`
- 5d: hit_rate `0.1250`, avg `-0.0230`, median `-0.0226`, brier `0.5333`, calibration_gap `0.6493`
- 10d: hit_rate `0.1250`, avg `-0.0132`, median `-0.0109`, brier `0.5330`, calibration_gap `0.6493`
- 20d: hit_rate `0.3750`, avg `0.0055`, median `-0.0054`, brier `0.3909`, calibration_gap `0.3993`
- 60d: hit_rate `0.5000`, avg `0.0180`, median `0.0032`, brier `0.3245`, calibration_gap `0.2743`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3125`, avg `-0.0076`, median `-0.0098`, brier `0.4259`, calibration_gap `0.4556`
- 5d: hit_rate `0.2500`, avg `-0.0156`, median `-0.0223`, brier `0.4591`, calibration_gap `0.5181`
- 10d: hit_rate `0.3125`, avg `-0.0075`, median `-0.0099`, brier `0.4253`, calibration_gap `0.4556`
- 20d: hit_rate `0.5625`, avg `0.0230`, median `0.0236`, brier `0.2893`, calibration_gap `0.2056`
- 60d: hit_rate `0.6875`, avg `0.0484`, median `0.0588`, brier `0.2236`, calibration_gap `0.0806`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `0.0012`, median `-0.0054`, brier `0.2926`, calibration_gap `0.2358`
- 5d: hit_rate `0.6250`, avg `0.0107`, median `0.0107`, brier `0.2369`, calibration_gap `-0.0142`
- 10d: hit_rate `0.6250`, avg `0.0201`, median `0.0212`, brier `0.2366`, calibration_gap `-0.0142`
- 20d: hit_rate `0.5000`, avg `0.0022`, median `0.0012`, brier `0.2623`, calibration_gap `0.1108`
- 60d: hit_rate `0.3750`, avg `-0.0097`, median `-0.0533`, brier `0.2862`, calibration_gap `0.2358`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
