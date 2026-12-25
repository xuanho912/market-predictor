# High Confidence Signal Report

Generated at: `2026-12-25T01:52:07.562029+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `1.0000`, avg `0.0175`, median `0.0153`, brier `0.1106`, calibration_gap `-0.3324`
- 5d: hit_rate `0.7500`, avg `0.0123`, median `0.0125`, brier `0.1931`, calibration_gap `-0.0824`
- 10d: hit_rate `0.8750`, avg `0.0171`, median `0.0084`, brier `0.1566`, calibration_gap `-0.2074`
- 20d: hit_rate `1.0000`, avg `0.0385`, median `0.0265`, brier `0.1106`, calibration_gap `-0.3324`
- 60d: hit_rate `1.0000`, avg `0.0811`, median `0.0837`, brier `0.1106`, calibration_gap `-0.3324`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.9375`, avg `0.0159`, median `0.0127`, brier `0.1357`, calibration_gap `-0.2780`
- 5d: hit_rate `0.8750`, avg `0.0183`, median `0.0134`, brier `0.1573`, calibration_gap `-0.2155`
- 10d: hit_rate `0.8750`, avg `0.0244`, median `0.0216`, brier `0.1587`, calibration_gap `-0.2155`
- 20d: hit_rate `1.0000`, avg `0.0417`, median `0.0328`, brier `0.1160`, calibration_gap `-0.3405`
- 60d: hit_rate `1.0000`, avg `0.0864`, median `0.0872`, brier `0.1160`, calibration_gap `-0.3405`

### strong_signal_only
- sample_size: `80`
- 3d: hit_rate `0.7625`, avg `0.0110`, median `0.0124`, brier `0.2095`, calibration_gap `-0.1790`
- 5d: hit_rate `0.7250`, avg `0.0139`, median `0.0143`, brier `0.2175`, calibration_gap `-0.1415`
- 10d: hit_rate `0.7500`, avg `0.0206`, median `0.0178`, brier `0.2129`, calibration_gap `-0.1665`
- 20d: hit_rate `0.8125`, avg `0.0405`, median `0.0378`, brier `0.1976`, calibration_gap `-0.2290`
- 60d: hit_rate `0.8375`, avg `0.0783`, median `0.0996`, brier `0.1942`, calibration_gap `-0.2540`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.8125`, avg `0.0190`, median `0.0262`, brier `0.2302`, calibration_gap `-0.2803`
- 5d: hit_rate `0.8125`, avg `0.0227`, median `0.0233`, brier `0.2302`, calibration_gap `-0.2803`
- 10d: hit_rate `0.7500`, avg `0.0321`, median `0.0522`, brier `0.2352`, calibration_gap `-0.2178`
- 20d: hit_rate `0.8125`, avg `0.0511`, median `0.0514`, brier `0.2334`, calibration_gap `-0.2803`
- 60d: hit_rate `0.7500`, avg `0.0835`, median `0.0954`, brier `0.2403`, calibration_gap `-0.2178`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
