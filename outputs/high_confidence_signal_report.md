# High Confidence Signal Report

Generated at: `2026-12-22T03:53:09.726912+00:00`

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
- 3d: hit_rate `0.5000`, avg `0.0001`, median `-0.0005`, brier `0.2878`, calibration_gap `0.2098`
- 5d: hit_rate `0.4375`, avg `-0.0005`, median `-0.0034`, brier `0.3227`, calibration_gap `0.2723`
- 10d: hit_rate `0.5000`, avg `0.0006`, median `0.0002`, brier `0.2914`, calibration_gap `0.2098`
- 20d: hit_rate `0.6875`, avg `0.0088`, median `0.0205`, brier `0.2113`, calibration_gap `0.0223`
- 60d: hit_rate `0.6875`, avg `0.0209`, median `0.0164`, brier `0.2129`, calibration_gap `0.0223`

### strong_signal_only
- sample_size: `80`
- 3d: hit_rate `0.4625`, avg `-0.0025`, median `-0.0035`, brier `0.2819`, calibration_gap `0.1925`
- 5d: hit_rate `0.4250`, avg `-0.0063`, median `-0.0051`, brier `0.2953`, calibration_gap `0.2300`
- 10d: hit_rate `0.3750`, avg `-0.0134`, median `-0.0143`, brier `0.3144`, calibration_gap `0.2800`
- 20d: hit_rate `0.4750`, avg `-0.0125`, median `-0.0030`, brier `0.2810`, calibration_gap `0.1800`
- 60d: hit_rate `0.5750`, avg `0.0003`, median `0.0087`, brier `0.2557`, calibration_gap `0.0800`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `-0.0003`, median `0.0016`, brier `0.2461`, calibration_gap `0.0406`
- 5d: hit_rate `0.5000`, avg `0.0031`, median `-0.0007`, brier `0.2613`, calibration_gap `0.1031`
- 10d: hit_rate `0.5625`, avg `-0.0029`, median `0.0076`, brier `0.2497`, calibration_gap `0.0406`
- 20d: hit_rate `0.5625`, avg `0.0191`, median `0.0114`, brier `0.2485`, calibration_gap `0.0406`
- 60d: hit_rate `0.6875`, avg `0.0351`, median `0.0493`, brier `0.2244`, calibration_gap `-0.0844`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
