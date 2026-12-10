# High Confidence Signal Report

Generated at: `2026-12-10T15:26:26.957184+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.0000`, avg `-0.0164`, median `-0.0140`, brier `0.5453`, calibration_gap `0.7385`
- 5d: hit_rate `0.1250`, avg `-0.0186`, median `-0.0221`, brier `0.4855`, calibration_gap `0.6135`
- 10d: hit_rate `0.3750`, avg `0.0002`, median `-0.0035`, brier `0.3654`, calibration_gap `0.3635`
- 20d: hit_rate `0.1250`, avg `-0.0158`, median `-0.0169`, brier `0.4862`, calibration_gap `0.6135`
- 60d: hit_rate `0.3750`, avg `0.0035`, median `-0.0191`, brier `0.3672`, calibration_gap `0.3635`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1875`, avg `-0.0119`, median `-0.0101`, brier `0.4513`, calibration_gap `0.5446`
- 5d: hit_rate `0.1875`, avg `-0.0162`, median `-0.0172`, brier `0.4491`, calibration_gap `0.5446`
- 10d: hit_rate `0.4375`, avg `-0.0009`, median `-0.0035`, brier `0.3329`, calibration_gap `0.2946`
- 20d: hit_rate `0.3750`, avg `0.0042`, median `-0.0063`, brier `0.3653`, calibration_gap `0.3571`
- 60d: hit_rate `0.5625`, avg `0.0313`, median `0.0637`, brier `0.2770`, calibration_gap `0.1696`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0112`, median `0.0161`, brier `0.2253`, calibration_gap `-0.1012`
- 5d: hit_rate `0.8750`, avg `0.0228`, median `0.0244`, brier `0.1923`, calibration_gap `-0.2887`
- 10d: hit_rate `0.8125`, avg `0.0335`, median `0.0364`, brier `0.2043`, calibration_gap `-0.2262`
- 20d: hit_rate `0.6250`, avg `0.0145`, median `0.0172`, brier `0.2353`, calibration_gap `-0.0387`
- 60d: hit_rate `0.5625`, avg `0.0313`, median `0.0519`, brier `0.2478`, calibration_gap `0.0238`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
