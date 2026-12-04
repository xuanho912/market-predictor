# High Confidence Signal Report

Generated at: `2026-12-04T20:54:29.806939+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0114`, median `-0.0149`, brier `0.4844`, calibration_gap `0.5484`
- 5d: hit_rate `0.2500`, avg `-0.0156`, median `-0.0215`, brier `0.4844`, calibration_gap `0.5484`
- 10d: hit_rate `0.0000`, avg `-0.0190`, median `-0.0149`, brier `0.6376`, calibration_gap `0.7984`
- 20d: hit_rate `0.6250`, avg `0.0223`, median `0.0243`, brier `0.2626`, calibration_gap `0.1734`
- 60d: hit_rate `0.8750`, avg `0.0506`, median `0.0506`, brier `0.1094`, calibration_gap `-0.0766`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0059`, median `-0.0101`, brier `0.4029`, calibration_gap `0.4073`
- 5d: hit_rate `0.3750`, avg `-0.0129`, median `-0.0205`, brier `0.4029`, calibration_gap `0.4073`
- 10d: hit_rate `0.1875`, avg `-0.0122`, median `-0.0124`, brier `0.5137`, calibration_gap `0.5948`
- 20d: hit_rate `0.6875`, avg `0.0193`, median `0.0180`, brier `0.2244`, calibration_gap `0.0948`
- 60d: hit_rate `0.8125`, avg `0.0400`, median `0.0439`, brier `0.1478`, calibration_gap `-0.0302`

### strong_signal_only
- sample_size: `40`
- 3d: hit_rate `0.4750`, avg `-0.0021`, median `-0.0015`, brier `0.3366`, calibration_gap `0.2882`
- 5d: hit_rate `0.4250`, avg `-0.0073`, median `-0.0118`, brier `0.3615`, calibration_gap `0.3382`
- 10d: hit_rate `0.3250`, avg `-0.0128`, median `-0.0102`, brier `0.4186`, calibration_gap `0.4382`
- 20d: hit_rate `0.5750`, avg `0.0109`, median `0.0180`, brier `0.2773`, calibration_gap `0.1882`
- 60d: hit_rate `0.8000`, avg `0.0487`, median `0.0571`, brier `0.1594`, calibration_gap `-0.0368`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `0.0005`, median `-0.0012`, brier `0.2784`, calibration_gap `0.1832`
- 5d: hit_rate `0.5000`, avg `-0.0010`, median `-0.0035`, brier `0.2642`, calibration_gap `0.1207`
- 10d: hit_rate `0.3125`, avg `-0.0036`, median `-0.0182`, brier `0.3088`, calibration_gap `0.3082`
- 20d: hit_rate `0.5000`, avg `-0.0029`, median `-0.0036`, brier `0.2652`, calibration_gap `0.1207`
- 60d: hit_rate `0.5625`, avg `0.0096`, median `0.0697`, brier `0.2507`, calibration_gap `0.0582`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
