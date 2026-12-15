# High Confidence Signal Report

Generated at: `2026-12-15T15:41:34.095247+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0062`, median `-0.0045`, brier `0.5087`, calibration_gap `0.5639`
- 5d: hit_rate `0.1250`, avg `-0.0112`, median `-0.0077`, brier `0.5864`, calibration_gap `0.6889`
- 10d: hit_rate `0.5000`, avg `0.0053`, median `0.0005`, brier `0.3418`, calibration_gap `0.3139`
- 20d: hit_rate `0.7500`, avg `0.0058`, median `0.0074`, brier `0.2033`, calibration_gap `0.0639`
- 60d: hit_rate `1.0000`, avg `0.0658`, median `0.0619`, brier `0.0349`, calibration_gap `-0.1861`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0036`, median `-0.0026`, brier `0.3862`, calibration_gap `0.3665`
- 5d: hit_rate `0.3125`, avg `-0.0040`, median `-0.0070`, brier `0.4624`, calibration_gap `0.4915`
- 10d: hit_rate `0.3125`, avg `-0.0028`, median `-0.0020`, brier `0.4500`, calibration_gap `0.4915`
- 20d: hit_rate `0.7500`, avg `0.0112`, median `0.0074`, brier `0.1970`, calibration_gap `0.0540`
- 60d: hit_rate `1.0000`, avg `0.0644`, median `0.0619`, brier `0.0386`, calibration_gap `-0.1960`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.7500`, avg `0.0090`, median `0.0119`, brier `0.2164`, calibration_gap `-0.1489`
- 5d: hit_rate `0.6875`, avg `0.0220`, median `0.0181`, brier `0.2237`, calibration_gap `-0.0864`
- 10d: hit_rate `0.7500`, avg `0.0278`, median `0.0429`, brier `0.2110`, calibration_gap `-0.1489`
- 20d: hit_rate `0.5625`, avg `0.0259`, median `0.0113`, brier `0.2554`, calibration_gap `0.0386`
- 60d: hit_rate `0.8750`, avg `0.0848`, median `0.0918`, brier `0.1820`, calibration_gap `-0.2739`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
