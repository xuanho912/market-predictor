# High Confidence Signal Report

Generated at: `2026-12-11T12:01:09.059297+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.5000`, avg `0.0025`, median `-0.0004`, brier `0.3270`, calibration_gap `0.2613`
- 5d: hit_rate `0.6250`, avg `0.0093`, median `0.0153`, brier `0.2508`, calibration_gap `0.1363`
- 10d: hit_rate `0.6250`, avg `0.0194`, median `0.0291`, brier `0.2508`, calibration_gap `0.1363`
- 20d: hit_rate `0.5000`, avg `0.0125`, median `0.0056`, brier `0.3270`, calibration_gap `0.2613`
- 60d: hit_rate `0.7500`, avg `0.0426`, median `0.0391`, brier `0.1916`, calibration_gap `0.0113`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `0.0009`, median `-0.0010`, brier `0.3428`, calibration_gap `0.3089`
- 5d: hit_rate `0.5000`, avg `0.0053`, median `0.0011`, brier `0.3056`, calibration_gap `0.2464`
- 10d: hit_rate `0.5625`, avg `0.0052`, median `0.0104`, brier `0.2767`, calibration_gap `0.1839`
- 20d: hit_rate `0.4375`, avg `-0.0035`, median `-0.0008`, brier `0.3441`, calibration_gap `0.3089`
- 60d: hit_rate `0.8125`, avg `0.0454`, median `0.0667`, brier `0.1611`, calibration_gap `-0.0661`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `-0.0004`, median `0.0153`, brier `0.2489`, calibration_gap `0.0288`
- 5d: hit_rate `0.7500`, avg `0.0091`, median `0.0131`, brier `0.2145`, calibration_gap `-0.1587`
- 10d: hit_rate `0.7500`, avg `0.0134`, median `0.0219`, brier `0.2113`, calibration_gap `-0.1587`
- 20d: hit_rate `0.3750`, avg `-0.0166`, median `-0.0136`, brier `0.2810`, calibration_gap `0.2163`
- 60d: hit_rate `0.6875`, avg `0.0383`, median `0.0577`, brier `0.2228`, calibration_gap `-0.0962`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
