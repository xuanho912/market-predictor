# High Confidence Signal Report

Generated at: `2026-12-01T17:27:51.508410+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0148`, median `-0.0149`, brier `0.5658`, calibration_gap `0.6761`
- 5d: hit_rate `0.1250`, avg `-0.0182`, median `-0.0215`, brier `0.5658`, calibration_gap `0.6761`
- 10d: hit_rate `0.1250`, avg `-0.0176`, median `-0.0149`, brier `0.5654`, calibration_gap `0.6761`
- 20d: hit_rate `0.6250`, avg `0.0223`, median `0.0243`, brier `0.2697`, calibration_gap `0.1761`
- 60d: hit_rate `0.7500`, avg `0.0401`, median `0.0464`, brier `0.1936`, calibration_gap `0.0511`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1250`, avg `-0.0116`, median `-0.0101`, brier `0.5513`, calibration_gap `0.6656`
- 5d: hit_rate `0.1875`, avg `-0.0170`, median `-0.0215`, brier `0.5150`, calibration_gap `0.6031`
- 10d: hit_rate `0.1250`, avg `-0.0152`, median `-0.0141`, brier `0.5515`, calibration_gap `0.6656`
- 20d: hit_rate `0.4375`, avg `0.0049`, median `-0.0017`, brier `0.3718`, calibration_gap `0.3531`
- 60d: hit_rate `0.5625`, avg `0.0183`, median `0.0168`, brier `0.2979`, calibration_gap `0.2281`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.4500`, avg `0.0019`, median `-0.0027`, brier `0.2908`, calibration_gap `0.2130`
- 5d: hit_rate `0.5000`, avg `0.0030`, median `-0.0000`, brier `0.2759`, calibration_gap `0.1630`
- 10d: hit_rate `0.5500`, avg `0.0076`, median `0.0011`, brier `0.2554`, calibration_gap `0.1130`
- 20d: hit_rate `0.6000`, avg `0.0274`, median `0.0224`, brier `0.2486`, calibration_gap `0.0630`
- 60d: hit_rate `0.5000`, avg `0.0082`, median `0.0028`, brier `0.2810`, calibration_gap `0.1630`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `0.0043`, median `-0.0031`, brier `0.2899`, calibration_gap `0.2011`
- 5d: hit_rate `0.5000`, avg `-0.0003`, median `-0.0038`, brier `0.2737`, calibration_gap `0.1386`
- 10d: hit_rate `0.3125`, avg `-0.0090`, median `-0.0212`, brier `0.3220`, calibration_gap `0.3261`
- 20d: hit_rate `0.5625`, avg `0.0191`, median `0.0150`, brier `0.2471`, calibration_gap `0.0761`
- 60d: hit_rate `0.6250`, avg `0.0249`, median `0.0337`, brier `0.2316`, calibration_gap `0.0136`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
