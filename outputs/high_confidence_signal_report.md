# High Confidence Signal Report

Generated at: `2026-12-17T17:57:39.193631+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0141`, median `-0.0130`, brier `0.4636`, calibration_gap `0.5249`
- 5d: hit_rate `0.0000`, avg `-0.0196`, median `-0.0179`, brier `0.6004`, calibration_gap `0.7749`
- 10d: hit_rate `0.6250`, avg `-0.0026`, median `0.0036`, brier `0.2558`, calibration_gap `0.1499`
- 20d: hit_rate `0.8750`, avg `0.0127`, median `0.0109`, brier `0.1204`, calibration_gap `-0.1001`
- 60d: hit_rate `1.0000`, avg `0.0586`, median `0.0621`, brier `0.0507`, calibration_gap `-0.2251`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.2500`, avg `-0.0087`, median `-0.0092`, brier `0.4542`, calibration_gap `0.5154`
- 5d: hit_rate `0.0000`, avg `-0.0167`, median `-0.0179`, brier `0.5859`, calibration_gap `0.7654`
- 10d: hit_rate `0.5000`, avg `-0.0024`, median `0.0001`, brier `0.3189`, calibration_gap `0.2654`
- 20d: hit_rate `0.8125`, avg `0.0190`, median `0.0190`, brier `0.1549`, calibration_gap `-0.0471`
- 60d: hit_rate `0.8750`, avg `0.0594`, median `0.0711`, brier `0.1200`, calibration_gap `-0.1096`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0043`, median `-0.0105`, brier `0.2795`, calibration_gap `0.1781`
- 5d: hit_rate `0.6875`, avg `-0.0038`, median `0.0044`, brier `0.2227`, calibration_gap `-0.0719`
- 10d: hit_rate `0.6250`, avg `0.0058`, median `0.0172`, brier `0.2333`, calibration_gap `-0.0094`
- 20d: hit_rate `0.7500`, avg `0.0238`, median `0.0334`, brier `0.2049`, calibration_gap `-0.1344`
- 60d: hit_rate `0.5625`, avg `0.0148`, median `0.0333`, brier `0.2503`, calibration_gap `0.0531`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
