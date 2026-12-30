# High Confidence Signal Report

Generated at: `2026-12-30T02:19:24.385360+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `1.0000`, avg `0.0158`, median `0.0122`, brier `0.1187`, calibration_gap `-0.3443`
- 5d: hit_rate `0.8750`, avg `0.0154`, median `0.0125`, brier `0.1632`, calibration_gap `-0.2193`
- 10d: hit_rate `0.7500`, avg `0.0196`, median `0.0176`, brier `0.2022`, calibration_gap `-0.0943`
- 20d: hit_rate `1.0000`, avg `0.0407`, median `0.0321`, brier `0.1187`, calibration_gap `-0.3443`
- 60d: hit_rate `0.8750`, avg `0.0753`, median `0.0864`, brier `0.1632`, calibration_gap `-0.2193`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.9375`, avg `0.0132`, median `0.0122`, brier `0.1415`, calibration_gap `-0.2895`
- 5d: hit_rate `0.7500`, avg `0.0136`, median `0.0125`, brier `0.1983`, calibration_gap `-0.1020`
- 10d: hit_rate `0.7500`, avg `0.0191`, median `0.0216`, brier `0.2001`, calibration_gap `-0.1020`
- 20d: hit_rate `0.9375`, avg `0.0390`, median `0.0373`, brier `0.1408`, calibration_gap `-0.2895`
- 60d: hit_rate `0.8750`, avg `0.0743`, median `0.0890`, brier `0.1631`, calibration_gap `-0.2270`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.8500`, avg `0.0137`, median `0.0140`, brier `0.1941`, calibration_gap `-0.2500`
- 5d: hit_rate `0.7833`, avg `0.0178`, median `0.0179`, brier `0.2085`, calibration_gap `-0.1834`
- 10d: hit_rate `0.8333`, avg `0.0252`, median `0.0202`, brier `0.2027`, calibration_gap `-0.2334`
- 20d: hit_rate `0.8833`, avg `0.0499`, median `0.0425`, brier `0.1838`, calibration_gap `-0.2834`
- 60d: hit_rate `0.9500`, avg `0.1002`, median `0.0996`, brier `0.1713`, calibration_gap `-0.3500`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.9375`, avg `0.0234`, median `0.0240`, brier `0.2203`, calibration_gap `-0.4043`
- 5d: hit_rate `0.8750`, avg `0.0282`, median `0.0288`, brier `0.2234`, calibration_gap `-0.3418`
- 10d: hit_rate `0.9375`, avg `0.0481`, median `0.0504`, brier `0.2244`, calibration_gap `-0.4043`
- 20d: hit_rate `0.9375`, avg `0.0708`, median `0.0504`, brier `0.2244`, calibration_gap `-0.4043`
- 60d: hit_rate `0.8750`, avg `0.1129`, median `0.1176`, brier `0.2302`, calibration_gap `-0.3418`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
