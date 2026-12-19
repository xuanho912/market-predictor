# High Confidence Signal Report

Generated at: `2026-12-19T09:40:26.986267+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0170`, median `-0.0183`, brier `0.4000`, calibration_gap `0.4729`
- 5d: hit_rate `0.0000`, avg `-0.0199`, median `-0.0194`, brier `0.5228`, calibration_gap `0.7229`
- 10d: hit_rate `0.3750`, avg `-0.0101`, median `-0.0112`, brier `0.3466`, calibration_gap `0.3479`
- 20d: hit_rate `1.0000`, avg `0.0325`, median `0.0296`, brier `0.0770`, calibration_gap `-0.2771`
- 60d: hit_rate `1.0000`, avg `0.0697`, median `0.0727`, brier `0.0770`, calibration_gap `-0.2771`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.2500`, avg `-0.0108`, median `-0.0114`, brier `0.3992`, calibration_gap `0.4661`
- 5d: hit_rate `0.1250`, avg `-0.0119`, median `-0.0170`, brier `0.4606`, calibration_gap `0.5911`
- 10d: hit_rate `0.2500`, avg `-0.0069`, median `-0.0128`, brier `0.3990`, calibration_gap `0.4661`
- 20d: hit_rate `0.8125`, avg `0.0213`, median `0.0293`, brier `0.1597`, calibration_gap `-0.0964`
- 60d: hit_rate `0.6875`, avg `0.0369`, median `0.0295`, brier `0.2118`, calibration_gap `0.0286`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.4167`, avg `-0.0015`, median `-0.0042`, brier `0.3289`, calibration_gap `0.2584`
- 5d: hit_rate `0.4167`, avg `-0.0052`, median `-0.0057`, brier `0.3266`, calibration_gap `0.2584`
- 10d: hit_rate `0.5000`, avg `0.0018`, median `-0.0008`, brier `0.2907`, calibration_gap `0.1751`
- 20d: hit_rate `0.6167`, avg `0.0134`, median `0.0161`, brier `0.2387`, calibration_gap `0.0584`
- 60d: hit_rate `0.6000`, avg `0.0186`, median `0.0295`, brier `0.2513`, calibration_gap `0.0751`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0107`, median `0.0143`, brier `0.2252`, calibration_gap `-0.0791`
- 5d: hit_rate `0.6875`, avg `0.0121`, median `0.0122`, brier `0.2216`, calibration_gap `-0.0791`
- 10d: hit_rate `0.6875`, avg `0.0135`, median `0.0186`, brier `0.2204`, calibration_gap `-0.0791`
- 20d: hit_rate `0.7500`, avg `0.0389`, median `0.0404`, brier `0.2047`, calibration_gap `-0.1416`
- 60d: hit_rate `0.7500`, avg `0.0582`, median `0.0591`, brier `0.2061`, calibration_gap `-0.1416`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
