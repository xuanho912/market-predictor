# High Confidence Signal Report

Generated at: `2026-12-23T11:12:04.084248+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_useful_proxy`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.8750`, avg `0.0161`, median `0.0127`, brier `0.1571`, calibration_gap `-0.2181`
- 5d: hit_rate `1.0000`, avg `0.0212`, median `0.0166`, brier `0.1177`, calibration_gap `-0.3431`
- 10d: hit_rate `0.7500`, avg `0.0235`, median `0.0131`, brier `0.1984`, calibration_gap `-0.0931`
- 20d: hit_rate `1.0000`, avg `0.0363`, median `0.0300`, brier `0.1177`, calibration_gap `-0.3431`
- 60d: hit_rate `1.0000`, avg `0.0850`, median `0.0851`, brier `0.1177`, calibration_gap `-0.3431`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.9375`, avg `0.0169`, median `0.0153`, brier `0.1435`, calibration_gap `-0.2892`
- 5d: hit_rate `0.8750`, avg `0.0197`, median `0.0171`, brier `0.1589`, calibration_gap `-0.2267`
- 10d: hit_rate `0.8750`, avg `0.0250`, median `0.0216`, brier `0.1642`, calibration_gap `-0.2267`
- 20d: hit_rate `1.0000`, avg `0.0440`, median `0.0328`, brier `0.1238`, calibration_gap `-0.3517`
- 60d: hit_rate `1.0000`, avg `0.0857`, median `0.0872`, brier `0.1238`, calibration_gap `-0.3517`

### strong_signal_only
- sample_size: `80`
- 3d: hit_rate `0.8000`, avg `0.0103`, median `0.0121`, brier `0.2172`, calibration_gap `-0.2411`
- 5d: hit_rate `0.6875`, avg `0.0127`, median `0.0134`, brier `0.2255`, calibration_gap `-0.1286`
- 10d: hit_rate `0.7125`, avg `0.0183`, median `0.0182`, brier `0.2239`, calibration_gap `-0.1536`
- 20d: hit_rate `0.8750`, avg `0.0458`, median `0.0404`, brier `0.2032`, calibration_gap `-0.3161`
- 60d: hit_rate `0.9125`, avg `0.0899`, median `0.1007`, brier `0.2009`, calibration_gap `-0.3536`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.8125`, avg `0.0099`, median `0.0099`, brier `0.2491`, calibration_gap `-0.3065`
- 5d: hit_rate `0.6875`, avg `0.0088`, median `0.0123`, brier `0.2489`, calibration_gap `-0.1815`
- 10d: hit_rate `0.6250`, avg `0.0130`, median `0.0214`, brier `0.2478`, calibration_gap `-0.1190`
- 20d: hit_rate `0.7500`, avg `0.0387`, median `0.0390`, brier `0.2472`, calibration_gap `-0.2440`
- 60d: hit_rate `0.7500`, avg `0.0755`, median `0.0664`, brier `0.2442`, calibration_gap `-0.2440`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
