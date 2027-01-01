# High Confidence Signal Report

Generated at: `2027-01-01T03:22:23.136725+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.6250`, avg `0.0001`, median `0.0050`, brier `0.2432`, calibration_gap `0.1078`
- 5d: hit_rate `0.5000`, avg `-0.0085`, median `-0.0029`, brier `0.3025`, calibration_gap `0.2328`
- 10d: hit_rate `0.2500`, avg `-0.0142`, median `-0.0166`, brier `0.4208`, calibration_gap `0.4828`
- 20d: hit_rate `0.3750`, avg `0.0006`, median `-0.0080`, brier `0.3615`, calibration_gap `0.3578`
- 60d: hit_rate `0.6250`, avg `0.0199`, median `0.0168`, brier `0.2452`, calibration_gap `0.1078`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `-0.0033`, median `-0.0010`, brier `0.2982`, calibration_gap `0.2262`
- 5d: hit_rate `0.4375`, avg `-0.0078`, median `-0.0045`, brier `0.3284`, calibration_gap `0.2887`
- 10d: hit_rate `0.2500`, avg `-0.0164`, median `-0.0181`, brier `0.4141`, calibration_gap `0.4762`
- 20d: hit_rate `0.5000`, avg `0.0052`, median `0.0028`, brier `0.3030`, calibration_gap `0.2262`
- 60d: hit_rate `0.6250`, avg `0.0212`, median `0.0348`, brier `0.2444`, calibration_gap `0.1012`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0061`, median `0.0030`, brier `0.2518`, calibration_gap `0.0413`
- 5d: hit_rate `0.5625`, avg `0.0019`, median `0.0038`, brier `0.2509`, calibration_gap `0.0413`
- 10d: hit_rate `0.5625`, avg `0.0025`, median `0.0062`, brier `0.2484`, calibration_gap `0.0413`
- 20d: hit_rate `0.6875`, avg `0.0258`, median `0.0304`, brier `0.2207`, calibration_gap `-0.0837`
- 60d: hit_rate `0.6875`, avg `0.0435`, median `0.0471`, brier `0.2204`, calibration_gap `-0.0837`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
