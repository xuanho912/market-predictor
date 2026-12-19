# High Confidence Signal Report

Generated at: `2026-12-19T01:58:50.545158+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.7500`, avg `0.0086`, median `0.0112`, brier `0.2003`, calibration_gap `-0.1254`
- 5d: hit_rate `0.6250`, avg `0.0088`, median `0.0099`, brier `0.2323`, calibration_gap `-0.0004`
- 10d: hit_rate `0.6250`, avg `0.0191`, median `0.0176`, brier `0.2323`, calibration_gap `-0.0004`
- 20d: hit_rate `1.0000`, avg `0.0484`, median `0.0414`, brier `0.1410`, calibration_gap `-0.3754`
- 60d: hit_rate `0.8750`, avg `0.0931`, median `0.0982`, brier `0.1730`, calibration_gap `-0.2504`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0058`, median `0.0112`, brier `0.2169`, calibration_gap `-0.0707`
- 5d: hit_rate `0.6250`, avg `0.0083`, median `0.0130`, brier `0.2330`, calibration_gap `-0.0082`
- 10d: hit_rate `0.6250`, avg `0.0130`, median `0.0216`, brier `0.2330`, calibration_gap `-0.0082`
- 20d: hit_rate `0.8750`, avg `0.0417`, median `0.0414`, brier `0.1736`, calibration_gap `-0.2582`
- 60d: hit_rate `0.9375`, avg `0.0878`, median `0.0932`, brier `0.1630`, calibration_gap `-0.3207`

### strong_signal_only
- sample_size: `80`
- 3d: hit_rate `0.6625`, avg `0.0072`, median `0.0117`, brier `0.2363`, calibration_gap `-0.0997`
- 5d: hit_rate `0.6375`, avg `0.0088`, median `0.0100`, brier `0.2422`, calibration_gap `-0.0747`
- 10d: hit_rate `0.6250`, avg `0.0113`, median `0.0204`, brier `0.2496`, calibration_gap `-0.0622`
- 20d: hit_rate `0.7500`, avg `0.0316`, median `0.0350`, brier `0.2267`, calibration_gap `-0.1872`
- 60d: hit_rate `0.9000`, avg `0.0837`, median `0.0932`, brier `0.2064`, calibration_gap `-0.3372`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.7500`, avg `0.0147`, median `0.0205`, brier `0.2508`, calibration_gap `-0.2517`
- 5d: hit_rate `0.8125`, avg `0.0203`, median `0.0285`, brier `0.2523`, calibration_gap `-0.3142`
- 10d: hit_rate `0.8125`, avg `0.0314`, median `0.0362`, brier `0.2524`, calibration_gap `-0.3142`
- 20d: hit_rate `0.8750`, avg `0.0645`, median `0.0513`, brier `0.2539`, calibration_gap `-0.3767`
- 60d: hit_rate `1.0000`, avg `0.1374`, median `0.1309`, brier `0.2518`, calibration_gap `-0.5017`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
