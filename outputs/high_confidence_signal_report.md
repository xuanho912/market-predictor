# High Confidence Signal Report

Generated at: `2026-12-18T10:04:24.528737+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0141`, median `-0.0130`, brier `0.4562`, calibration_gap `0.5202`
- 5d: hit_rate `0.0000`, avg `-0.0196`, median `-0.0179`, brier `0.5932`, calibration_gap `0.7702`
- 10d: hit_rate `0.6250`, avg `-0.0026`, median `0.0036`, brier `0.2532`, calibration_gap `0.1452`
- 20d: hit_rate `0.8750`, avg `0.0127`, median `0.0109`, brier `0.1207`, calibration_gap `-0.1048`
- 60d: hit_rate `1.0000`, avg `0.0586`, median `0.0621`, brier `0.0528`, calibration_gap `-0.2298`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.1875`, avg `-0.0092`, median `-0.0092`, brier `0.4794`, calibration_gap `0.5736`
- 5d: hit_rate `0.0625`, avg `-0.0164`, median `-0.0179`, brier `0.5485`, calibration_gap `0.6986`
- 10d: hit_rate `0.4375`, avg `-0.0036`, median `-0.0041`, brier `0.3471`, calibration_gap `0.3236`
- 20d: hit_rate `0.7500`, avg `0.0118`, median `0.0122`, brier `0.1865`, calibration_gap `0.0111`
- 60d: hit_rate `0.8125`, avg `0.0490`, median `0.0628`, brier `0.1526`, calibration_gap `-0.0514`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0033`, median `0.0056`, brier `0.2504`, calibration_gap `0.0555`
- 5d: hit_rate `0.6875`, avg `0.0019`, median `0.0062`, brier `0.2195`, calibration_gap `-0.0695`
- 10d: hit_rate `0.5625`, avg `0.0084`, median `0.0121`, brier `0.2481`, calibration_gap `0.0555`
- 20d: hit_rate `0.6875`, avg `0.0200`, median `0.0235`, brier `0.2214`, calibration_gap `-0.0695`
- 60d: hit_rate `0.5625`, avg `-0.0122`, median `0.0333`, brier `0.2484`, calibration_gap `0.0555`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
