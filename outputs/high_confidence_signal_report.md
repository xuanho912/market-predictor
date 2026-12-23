# High Confidence Signal Report

Generated at: `2026-12-23T19:03:29.541411+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_useful_proxy`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0107`, median `-0.0090`, brier `0.4438`, calibration_gap `0.5033`
- 5d: hit_rate `0.3750`, avg `-0.0067`, median `-0.0031`, brier `0.3741`, calibration_gap `0.3783`
- 10d: hit_rate `0.2500`, avg `-0.0106`, median `-0.0158`, brier `0.4438`, calibration_gap `0.5033`
- 20d: hit_rate `0.5000`, avg `-0.0119`, median `-0.0134`, brier `0.3187`, calibration_gap `0.2533`
- 60d: hit_rate `0.3750`, avg `-0.0276`, median `-0.0358`, brier `0.3799`, calibration_gap `0.3783`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0014`, median `0.0030`, brier `0.2868`, calibration_gap `0.1812`
- 5d: hit_rate `0.5625`, avg `0.0023`, median `0.0011`, brier `0.2806`, calibration_gap `0.1812`
- 10d: hit_rate `0.3125`, avg `-0.0010`, median `-0.0158`, brier `0.4034`, calibration_gap `0.4312`
- 20d: hit_rate `0.5625`, avg `-0.0033`, median `0.0097`, brier `0.2830`, calibration_gap `0.1812`
- 60d: hit_rate `0.4375`, avg `-0.0071`, median `-0.0252`, brier `0.3442`, calibration_gap `0.3062`

### strong_signal_only
- sample_size: `80`
- 3d: hit_rate `0.4875`, avg `-0.0020`, median `-0.0015`, brier `0.2914`, calibration_gap `0.1937`
- 5d: hit_rate `0.4875`, avg `-0.0028`, median `-0.0022`, brier `0.2845`, calibration_gap `0.1937`
- 10d: hit_rate `0.3625`, avg `-0.0053`, median `-0.0105`, brier `0.3442`, calibration_gap `0.3187`
- 20d: hit_rate `0.5250`, avg `-0.0033`, median `0.0067`, brier `0.2757`, calibration_gap `0.1562`
- 60d: hit_rate `0.5125`, avg `0.0036`, median `0.0041`, brier `0.2872`, calibration_gap `0.1687`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0018`, median `-0.0036`, brier `0.2818`, calibration_gap `0.1905`
- 5d: hit_rate `0.4375`, avg `-0.0052`, median `-0.0136`, brier `0.2820`, calibration_gap `0.1905`
- 10d: hit_rate `0.4375`, avg `-0.0093`, median `-0.0128`, brier `0.2825`, calibration_gap `0.1905`
- 20d: hit_rate `0.5000`, avg `-0.0077`, median `-0.0007`, brier `0.2662`, calibration_gap `0.1280`
- 60d: hit_rate `0.5000`, avg `-0.0004`, median `0.0023`, brier `0.2673`, calibration_gap `0.1280`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
