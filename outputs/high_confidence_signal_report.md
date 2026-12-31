# High Confidence Signal Report

Generated at: `2026-12-31T19:53:41.157899+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.6250`, avg `0.0024`, median `0.0050`, brier `0.2432`, calibration_gap `0.1109`
- 5d: hit_rate `0.5000`, avg `-0.0054`, median `-0.0009`, brier `0.3038`, calibration_gap `0.2359`
- 10d: hit_rate `0.2500`, avg `-0.0157`, median `-0.0166`, brier `0.4234`, calibration_gap `0.4859`
- 20d: hit_rate `0.2500`, avg `-0.0112`, median `-0.0105`, brier `0.4201`, calibration_gap `0.4859`
- 60d: hit_rate `0.5000`, avg `0.0086`, median `-0.0082`, brier `0.3038`, calibration_gap `0.2359`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `-0.0041`, median `-0.0010`, brier `0.2992`, calibration_gap `0.2296`
- 5d: hit_rate `0.4375`, avg `-0.0076`, median `-0.0045`, brier `0.3293`, calibration_gap `0.2921`
- 10d: hit_rate `0.2500`, avg `-0.0153`, median `-0.0181`, brier `0.4174`, calibration_gap `0.4796`
- 20d: hit_rate `0.5000`, avg `0.0035`, median `0.0020`, brier `0.3039`, calibration_gap `0.2296`
- 60d: hit_rate `0.6250`, avg `0.0222`, median `0.0348`, brier `0.2464`, calibration_gap `0.1046`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.5000`, avg `-0.0032`, median `-0.0010`, brier `0.2987`, calibration_gap `0.2268`
- 5d: hit_rate `0.4500`, avg `-0.0070`, median `-0.0045`, brier `0.3228`, calibration_gap `0.2768`
- 10d: hit_rate `0.3500`, avg `-0.0123`, median `-0.0149`, brier `0.3716`, calibration_gap `0.3768`
- 20d: hit_rate `0.5500`, avg `0.0095`, median `0.0134`, brier `0.2809`, calibration_gap `0.1768`
- 60d: hit_rate `0.6000`, avg `0.0214`, median `0.0348`, brier `0.2563`, calibration_gap `0.1268`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `0.0023`, median `-0.0001`, brier `0.2614`, calibration_gap `0.0983`
- 5d: hit_rate `0.4375`, avg `-0.0043`, median `-0.0125`, brier `0.2719`, calibration_gap `0.1608`
- 10d: hit_rate `0.5000`, avg `0.0012`, median `0.0031`, brier `0.2599`, calibration_gap `0.0983`
- 20d: hit_rate `0.5625`, avg `0.0057`, median `0.0193`, brier `0.2477`, calibration_gap `0.0358`
- 60d: hit_rate `0.6250`, avg `0.0173`, median `0.0430`, brier `0.2351`, calibration_gap `-0.0267`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
