# High Confidence Signal Report

Generated at: `2026-12-26T07:20:21.911568+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.3750`, avg `-0.0003`, median `-0.0077`, brier `0.3591`, calibration_gap `0.3518`
- 5d: hit_rate `0.5000`, avg `0.0036`, median `-0.0001`, brier `0.3023`, calibration_gap `0.2268`
- 10d: hit_rate `0.3750`, avg `0.0104`, median `-0.0088`, brier `0.3591`, calibration_gap `0.3518`
- 20d: hit_rate `0.8750`, avg `0.0273`, median `0.0259`, brier `0.1317`, calibration_gap `-0.1482`
- 60d: hit_rate `0.6250`, avg `0.0381`, median `0.0396`, brier `0.2454`, calibration_gap `0.1018`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0036`, median `-0.0089`, brier `0.3542`, calibration_gap `0.3460`
- 5d: hit_rate `0.5000`, avg `-0.0005`, median `-0.0001`, brier `0.2995`, calibration_gap `0.2210`
- 10d: hit_rate `0.3750`, avg `0.0012`, median `-0.0102`, brier `0.3545`, calibration_gap `0.3460`
- 20d: hit_rate `0.6875`, avg `0.0036`, median `0.0197`, brier `0.2139`, calibration_gap `0.0335`
- 60d: hit_rate `0.5625`, avg `0.0036`, median `0.0150`, brier `0.2705`, calibration_gap `0.1585`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.5333`, avg `-0.0010`, median `0.0007`, brier `0.2763`, calibration_gap `0.1560`
- 5d: hit_rate `0.5667`, avg `-0.0027`, median `0.0015`, brier `0.2639`, calibration_gap `0.1227`
- 10d: hit_rate `0.4333`, avg `-0.0024`, median `-0.0067`, brier `0.3204`, calibration_gap `0.2560`
- 20d: hit_rate `0.5500`, avg `0.0001`, median `0.0067`, brier `0.2681`, calibration_gap `0.1394`
- 60d: hit_rate `0.5833`, avg `-0.0045`, median `0.0092`, brier `0.2643`, calibration_gap `0.1060`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0037`, median `0.0039`, brier `0.2532`, calibration_gap `0.0739`
- 5d: hit_rate `0.6250`, avg `0.0023`, median `0.0024`, brier `0.2360`, calibration_gap `0.0114`
- 10d: hit_rate `0.6250`, avg `0.0039`, median `0.0100`, brier `0.2346`, calibration_gap `0.0114`
- 20d: hit_rate `0.5625`, avg `0.0117`, median `0.0115`, brier `0.2520`, calibration_gap `0.0739`
- 60d: hit_rate `0.6875`, avg `0.0182`, median `0.0234`, brier `0.2177`, calibration_gap `-0.0511`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
