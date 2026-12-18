# High Confidence Signal Report

Generated at: `2026-12-18T17:46:05.272539+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0145`, median `-0.0135`, brier `0.4016`, calibration_gap `0.4758`
- 5d: hit_rate `0.0000`, avg `-0.0188`, median `-0.0194`, brier `0.5270`, calibration_gap `0.7258`
- 10d: hit_rate `0.3750`, avg `-0.0091`, median `-0.0082`, brier `0.3475`, calibration_gap `0.3508`
- 20d: hit_rate `0.8750`, avg `0.0273`, median `0.0296`, brier `0.1291`, calibration_gap `-0.1492`
- 60d: hit_rate `0.8750`, avg `0.0570`, median `0.0727`, brier `0.1291`, calibration_gap `-0.1492`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3125`, avg `-0.0063`, median `-0.0097`, brier `0.3751`, calibration_gap `0.4060`
- 5d: hit_rate `0.2500`, avg `-0.0078`, median `-0.0146`, brier `0.4118`, calibration_gap `0.4685`
- 10d: hit_rate `0.3125`, avg `-0.0021`, median `-0.0105`, brier `0.3748`, calibration_gap `0.4060`
- 20d: hit_rate `0.7500`, avg `0.0182`, median `0.0293`, brier `0.1860`, calibration_gap `-0.0315`
- 60d: hit_rate `0.6875`, avg `0.0403`, median `0.0380`, brier `0.2121`, calibration_gap `0.0310`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.3833`, avg `-0.0023`, median `-0.0053`, brier `0.3395`, calibration_gap `0.2943`
- 5d: hit_rate `0.3833`, avg `-0.0064`, median `-0.0079`, brier `0.3377`, calibration_gap `0.2943`
- 10d: hit_rate `0.4667`, avg `0.0005`, median `-0.0024`, brier `0.3012`, calibration_gap `0.2110`
- 20d: hit_rate `0.6167`, avg `0.0127`, median `0.0210`, brier `0.2393`, calibration_gap `0.0610`
- 60d: hit_rate `0.6333`, avg `0.0236`, median `0.0333`, brier `0.2419`, calibration_gap `0.0443`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0103`, median `0.0148`, brier `0.2212`, calibration_gap `-0.0764`
- 5d: hit_rate `0.6250`, avg `0.0093`, median `0.0119`, brier `0.2338`, calibration_gap `-0.0139`
- 10d: hit_rate `0.6250`, avg `0.0091`, median `0.0139`, brier `0.2334`, calibration_gap `-0.0139`
- 20d: hit_rate `0.6250`, avg `0.0243`, median `0.0404`, brier `0.2363`, calibration_gap `-0.0139`
- 60d: hit_rate `0.7500`, avg `0.0369`, median `0.0471`, brier `0.2093`, calibration_gap `-0.1389`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
