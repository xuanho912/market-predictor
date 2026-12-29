# High Confidence Signal Report

Generated at: `2026-12-29T20:01:44.858941+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.6250`, avg `-0.0030`, median `0.0007`, brier `0.2490`, calibration_gap `0.1262`
- 5d: hit_rate `0.5000`, avg `-0.0061`, median `-0.0029`, brier `0.3112`, calibration_gap `0.2512`
- 10d: hit_rate `0.1250`, avg `-0.0138`, median `-0.0151`, brier `0.5002`, calibration_gap `0.6262`
- 20d: hit_rate `0.5000`, avg `0.0038`, median `0.0079`, brier `0.3118`, calibration_gap `0.2512`
- 60d: hit_rate `0.7500`, avg `0.0326`, median `0.0453`, brier `0.1859`, calibration_gap `0.0012`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `-0.0027`, median `0.0004`, brier `0.2767`, calibration_gap `0.1799`
- 5d: hit_rate `0.5625`, avg `-0.0051`, median `0.0007`, brier `0.2785`, calibration_gap `0.1799`
- 10d: hit_rate `0.1250`, avg `-0.0122`, median `-0.0143`, brier `0.4893`, calibration_gap `0.6174`
- 20d: hit_rate `0.4375`, avg `-0.0018`, median `-0.0024`, brier `0.3360`, calibration_gap `0.3049`
- 60d: hit_rate `0.6250`, avg `0.0132`, median `0.0177`, brier `0.2434`, calibration_gap `0.1174`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.5333`, avg `-0.0014`, median `0.0007`, brier `0.2794`, calibration_gap `0.1657`
- 5d: hit_rate `0.4833`, avg `-0.0051`, median `-0.0024`, brier `0.2979`, calibration_gap `0.2157`
- 10d: hit_rate `0.3500`, avg `-0.0033`, median `-0.0105`, brier `0.3634`, calibration_gap `0.3490`
- 20d: hit_rate `0.5667`, avg `0.0054`, median `0.0115`, brier `0.2701`, calibration_gap `0.1323`
- 60d: hit_rate `0.6167`, avg `0.0091`, median `0.0279`, brier `0.2492`, calibration_gap `0.0823`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `0.0056`, median `0.0058`, brier `0.2343`, calibration_gap `0.0197`
- 5d: hit_rate `0.5000`, avg `0.0035`, median `-0.0008`, brier `0.2710`, calibration_gap `0.1447`
- 10d: hit_rate `0.6250`, avg `0.0118`, median `0.0094`, brier `0.2363`, calibration_gap `0.0197`
- 20d: hit_rate `0.6875`, avg `0.0270`, median `0.0132`, brier `0.2163`, calibration_gap `-0.0428`
- 60d: hit_rate `0.8125`, avg `0.0255`, median `0.0340`, brier `0.1816`, calibration_gap `-0.1678`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
