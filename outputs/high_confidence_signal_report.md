# High Confidence Signal Report

Generated at: `2026-12-03T21:10:56.772080+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.0000`, avg `-0.0140`, median `-0.0101`, brier `0.6377`, calibration_gap `0.7984`
- 5d: hit_rate `0.1250`, avg `-0.0176`, median `-0.0200`, brier `0.5649`, calibration_gap `0.6734`
- 10d: hit_rate `0.2500`, avg `-0.0132`, median `-0.0105`, brier `0.4869`, calibration_gap `0.5484`
- 20d: hit_rate `0.3750`, avg `0.0062`, median `-0.0070`, brier `0.4202`, calibration_gap `0.4234`
- 60d: hit_rate `0.3750`, avg `0.0106`, median `-0.0325`, brier `0.4202`, calibration_gap `0.4234`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1250`, avg `-0.0136`, median `-0.0115`, brier `0.5494`, calibration_gap `0.6615`
- 5d: hit_rate `0.1875`, avg `-0.0181`, median `-0.0215`, brier `0.5129`, calibration_gap `0.5990`
- 10d: hit_rate `0.1250`, avg `-0.0142`, median `-0.0141`, brier `0.5435`, calibration_gap `0.6615`
- 20d: hit_rate `0.3750`, avg `0.0022`, median `-0.0051`, brier `0.4080`, calibration_gap `0.4115`
- 60d: hit_rate `0.5000`, avg `0.0095`, median `-0.0096`, brier `0.3384`, calibration_gap `0.2865`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.4500`, avg `0.0024`, median `-0.0014`, brier `0.2897`, calibration_gap `0.1955`
- 5d: hit_rate `0.4500`, avg `0.0022`, median `-0.0042`, brier `0.2891`, calibration_gap `0.1955`
- 10d: hit_rate `0.5500`, avg `0.0098`, median `0.0011`, brier `0.2603`, calibration_gap `0.0955`
- 20d: hit_rate `0.6000`, avg `0.0323`, median `0.0401`, brier `0.2451`, calibration_gap `0.0455`
- 60d: hit_rate `0.5500`, avg `0.0105`, median `0.0331`, brier `0.2621`, calibration_gap `0.0955`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `0.0162`, median `0.0306`, brier `0.2344`, calibration_gap `-0.0023`
- 5d: hit_rate `0.7500`, avg `0.0250`, median `0.0356`, brier `0.2055`, calibration_gap `-0.1273`
- 10d: hit_rate `0.6875`, avg `0.0367`, median `0.0375`, brier `0.2185`, calibration_gap `-0.0648`
- 20d: hit_rate `0.5625`, avg `0.0494`, median `0.0335`, brier `0.2456`, calibration_gap `0.0602`
- 60d: hit_rate `0.7500`, avg `0.0653`, median `0.0759`, brier `0.2036`, calibration_gap `-0.1273`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
