# High Confidence Signal Report

Generated at: `2026-12-16T14:54:10.446071+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0095`, median `-0.0068`, brier `0.4956`, calibration_gap `0.5532`
- 5d: hit_rate `0.1250`, avg `-0.0099`, median `-0.0077`, brier `0.5720`, calibration_gap `0.6782`
- 10d: hit_rate `0.3750`, avg `-0.0043`, median `-0.0016`, brier `0.4129`, calibration_gap `0.4282`
- 20d: hit_rate `0.7500`, avg `0.0059`, median `0.0074`, brier `0.1981`, calibration_gap `0.0532`
- 60d: hit_rate `1.0000`, avg `0.0656`, median `0.0649`, brier `0.0389`, calibration_gap `-0.1968`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0028`, median `-0.0026`, brier `0.3777`, calibration_gap `0.3570`
- 5d: hit_rate `0.3125`, avg `-0.0054`, median `-0.0070`, brier `0.4515`, calibration_gap `0.4820`
- 10d: hit_rate `0.3125`, avg `-0.0042`, median `-0.0020`, brier `0.4435`, calibration_gap `0.4820`
- 20d: hit_rate `0.7500`, avg `0.0103`, median `0.0074`, brier `0.1926`, calibration_gap `0.0445`
- 60d: hit_rate `1.0000`, avg `0.0656`, median `0.0619`, brier `0.0424`, calibration_gap `-0.2055`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `0.0042`, median `0.0173`, brier `0.2361`, calibration_gap `-0.0366`
- 5d: hit_rate `0.7500`, avg `0.0236`, median `0.0368`, brier `0.2127`, calibration_gap `-0.1616`
- 10d: hit_rate `0.7500`, avg `0.0210`, median `0.0290`, brier `0.2127`, calibration_gap `-0.1616`
- 20d: hit_rate `0.2500`, avg `-0.0156`, median `-0.0252`, brier `0.3014`, calibration_gap `0.3384`
- 60d: hit_rate `0.6875`, avg `0.0254`, median `0.0454`, brier `0.2215`, calibration_gap `-0.0991`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
