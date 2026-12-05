# High Confidence Signal Report

Generated at: `2026-12-05T03:56:15.779217+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0114`, median `-0.0149`, brier `0.4844`, calibration_gap `0.5488`
- 5d: hit_rate `0.2500`, avg `-0.0156`, median `-0.0215`, brier `0.4844`, calibration_gap `0.5488`
- 10d: hit_rate `0.0000`, avg `-0.0190`, median `-0.0149`, brier `0.6382`, calibration_gap `0.7988`
- 20d: hit_rate `0.6250`, avg `0.0223`, median `0.0243`, brier `0.2630`, calibration_gap `0.1738`
- 60d: hit_rate `0.8750`, avg `0.0506`, median `0.0506`, brier `0.1092`, calibration_gap `-0.0762`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0057`, median `-0.0101`, brier `0.4029`, calibration_gap `0.4076`
- 5d: hit_rate `0.3750`, avg `-0.0118`, median `-0.0205`, brier `0.4029`, calibration_gap `0.4076`
- 10d: hit_rate `0.1875`, avg `-0.0111`, median `-0.0124`, brier `0.5143`, calibration_gap `0.5951`
- 20d: hit_rate `0.6875`, avg `0.0183`, median `0.0180`, brier `0.2246`, calibration_gap `0.0951`
- 60d: hit_rate `0.8125`, avg `0.0395`, median `0.0419`, brier `0.1477`, calibration_gap `-0.0299`

### strong_signal_only
- sample_size: `40`
- 3d: hit_rate `0.4750`, avg `-0.0021`, median `-0.0015`, brier `0.3366`, calibration_gap `0.2882`
- 5d: hit_rate `0.4250`, avg `-0.0073`, median `-0.0118`, brier `0.3615`, calibration_gap `0.3382`
- 10d: hit_rate `0.3250`, avg `-0.0128`, median `-0.0102`, brier `0.4188`, calibration_gap `0.4382`
- 20d: hit_rate `0.5750`, avg `0.0109`, median `0.0180`, brier `0.2774`, calibration_gap `0.1882`
- 60d: hit_rate `0.8000`, avg `0.0487`, median `0.0571`, brier `0.1594`, calibration_gap `-0.0368`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `0.0000`, median `-0.0012`, brier `0.2779`, calibration_gap `0.1827`
- 5d: hit_rate `0.5000`, avg `-0.0024`, median `-0.0099`, brier `0.2638`, calibration_gap `0.1202`
- 10d: hit_rate `0.3750`, avg `0.0014`, median `-0.0141`, brier `0.2915`, calibration_gap `0.2452`
- 20d: hit_rate `0.5000`, avg `-0.0001`, median `0.0063`, brier `0.2651`, calibration_gap `0.1202`
- 60d: hit_rate `0.5625`, avg `0.0144`, median `0.0697`, brier `0.2510`, calibration_gap `0.0577`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
