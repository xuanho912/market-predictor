# High Confidence Signal Report

Generated at: `2026-12-21T21:07:32.959682+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.7500`, avg `0.0097`, median `0.0058`, brier `0.1869`, calibration_gap `-0.0284`
- 5d: hit_rate `0.3750`, avg `0.0061`, median `-0.0034`, brier `0.3548`, calibration_gap `0.3466`
- 10d: hit_rate `0.6250`, avg `0.0170`, median `0.0083`, brier `0.2426`, calibration_gap `0.0966`
- 20d: hit_rate `0.8750`, avg `0.0210`, median `0.0260`, brier `0.1333`, calibration_gap `-0.1534`
- 60d: hit_rate `0.7500`, avg `0.0477`, median `0.0268`, brier `0.1869`, calibration_gap `-0.0284`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `0.0001`, median `-0.0005`, brier `0.2878`, calibration_gap `0.2099`
- 5d: hit_rate `0.4375`, avg `-0.0005`, median `-0.0034`, brier `0.3227`, calibration_gap `0.2724`
- 10d: hit_rate `0.5000`, avg `0.0006`, median `0.0002`, brier `0.2914`, calibration_gap `0.2099`
- 20d: hit_rate `0.6875`, avg `0.0088`, median `0.0205`, brier `0.2113`, calibration_gap `0.0224`
- 60d: hit_rate `0.6875`, avg `0.0209`, median `0.0164`, brier `0.2130`, calibration_gap `0.0224`

### strong_signal_only
- sample_size: `80`
- 3d: hit_rate `0.4625`, avg `-0.0025`, median `-0.0035`, brier `0.2820`, calibration_gap `0.1925`
- 5d: hit_rate `0.4250`, avg `-0.0063`, median `-0.0051`, brier `0.2954`, calibration_gap `0.2300`
- 10d: hit_rate `0.3750`, avg `-0.0134`, median `-0.0143`, brier `0.3145`, calibration_gap `0.2800`
- 20d: hit_rate `0.4750`, avg `-0.0125`, median `-0.0030`, brier `0.2810`, calibration_gap `0.1800`
- 60d: hit_rate `0.5750`, avg `0.0003`, median `0.0087`, brier `0.2557`, calibration_gap `0.0800`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `-0.0032`, median `-0.0014`, brier `0.2602`, calibration_gap `0.1031`
- 5d: hit_rate `0.4375`, avg `-0.0012`, median `-0.0044`, brier `0.2754`, calibration_gap `0.1656`
- 10d: hit_rate `0.5000`, avg `-0.0106`, median `-0.0010`, brier `0.2638`, calibration_gap `0.1031`
- 20d: hit_rate `0.5000`, avg `0.0085`, median `0.0029`, brier `0.2626`, calibration_gap `0.1031`
- 60d: hit_rate `0.6250`, avg `0.0202`, median `0.0251`, brier `0.2385`, calibration_gap `-0.0219`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
