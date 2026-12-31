# High Confidence Signal Report

Generated at: `2026-12-31T01:27:37.342694+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.3750`, avg `-0.0093`, median `-0.0097`, brier `0.3034`, calibration_gap `0.2801`
- 5d: hit_rate `0.1250`, avg `-0.0161`, median `-0.0201`, brier `0.3926`, calibration_gap `0.5301`
- 10d: hit_rate `0.2500`, avg `-0.0280`, median `-0.0076`, brier `0.3568`, calibration_gap `0.4051`
- 20d: hit_rate `0.5000`, avg `-0.0082`, median `-0.0160`, brier `0.2685`, calibration_gap `0.1551`
- 60d: hit_rate `0.6250`, avg `0.0183`, median `0.0160`, brier `0.2494`, calibration_gap `0.0301`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `-0.0017`, median `-0.0015`, brier `0.2688`, calibration_gap `0.1439`
- 5d: hit_rate `0.3750`, avg `-0.0069`, median `-0.0092`, brier `0.3131`, calibration_gap `0.2689`
- 10d: hit_rate `0.3125`, avg `-0.0256`, median `-0.0076`, brier `0.3296`, calibration_gap `0.3314`
- 20d: hit_rate `0.5000`, avg `-0.0046`, median `-0.0104`, brier `0.2683`, calibration_gap `0.1439`
- 60d: hit_rate `0.6875`, avg `0.0230`, median `0.0197`, brier `0.2246`, calibration_gap `-0.0436`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.8000`, avg `0.0114`, median `0.0133`, brier `0.2167`, calibration_gap `-0.2127`
- 5d: hit_rate `0.7167`, avg `0.0136`, median `0.0143`, brier `0.2393`, calibration_gap `-0.1294`
- 10d: hit_rate `0.6667`, avg `0.0149`, median `0.0202`, brier `0.2485`, calibration_gap `-0.0794`
- 20d: hit_rate `0.7167`, avg `0.0361`, median `0.0461`, brier `0.2318`, calibration_gap `-0.1294`
- 60d: hit_rate `0.8667`, avg `0.0928`, median `0.0968`, brier `0.2000`, calibration_gap `-0.2794`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.9375`, avg `0.0215`, median `0.0215`, brier `0.2338`, calibration_gap `-0.4198`
- 5d: hit_rate `0.9375`, avg `0.0255`, median `0.0234`, brier `0.2363`, calibration_gap `-0.4198`
- 10d: hit_rate `0.8750`, avg `0.0465`, median `0.0601`, brier `0.2378`, calibration_gap `-0.3573`
- 20d: hit_rate `0.8750`, avg `0.0716`, median `0.0753`, brier `0.2378`, calibration_gap `-0.3573`
- 60d: hit_rate `0.8750`, avg `0.1345`, median `0.1594`, brier `0.2365`, calibration_gap `-0.3573`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
