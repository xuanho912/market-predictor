# High Confidence Signal Report

Generated at: `2026-12-30T19:35:48.018686+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.5000`, avg `-0.0017`, median `-0.0004`, brier `0.3263`, calibration_gap `0.2752`
- 5d: hit_rate `0.2500`, avg `-0.0097`, median `-0.0099`, brier `0.4633`, calibration_gap `0.5252`
- 10d: hit_rate `0.5000`, avg `-0.0006`, median `0.0008`, brier `0.3235`, calibration_gap `0.2752`
- 20d: hit_rate `0.7500`, avg `0.0170`, median `0.0197`, brier `0.1872`, calibration_gap `0.0252`
- 60d: hit_rate `0.8750`, avg `0.0563`, median `0.0723`, brier `0.1200`, calibration_gap `-0.0998`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `-0.0011`, median `-0.0004`, brier `0.3172`, calibration_gap `0.2645`
- 5d: hit_rate `0.4375`, avg `-0.0066`, median `-0.0055`, brier `0.3551`, calibration_gap `0.3270`
- 10d: hit_rate `0.4375`, avg `-0.0019`, median `-0.0073`, brier `0.3499`, calibration_gap `0.3270`
- 20d: hit_rate `0.5625`, avg `0.0042`, median `0.0090`, brier `0.2795`, calibration_gap `0.2020`
- 60d: hit_rate `0.6875`, avg `0.0308`, median `0.0453`, brier `0.2128`, calibration_gap `0.0770`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.4667`, avg `-0.0032`, median `-0.0036`, brier `0.3041`, calibration_gap `0.2169`
- 5d: hit_rate `0.5000`, avg `-0.0043`, median `0.0002`, brier `0.2926`, calibration_gap `0.1836`
- 10d: hit_rate `0.4667`, avg `-0.0046`, median `-0.0045`, brier `0.3003`, calibration_gap `0.2169`
- 20d: hit_rate `0.6000`, avg `0.0128`, median `0.0183`, brier `0.2532`, calibration_gap `0.0836`
- 60d: hit_rate `0.7000`, avg `0.0373`, median `0.0422`, brier `0.2184`, calibration_gap `-0.0164`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `0.0041`, median `0.0071`, brier `0.2345`, calibration_gap `0.0063`
- 5d: hit_rate `0.6250`, avg `0.0048`, median `0.0133`, brier `0.2360`, calibration_gap `0.0063`
- 10d: hit_rate `0.5625`, avg `0.0043`, median `0.0083`, brier `0.2520`, calibration_gap `0.0688`
- 20d: hit_rate `0.7500`, avg `0.0364`, median `0.0366`, brier `0.2038`, calibration_gap `-0.1187`
- 60d: hit_rate `0.8125`, avg `0.0803`, median `0.0799`, brier `0.1876`, calibration_gap `-0.1812`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
