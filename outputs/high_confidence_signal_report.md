# High Confidence Signal Report

Generated at: `2026-12-08T14:55:55.961264+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.0000`, avg `-0.0147`, median `-0.0115`, brier `0.5943`, calibration_gap `0.7709`
- 5d: hit_rate `0.0000`, avg `-0.0258`, median `-0.0227`, brier `0.5943`, calibration_gap `0.7709`
- 10d: hit_rate `0.2500`, avg `-0.0131`, median `-0.0082`, brier `0.4632`, calibration_gap `0.5209`
- 20d: hit_rate `0.5000`, avg `0.0095`, median `0.0014`, brier `0.3207`, calibration_gap `0.2709`
- 60d: hit_rate `0.5000`, avg `0.0279`, median `0.0200`, brier `0.3207`, calibration_gap `0.2709`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.2500`, avg `-0.0109`, median `-0.0101`, brier `0.4554`, calibration_gap `0.5141`
- 5d: hit_rate `0.1875`, avg `-0.0185`, median `-0.0223`, brier `0.4876`, calibration_gap `0.5766`
- 10d: hit_rate `0.2500`, avg `-0.0105`, median `-0.0109`, brier `0.4539`, calibration_gap `0.5141`
- 20d: hit_rate `0.5625`, avg `0.0206`, median `0.0221`, brier `0.2863`, calibration_gap `0.2016`
- 60d: hit_rate `0.6875`, avg `0.0457`, median `0.0588`, brier `0.2222`, calibration_gap `0.0766`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.3125`, avg `-0.0095`, median `-0.0081`, brier `0.2998`, calibration_gap `0.2937`
- 5d: hit_rate `0.6250`, avg `-0.0004`, median `0.0022`, brier `0.2354`, calibration_gap `-0.0188`
- 10d: hit_rate `0.4375`, avg `0.0051`, median `-0.0126`, brier `0.2739`, calibration_gap `0.1687`
- 20d: hit_rate `0.4375`, avg `-0.0128`, median `-0.0162`, brier `0.2736`, calibration_gap `0.1687`
- 60d: hit_rate `0.3750`, avg `-0.0077`, median `-0.0408`, brier `0.2850`, calibration_gap `0.2312`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
