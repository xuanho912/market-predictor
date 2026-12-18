# High Confidence Signal Report

Generated at: `2026-12-18T02:20:42.821816+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.5000`, avg `-0.0064`, median `-0.0049`, brier `0.2794`, calibration_gap `0.1623`
- 5d: hit_rate `0.3750`, avg `-0.0068`, median `-0.0090`, brier `0.3204`, calibration_gap `0.2873`
- 10d: hit_rate `0.2500`, avg `-0.0215`, median `-0.0255`, brier `0.3586`, calibration_gap `0.4123`
- 20d: hit_rate `0.6250`, avg `0.0053`, median `0.0162`, brier `0.2324`, calibration_gap `0.0373`
- 60d: hit_rate `1.0000`, avg `0.0751`, median `0.0737`, brier `0.1140`, calibration_gap `-0.3377`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `0.0015`, median `-0.0010`, brier `0.2736`, calibration_gap `0.1510`
- 5d: hit_rate `0.4375`, avg `-0.0001`, median `-0.0051`, brier `0.2942`, calibration_gap `0.2135`
- 10d: hit_rate `0.3750`, avg `-0.0075`, median `-0.0119`, brier `0.3133`, calibration_gap `0.2760`
- 20d: hit_rate `0.6875`, avg `0.0139`, median `0.0308`, brier `0.2162`, calibration_gap `-0.0365`
- 60d: hit_rate `0.9375`, avg `0.0739`, median `0.0769`, brier `0.1391`, calibration_gap `-0.2865`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.9000`, avg `0.0221`, median `0.0291`, brier `0.2512`, calibration_gap `-0.3995`
- 5d: hit_rate `0.9000`, avg `0.0278`, median `0.0379`, brier `0.2524`, calibration_gap `-0.3995`
- 10d: hit_rate `0.8500`, avg `0.0389`, median `0.0624`, brier `0.2512`, calibration_gap `-0.3495`
- 20d: hit_rate `0.8500`, avg `0.0681`, median `0.0753`, brier `0.2511`, calibration_gap `-0.3495`
- 60d: hit_rate `1.0000`, avg `0.1536`, median `0.1555`, brier `0.2498`, calibration_gap `-0.4995`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.9375`, avg `0.0256`, median `0.0291`, brier `0.2564`, calibration_gap `-0.4440`
- 5d: hit_rate `0.9375`, avg `0.0322`, median `0.0420`, brier `0.2578`, calibration_gap `-0.4440`
- 10d: hit_rate `0.8750`, avg `0.0457`, median `0.0652`, brier `0.2563`, calibration_gap `-0.3815`
- 20d: hit_rate `0.8750`, avg `0.0730`, median `0.0819`, brier `0.2562`, calibration_gap `-0.3815`
- 60d: hit_rate `1.0000`, avg `0.1557`, median `0.1634`, brier `0.2567`, calibration_gap `-0.5065`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
