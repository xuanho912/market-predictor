# High Confidence Signal Report

Generated at: `2026-12-08T02:13:36.736329+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0135`, median `-0.0098`, brier `0.4656`, calibration_gap `0.5942`
- 5d: hit_rate `0.0000`, avg `-0.0205`, median `-0.0223`, brier `0.5176`, calibration_gap `0.7192`
- 10d: hit_rate `0.1250`, avg `-0.0175`, median `-0.0194`, brier `0.4656`, calibration_gap `0.5942`
- 20d: hit_rate `1.0000`, avg `0.0480`, median `0.0386`, brier `0.0792`, calibration_gap `-0.2808`
- 60d: hit_rate `1.0000`, avg `0.1042`, median `0.0960`, brier `0.0792`, calibration_gap `-0.2808`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0054`, median `-0.0048`, brier `0.3528`, calibration_gap `0.3258`
- 5d: hit_rate `0.1250`, avg `-0.0117`, median `-0.0157`, brier `0.4459`, calibration_gap `0.5758`
- 10d: hit_rate `0.3750`, avg `-0.0049`, median `-0.0084`, brier `0.3523`, calibration_gap `0.3258`
- 20d: hit_rate `0.9375`, avg `0.0461`, median `0.0414`, brier `0.1122`, calibration_gap `-0.2367`
- 60d: hit_rate `0.9375`, avg `0.1005`, median `0.1040`, brier `0.1131`, calibration_gap `-0.2367`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.5500`, avg `0.0085`, median `0.0018`, brier `0.2392`, calibration_gap `-0.0032`
- 5d: hit_rate `0.6000`, avg `0.0125`, median `0.0182`, brier `0.2367`, calibration_gap `-0.0532`
- 10d: hit_rate `0.6000`, avg `0.0231`, median `0.0239`, brier `0.2364`, calibration_gap `-0.0532`
- 20d: hit_rate `0.9000`, avg `0.0595`, median `0.0756`, brier `0.2124`, calibration_gap `-0.3532`
- 60d: hit_rate `1.0000`, avg `0.1281`, median `0.1319`, brier `0.2064`, calibration_gap `-0.4532`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0073`, median `0.0162`, brier `0.2590`, calibration_gap `-0.1983`
- 5d: hit_rate `0.6875`, avg `0.0227`, median `0.0204`, brier `0.2590`, calibration_gap `-0.1983`
- 10d: hit_rate `0.7500`, avg `0.0472`, median `0.0610`, brier `0.2585`, calibration_gap `-0.2608`
- 20d: hit_rate `1.0000`, avg `0.1018`, median `0.1054`, brier `0.2616`, calibration_gap `-0.5108`
- 60d: hit_rate `1.0000`, avg `0.2043`, median `0.2137`, brier `0.2616`, calibration_gap `-0.5108`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
