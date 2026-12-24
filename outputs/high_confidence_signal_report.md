# High Confidence Signal Report

Generated at: `2026-12-24T00:34:29.980751+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_useful_proxy`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0107`, median `-0.0090`, brier `0.4406`, calibration_gap `0.5011`
- 5d: hit_rate `0.3750`, avg `-0.0067`, median `-0.0031`, brier `0.3731`, calibration_gap `0.3761`
- 10d: hit_rate `0.2500`, avg `-0.0106`, median `-0.0158`, brier `0.4406`, calibration_gap `0.5011`
- 20d: hit_rate `0.5000`, avg `-0.0119`, median `-0.0134`, brier `0.3166`, calibration_gap `0.2511`
- 60d: hit_rate `0.3750`, avg `-0.0276`, median `-0.0358`, brier `0.3770`, calibration_gap `0.3761`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `0.0004`, median `-0.0026`, brier `0.3140`, calibration_gap `0.2426`
- 5d: hit_rate `0.5625`, avg `0.0025`, median `0.0011`, brier `0.2803`, calibration_gap `0.1801`
- 10d: hit_rate `0.3125`, avg `-0.0010`, median `-0.0158`, brier `0.4014`, calibration_gap `0.4301`
- 20d: hit_rate `0.5625`, avg `-0.0033`, median `0.0097`, brier `0.2810`, calibration_gap `0.1801`
- 60d: hit_rate `0.4375`, avg `-0.0058`, median `-0.0252`, brier `0.3420`, calibration_gap `0.3051`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.5000`, avg `-0.0024`, median `-0.0007`, brier `0.2974`, calibration_gap `0.1956`
- 5d: hit_rate `0.5333`, avg `-0.0018`, median `0.0012`, brier `0.2792`, calibration_gap `0.1623`
- 10d: hit_rate `0.3500`, avg `-0.0030`, median `-0.0101`, brier `0.3608`, calibration_gap `0.3456`
- 20d: hit_rate `0.5333`, avg `0.0033`, median `0.0067`, brier `0.2753`, calibration_gap `0.1623`
- 60d: hit_rate `0.5500`, avg `0.0065`, median `0.0092`, brier `0.2817`, calibration_gap `0.1456`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.3125`, avg `-0.0103`, median `-0.0089`, brier `0.3146`, calibration_gap `0.3154`
- 5d: hit_rate `0.3750`, avg `-0.0112`, median `-0.0160`, brier `0.2982`, calibration_gap `0.2529`
- 10d: hit_rate `0.4375`, avg `-0.0214`, median `-0.0128`, brier `0.2824`, calibration_gap `0.1904`
- 20d: hit_rate `0.4375`, avg `-0.0130`, median `-0.0067`, brier `0.2820`, calibration_gap `0.1904`
- 60d: hit_rate `0.6250`, avg `0.0137`, median `0.0257`, brier `0.2344`, calibration_gap `0.0029`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
