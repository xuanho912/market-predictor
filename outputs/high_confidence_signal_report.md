# High Confidence Signal Report

Generated at: `2026-12-15T23:51:32.208236+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.3750`, avg `-0.0045`, median `-0.0027`, brier `0.4265`, calibration_gap `0.4336`
- 5d: hit_rate `0.2500`, avg `-0.0054`, median `-0.0070`, brier `0.5027`, calibration_gap `0.5586`
- 10d: hit_rate `0.3750`, avg `-0.0008`, median `-0.0016`, brier `0.4129`, calibration_gap `0.4336`
- 20d: hit_rate `0.6250`, avg `0.0058`, median `0.0153`, brier `0.2770`, calibration_gap `0.1836`
- 60d: hit_rate `1.0000`, avg `0.0701`, median `0.0703`, brier `0.0368`, calibration_gap `-0.1914`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `-0.0024`, median `0.0007`, brier `0.3433`, calibration_gap `0.2998`
- 5d: hit_rate `0.3750`, avg `-0.0042`, median `-0.0064`, brier `0.4180`, calibration_gap `0.4248`
- 10d: hit_rate `0.3750`, avg `-0.0026`, median `-0.0017`, brier `0.4101`, calibration_gap `0.4248`
- 20d: hit_rate `0.7500`, avg `0.0130`, median `0.0156`, brier `0.1963`, calibration_gap `0.0498`
- 60d: hit_rate `0.9375`, avg `0.0604`, median `0.0679`, brier `0.0764`, calibration_gap `-0.1377`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0082`, median `0.0119`, brier `0.2177`, calibration_gap `-0.0738`
- 5d: hit_rate `0.6875`, avg `0.0225`, median `0.0271`, brier `0.2205`, calibration_gap `-0.0738`
- 10d: hit_rate `0.7500`, avg `0.0230`, median `0.0413`, brier `0.2047`, calibration_gap `-0.1363`
- 20d: hit_rate `0.5000`, avg `0.0125`, median `0.0017`, brier `0.2650`, calibration_gap `0.1137`
- 60d: hit_rate `0.8750`, avg `0.0883`, median `0.1048`, brier `0.1737`, calibration_gap `-0.2613`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
