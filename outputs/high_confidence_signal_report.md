# High Confidence Signal Report

Generated at: `2026-12-10T18:58:00.890803+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.5000`, avg `0.0024`, median `-0.0004`, brier `0.3242`, calibration_gap `0.2565`
- 5d: hit_rate `0.6250`, avg `0.0107`, median `0.0153`, brier `0.2502`, calibration_gap `0.1315`
- 10d: hit_rate `0.7500`, avg `0.0230`, median `0.0291`, brier `0.1890`, calibration_gap `0.0065`
- 20d: hit_rate `0.5000`, avg `0.0135`, median `0.0056`, brier `0.3242`, calibration_gap `0.2565`
- 60d: hit_rate `0.7500`, avg `0.0400`, median `0.0351`, brier `0.1918`, calibration_gap `0.0065`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0022`, median `-0.0010`, brier `0.3416`, calibration_gap `0.3052`
- 5d: hit_rate `0.5000`, avg `0.0043`, median `0.0011`, brier `0.3050`, calibration_gap `0.2427`
- 10d: hit_rate `0.5625`, avg `0.0019`, median `0.0104`, brier `0.2766`, calibration_gap `0.1802`
- 20d: hit_rate `0.3750`, avg `-0.0193`, median `-0.0026`, brier `0.3702`, calibration_gap `0.3677`
- 60d: hit_rate `0.7500`, avg `0.0350`, median `0.0590`, brier `0.1897`, calibration_gap `-0.0073`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `0.0065`, median `0.0211`, brier `0.2373`, calibration_gap `-0.0358`
- 5d: hit_rate `0.8750`, avg `0.0165`, median `0.0138`, brier `0.1923`, calibration_gap `-0.2858`
- 10d: hit_rate `0.8125`, avg `0.0227`, median `0.0200`, brier `0.2021`, calibration_gap `-0.2233`
- 20d: hit_rate `0.4375`, avg `0.0110`, median `-0.0056`, brier `0.2699`, calibration_gap `0.1517`
- 60d: hit_rate `0.6875`, avg `0.0436`, median `0.0577`, brier `0.2239`, calibration_gap `-0.0983`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
