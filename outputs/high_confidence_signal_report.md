# High Confidence Signal Report

Generated at: `2026-12-01T21:59:23.984576+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0090`, median `-0.0097`, brier `0.5596`, calibration_gap `0.6716`
- 5d: hit_rate `0.2500`, avg `-0.0127`, median `-0.0166`, brier `0.4868`, calibration_gap `0.5466`
- 10d: hit_rate `0.1250`, avg `-0.0149`, median `-0.0120`, brier `0.5591`, calibration_gap `0.6716`
- 20d: hit_rate `0.3750`, avg `0.0037`, median `-0.0051`, brier `0.4125`, calibration_gap `0.4216`
- 60d: hit_rate `0.5000`, avg `0.0053`, median `-0.0185`, brier `0.3375`, calibration_gap `0.2966`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1875`, avg `-0.0097`, median `-0.0101`, brier `0.5130`, calibration_gap `0.5992`
- 5d: hit_rate `0.2500`, avg `-0.0153`, median `-0.0192`, brier `0.4766`, calibration_gap `0.5367`
- 10d: hit_rate `0.1250`, avg `-0.0146`, median `-0.0141`, brier `0.5463`, calibration_gap `0.6617`
- 20d: hit_rate `0.4375`, avg `0.0028`, median `-0.0017`, brier `0.3692`, calibration_gap `0.3492`
- 60d: hit_rate `0.5625`, avg `0.0127`, median `0.0034`, brier `0.2963`, calibration_gap `0.2242`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.4500`, avg `0.0019`, median `-0.0027`, brier `0.2923`, calibration_gap `0.2097`
- 5d: hit_rate `0.5000`, avg `0.0030`, median `-0.0000`, brier `0.2778`, calibration_gap `0.1597`
- 10d: hit_rate `0.5500`, avg `0.0076`, median `0.0011`, brier `0.2581`, calibration_gap `0.1097`
- 20d: hit_rate `0.6000`, avg `0.0274`, median `0.0224`, brier `0.2482`, calibration_gap `0.0597`
- 60d: hit_rate `0.5000`, avg `0.0082`, median `0.0028`, brier `0.2803`, calibration_gap `0.1597`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `0.0051`, median `-0.0005`, brier `0.2714`, calibration_gap `0.1374`
- 5d: hit_rate `0.5625`, avg `0.0039`, median `0.0091`, brier `0.2549`, calibration_gap `0.0749`
- 10d: hit_rate `0.3750`, avg `0.0021`, median `-0.0141`, brier `0.3029`, calibration_gap `0.2624`
- 20d: hit_rate `0.5000`, avg `0.0216`, median `0.0067`, brier `0.2650`, calibration_gap `0.1374`
- 60d: hit_rate `0.6875`, avg `0.0356`, median `0.0360`, brier `0.2135`, calibration_gap `-0.0501`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
