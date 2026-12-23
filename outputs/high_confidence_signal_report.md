# High Confidence Signal Report

Generated at: `2026-12-23T01:54:30.552009+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.8750`, avg `0.0157`, median `0.0150`, brier `0.1576`, calibration_gap `-0.2226`
- 5d: hit_rate `0.8750`, avg `0.0162`, median `0.0134`, brier `0.1576`, calibration_gap `-0.2226`
- 10d: hit_rate `0.7500`, avg `0.0269`, median `0.0239`, brier `0.1919`, calibration_gap `-0.0976`
- 20d: hit_rate `1.0000`, avg `0.0483`, median `0.0420`, brier `0.1211`, calibration_gap `-0.3476`
- 60d: hit_rate `1.0000`, avg `0.1001`, median `0.0937`, brier `0.1211`, calibration_gap `-0.3476`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.8125`, avg `0.0093`, median `0.0117`, brier `0.1799`, calibration_gap `-0.1705`
- 5d: hit_rate `0.7500`, avg `0.0125`, median `0.0125`, brier `0.1968`, calibration_gap `-0.1080`
- 10d: hit_rate `0.6875`, avg `0.0193`, median `0.0216`, brier `0.2140`, calibration_gap `-0.0455`
- 20d: hit_rate `1.0000`, avg `0.0474`, median `0.0404`, brier `0.1285`, calibration_gap `-0.3580`
- 60d: hit_rate `0.9375`, avg `0.0899`, median `0.0937`, brier `0.1454`, calibration_gap `-0.2955`

### strong_signal_only
- sample_size: `80`
- 3d: hit_rate `0.7875`, avg `0.0112`, median `0.0140`, brier `0.2132`, calibration_gap `-0.2055`
- 5d: hit_rate `0.7125`, avg `0.0143`, median `0.0159`, brier `0.2271`, calibration_gap `-0.1305`
- 10d: hit_rate `0.7500`, avg `0.0221`, median `0.0217`, brier `0.2215`, calibration_gap `-0.1680`
- 20d: hit_rate `0.7875`, avg `0.0424`, median `0.0425`, brier `0.2064`, calibration_gap `-0.2055`
- 60d: hit_rate `0.8500`, avg `0.0879`, median `0.0998`, brier `0.1950`, calibration_gap `-0.2680`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.8750`, avg `0.0190`, median `0.0222`, brier `0.2386`, calibration_gap `-0.3505`
- 5d: hit_rate `0.8750`, avg `0.0205`, median `0.0200`, brier `0.2386`, calibration_gap `-0.3505`
- 10d: hit_rate `0.8750`, avg `0.0469`, median `0.0443`, brier `0.2366`, calibration_gap `-0.3505`
- 20d: hit_rate `0.8750`, avg `0.0663`, median `0.0647`, brier `0.2366`, calibration_gap `-0.3505`
- 60d: hit_rate `0.8125`, avg `0.1073`, median `0.1341`, brier `0.2414`, calibration_gap `-0.2880`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
