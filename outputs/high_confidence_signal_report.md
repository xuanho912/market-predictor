# High Confidence Signal Report

Generated at: `2026-12-30T07:59:38.288839+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.6250`, avg `-0.0030`, median `0.0007`, brier `0.2493`, calibration_gap `0.1253`
- 5d: hit_rate `0.5000`, avg `-0.0061`, median `-0.0029`, brier `0.3109`, calibration_gap `0.2503`
- 10d: hit_rate `0.1250`, avg `-0.0138`, median `-0.0151`, brier `0.4990`, calibration_gap `0.6253`
- 20d: hit_rate `0.5000`, avg `0.0038`, median `0.0079`, brier `0.3112`, calibration_gap `0.2503`
- 60d: hit_rate `0.7500`, avg `0.0326`, median `0.0453`, brier `0.1860`, calibration_gap `0.0003`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `-0.0019`, median `0.0007`, brier `0.2488`, calibration_gap `0.1167`
- 5d: hit_rate `0.5625`, avg `-0.0054`, median `0.0007`, brier `0.2785`, calibration_gap `0.1792`
- 10d: hit_rate `0.1875`, avg `-0.0107`, median `-0.0134`, brier `0.4604`, calibration_gap `0.5542`
- 20d: hit_rate `0.5000`, avg `0.0007`, median `0.0026`, brier `0.3073`, calibration_gap `0.2417`
- 60d: hit_rate `0.6875`, avg `0.0169`, median `0.0177`, brier `0.2150`, calibration_gap `0.0542`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.5000`, avg `-0.0026`, median `-0.0006`, brier `0.2925`, calibration_gap `0.1990`
- 5d: hit_rate `0.4833`, avg `-0.0051`, median `-0.0024`, brier `0.2979`, calibration_gap `0.2157`
- 10d: hit_rate `0.3500`, avg `-0.0034`, median `-0.0105`, brier `0.3630`, calibration_gap `0.3490`
- 20d: hit_rate `0.5667`, avg `0.0056`, median `0.0115`, brier `0.2699`, calibration_gap `0.1324`
- 60d: hit_rate `0.6167`, avg `0.0068`, median `0.0279`, brier `0.2491`, calibration_gap `0.0824`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `0.0056`, median `0.0058`, brier `0.2340`, calibration_gap `0.0207`
- 5d: hit_rate `0.5000`, avg `0.0035`, median `-0.0008`, brier `0.2712`, calibration_gap `0.1457`
- 10d: hit_rate `0.6250`, avg `0.0118`, median `0.0094`, brier `0.2359`, calibration_gap `0.0207`
- 20d: hit_rate `0.6875`, avg `0.0270`, median `0.0132`, brier `0.2165`, calibration_gap `-0.0418`
- 60d: hit_rate `0.8125`, avg `0.0255`, median `0.0340`, brier `0.1812`, calibration_gap `-0.1668`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
