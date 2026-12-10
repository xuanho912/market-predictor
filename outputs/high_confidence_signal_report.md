# High Confidence Signal Report

Generated at: `2026-12-10T10:54:38.361461+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.0000`, avg `-0.0145`, median `-0.0131`, brier `0.5579`, calibration_gap `0.7469`
- 5d: hit_rate `0.0000`, avg `-0.0229`, median `-0.0218`, brier `0.5579`, calibration_gap `0.7469`
- 10d: hit_rate `0.3750`, avg `-0.0029`, median `-0.0038`, brier `0.3756`, calibration_gap `0.3719`
- 20d: hit_rate `0.5000`, avg `0.0060`, median `0.0063`, brier `0.3136`, calibration_gap `0.2469`
- 60d: hit_rate `0.5000`, avg `0.0277`, median `0.0215`, brier `0.3136`, calibration_gap `0.2469`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1875`, avg `-0.0125`, median `-0.0101`, brier `0.4604`, calibration_gap `0.5526`
- 5d: hit_rate `0.1250`, avg `-0.0188`, median `-0.0191`, brier `0.4891`, calibration_gap `0.6151`
- 10d: hit_rate `0.4375`, avg `-0.0023`, median `-0.0035`, brier `0.3405`, calibration_gap `0.3026`
- 20d: hit_rate `0.4375`, avg `0.0040`, median `-0.0063`, brier `0.3389`, calibration_gap `0.3026`
- 60d: hit_rate `0.6250`, avg `0.0338`, median `0.0637`, brier `0.2511`, calibration_gap `0.1151`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.2000`, avg `-0.0099`, median `-0.0094`, brier `0.4181`, calibration_gap `0.5055`
- 5d: hit_rate `0.2000`, avg `-0.0145`, median `-0.0166`, brier `0.4148`, calibration_gap `0.5055`
- 10d: hit_rate `0.4500`, avg `-0.0052`, median `-0.0080`, brier `0.3095`, calibration_gap `0.2555`
- 20d: hit_rate `0.7500`, avg `0.0158`, median `0.0222`, brier `0.1893`, calibration_gap `-0.0445`
- 60d: hit_rate `0.7500`, avg `0.0468`, median `0.0686`, brier `0.1936`, calibration_gap `-0.0445`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `0.0011`, median `-0.0015`, brier `0.2577`, calibration_gap `0.0987`
- 5d: hit_rate `0.6875`, avg `0.0087`, median `0.0054`, brier `0.2250`, calibration_gap `-0.0888`
- 10d: hit_rate `0.5000`, avg `-0.0003`, median `0.0008`, brier `0.2614`, calibration_gap `0.0987`
- 20d: hit_rate `0.4375`, avg `-0.0119`, median `-0.0076`, brier `0.2711`, calibration_gap `0.1612`
- 60d: hit_rate `0.6250`, avg `0.0175`, median `0.0405`, brier `0.2347`, calibration_gap `-0.0263`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
