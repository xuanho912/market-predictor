# High Confidence Signal Report

Generated at: `2026-12-24T10:57:49.908224+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0107`, median `-0.0090`, brier `0.4383`, calibration_gap `0.5002`
- 5d: hit_rate `0.3750`, avg `-0.0067`, median `-0.0031`, brier `0.3737`, calibration_gap `0.3752`
- 10d: hit_rate `0.2500`, avg `-0.0106`, median `-0.0158`, brier `0.4383`, calibration_gap `0.5002`
- 20d: hit_rate `0.5000`, avg `-0.0119`, median `-0.0134`, brier `0.3138`, calibration_gap `0.2502`
- 60d: hit_rate `0.3750`, avg `-0.0276`, median `-0.0358`, brier `0.3741`, calibration_gap `0.3752`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0020`, median `-0.0077`, brier `0.3412`, calibration_gap `0.3036`
- 5d: hit_rate `0.5000`, avg `0.0004`, median `-0.0007`, brier `0.3090`, calibration_gap `0.2411`
- 10d: hit_rate `0.3125`, avg `-0.0012`, median `-0.0158`, brier `0.3998`, calibration_gap `0.4286`
- 20d: hit_rate `0.6250`, avg `-0.0001`, median `0.0161`, brier `0.2515`, calibration_gap `0.1161`
- 60d: hit_rate `0.5000`, avg `0.0005`, median `-0.0082`, brier `0.3109`, calibration_gap `0.2411`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.5167`, avg `-0.0012`, median `0.0004`, brier `0.2941`, calibration_gap `0.1797`
- 5d: hit_rate `0.5167`, avg `-0.0015`, median `0.0006`, brier `0.2871`, calibration_gap `0.1797`
- 10d: hit_rate `0.3500`, avg `-0.0001`, median `-0.0101`, brier `0.3619`, calibration_gap `0.3463`
- 20d: hit_rate `0.5667`, avg `0.0071`, median `0.0124`, brier `0.2655`, calibration_gap `0.1297`
- 60d: hit_rate `0.5667`, avg `0.0104`, median `0.0151`, brier `0.2749`, calibration_gap `0.1297`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0046`, median `0.0051`, brier `0.2188`, calibration_gap `-0.0558`
- 5d: hit_rate `0.5625`, avg `0.0056`, median `0.0057`, brier `0.2514`, calibration_gap `0.0692`
- 10d: hit_rate `0.6250`, avg `0.0154`, median `0.0178`, brier `0.2338`, calibration_gap `0.0067`
- 20d: hit_rate `0.6875`, avg `0.0335`, median `0.0220`, brier `0.2174`, calibration_gap `-0.0558`
- 60d: hit_rate `0.8125`, avg `0.0627`, median `0.0690`, brier `0.1848`, calibration_gap `-0.1808`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
