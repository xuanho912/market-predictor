# High Confidence Signal Report

Generated at: `2026-12-02T17:02:52.735304+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0099`, median `-0.0097`, brier `0.5617`, calibration_gap `0.6708`
- 5d: hit_rate `0.2500`, avg `-0.0128`, median `-0.0166`, brier `0.4891`, calibration_gap `0.5458`
- 10d: hit_rate `0.1250`, avg `-0.0153`, median `-0.0110`, brier `0.5598`, calibration_gap `0.6708`
- 20d: hit_rate `0.3750`, avg `0.0076`, median `-0.0017`, brier `0.4128`, calibration_gap `0.4208`
- 60d: hit_rate `0.5000`, avg `0.0182`, median `-0.0020`, brier `0.3411`, calibration_gap `0.2958`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1250`, avg `-0.0138`, median `-0.0115`, brier `0.5447`, calibration_gap `0.6593`
- 5d: hit_rate `0.2500`, avg `-0.0177`, median `-0.0215`, brier `0.4759`, calibration_gap `0.5343`
- 10d: hit_rate `0.1250`, avg `-0.0133`, median `-0.0124`, brier `0.5447`, calibration_gap `0.6593`
- 20d: hit_rate `0.4375`, avg `0.0062`, median `-0.0017`, brier `0.3689`, calibration_gap `0.3468`
- 60d: hit_rate `0.5000`, avg `0.0076`, median `-0.0096`, brier `0.3309`, calibration_gap `0.2843`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0103`, median `0.0216`, brier `0.2538`, calibration_gap `0.0715`
- 5d: hit_rate `0.6250`, avg `0.0135`, median `0.0239`, brier `0.2402`, calibration_gap `0.0090`
- 10d: hit_rate `0.5000`, avg `0.0159`, median `0.0005`, brier `0.2749`, calibration_gap `0.1340`
- 20d: hit_rate `0.5625`, avg `0.0278`, median `0.0371`, brier `0.2544`, calibration_gap `0.0715`
- 60d: hit_rate `0.6250`, avg `0.0379`, median `0.0637`, brier `0.2368`, calibration_gap `0.0090`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
