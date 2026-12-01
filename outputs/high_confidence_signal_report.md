# High Confidence Signal Report

Generated at: `2026-12-01T11:18:13.335175+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0095`, median `-0.0097`, brier `0.5407`, calibration_gap `0.6529`
- 5d: hit_rate `0.5000`, avg `-0.0069`, median `-0.0020`, brier `0.3266`, calibration_gap `0.2779`
- 10d: hit_rate `0.2500`, avg `-0.0092`, median `-0.0105`, brier `0.4753`, calibration_gap `0.5279`
- 20d: hit_rate `0.2500`, avg `-0.0087`, median `-0.0227`, brier `0.4766`, calibration_gap `0.5279`
- 60d: hit_rate `0.1250`, avg `-0.0293`, median `-0.0510`, brier `0.5414`, calibration_gap `0.6529`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.2500`, avg `-0.0058`, median `-0.0090`, brier `0.4538`, calibration_gap `0.5093`
- 5d: hit_rate `0.5625`, avg `-0.0040`, median `0.0011`, brier `0.2855`, calibration_gap `0.1968`
- 10d: hit_rate `0.1875`, avg `-0.0100`, median `-0.0126`, brier `0.4830`, calibration_gap `0.5718`
- 20d: hit_rate `0.4375`, avg `-0.0022`, median `-0.0070`, brier `0.3633`, calibration_gap `0.3218`
- 60d: hit_rate `0.2500`, avg `-0.0236`, median `-0.0490`, brier `0.4570`, calibration_gap `0.5093`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0116`, median `0.0095`, brier `0.2296`, calibration_gap `-0.1023`
- 5d: hit_rate `0.8125`, avg `0.0220`, median `0.0212`, brier `0.2071`, calibration_gap `-0.2273`
- 10d: hit_rate `0.8750`, avg `0.0404`, median `0.0336`, brier `0.1930`, calibration_gap `-0.2898`
- 20d: hit_rate `0.6875`, avg `0.0398`, median `0.0494`, brier `0.2244`, calibration_gap `-0.1023`
- 60d: hit_rate `0.6875`, avg `0.0354`, median `0.0516`, brier `0.2223`, calibration_gap `-0.1023`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
