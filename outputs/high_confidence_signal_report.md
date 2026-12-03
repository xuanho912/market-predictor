# High Confidence Signal Report

Generated at: `2026-12-03T20:38:03.740426+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.0000`, avg `-0.0140`, median `-0.0101`, brier `0.6406`, calibration_gap `0.8002`
- 5d: hit_rate `0.1250`, avg `-0.0176`, median `-0.0200`, brier `0.5674`, calibration_gap `0.6752`
- 10d: hit_rate `0.2500`, avg `-0.0132`, median `-0.0105`, brier `0.4889`, calibration_gap `0.5502`
- 20d: hit_rate `0.3750`, avg `0.0062`, median `-0.0070`, brier `0.4218`, calibration_gap `0.4252`
- 60d: hit_rate `0.3750`, avg `0.0106`, median `-0.0325`, brier `0.4218`, calibration_gap `0.4252`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1250`, avg `-0.0136`, median `-0.0115`, brier `0.5515`, calibration_gap `0.6631`
- 5d: hit_rate `0.1875`, avg `-0.0181`, median `-0.0215`, brier `0.5149`, calibration_gap `0.6006`
- 10d: hit_rate `0.1250`, avg `-0.0142`, median `-0.0141`, brier `0.5455`, calibration_gap `0.6631`
- 20d: hit_rate `0.3750`, avg `0.0022`, median `-0.0051`, brier `0.4094`, calibration_gap `0.4131`
- 60d: hit_rate `0.5000`, avg `0.0095`, median `-0.0096`, brier `0.3396`, calibration_gap `0.2881`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.4500`, avg `0.0024`, median `-0.0014`, brier `0.2896`, calibration_gap `0.1959`
- 5d: hit_rate `0.4500`, avg `0.0022`, median `-0.0042`, brier `0.2890`, calibration_gap `0.1959`
- 10d: hit_rate `0.5500`, avg `0.0098`, median `0.0011`, brier `0.2602`, calibration_gap `0.0959`
- 20d: hit_rate `0.6000`, avg `0.0323`, median `0.0401`, brier `0.2451`, calibration_gap `0.0459`
- 60d: hit_rate `0.5500`, avg `0.0105`, median `0.0331`, brier `0.2622`, calibration_gap `0.0959`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0122`, median `0.0299`, brier `0.2509`, calibration_gap `0.0609`
- 5d: hit_rate `0.6875`, avg `0.0211`, median `0.0369`, brier `0.2219`, calibration_gap `-0.0641`
- 10d: hit_rate `0.6250`, avg `0.0303`, median `0.0358`, brier `0.2351`, calibration_gap `-0.0016`
- 20d: hit_rate `0.6250`, avg `0.0577`, median `0.0692`, brier `0.2323`, calibration_gap `-0.0016`
- 60d: hit_rate `0.8125`, avg `0.0854`, median `0.0843`, brier `0.1873`, calibration_gap `-0.1891`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
