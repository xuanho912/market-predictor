# High Confidence Signal Report

Generated at: `2026-12-29T03:59:41.564458+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.6250`, avg `-0.0037`, median `0.0007`, brier `0.2479`, calibration_gap `0.1072`
- 5d: hit_rate `0.3750`, avg `-0.0079`, median `-0.0079`, brier `0.3579`, calibration_gap `0.3572`
- 10d: hit_rate `0.2500`, avg `-0.0091`, median `-0.0090`, brier `0.4197`, calibration_gap `0.4822`
- 20d: hit_rate `0.6250`, avg `0.0078`, median `0.0133`, brier `0.2456`, calibration_gap `0.1072`
- 60d: hit_rate `0.7500`, avg `0.0277`, median `0.0396`, brier `0.1865`, calibration_gap `-0.0178`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `-0.0034`, median `-0.0004`, brier `0.3017`, calibration_gap `0.2267`
- 5d: hit_rate `0.4375`, avg `-0.0064`, median `-0.0034`, brier `0.3286`, calibration_gap `0.2892`
- 10d: hit_rate `0.1250`, avg `-0.0158`, median `-0.0179`, brier `0.4699`, calibration_gap `0.6017`
- 20d: hit_rate `0.5000`, avg `-0.0080`, median `0.0014`, brier `0.2993`, calibration_gap `0.2267`
- 60d: hit_rate `0.5625`, avg `0.0033`, median `0.0138`, brier `0.2707`, calibration_gap `0.1642`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.5167`, avg `-0.0014`, median `0.0004`, brier `0.2795`, calibration_gap `0.1764`
- 5d: hit_rate `0.4667`, avg `-0.0047`, median `-0.0025`, brier `0.2950`, calibration_gap `0.2264`
- 10d: hit_rate `0.3500`, avg `-0.0032`, median `-0.0102`, brier `0.3507`, calibration_gap `0.3431`
- 20d: hit_rate `0.5500`, avg `0.0056`, median `0.0088`, brier `0.2702`, calibration_gap `0.1431`
- 60d: hit_rate `0.6167`, avg `0.0144`, median `0.0269`, brier `0.2475`, calibration_gap `0.0764`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0017`, median `-0.0019`, brier `0.2901`, calibration_gap `0.2144`
- 5d: hit_rate `0.3125`, avg `-0.0074`, median `-0.0135`, brier `0.3270`, calibration_gap `0.3394`
- 10d: hit_rate `0.4375`, avg `0.0010`, median `-0.0070`, brier `0.2908`, calibration_gap `0.2144`
- 20d: hit_rate `0.5625`, avg `0.0135`, median `0.0088`, brier `0.2546`, calibration_gap `0.0894`
- 60d: hit_rate `0.7500`, avg `0.0350`, median `0.0627`, brier `0.1986`, calibration_gap `-0.0981`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
