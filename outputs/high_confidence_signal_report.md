# High Confidence Signal Report

Generated at: `2026-12-17T10:34:26.396525+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0131`, median `-0.0068`, brier `0.5651`, calibration_gap `0.6752`
- 5d: hit_rate `0.0000`, avg `-0.0144`, median `-0.0099`, brier `0.6404`, calibration_gap `0.8002`
- 10d: hit_rate `0.3750`, avg `-0.0018`, median `-0.0016`, brier `0.4107`, calibration_gap `0.4252`
- 20d: hit_rate `0.6250`, avg `0.0010`, median `0.0049`, brier `0.2661`, calibration_gap `0.1752`
- 60d: hit_rate `1.0000`, avg `0.0642`, median `0.0619`, brier `0.0401`, calibration_gap `-0.1998`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0042`, median `-0.0045`, brier `0.4123`, calibration_gap `0.4128`
- 5d: hit_rate `0.2500`, avg `-0.0067`, median `-0.0077`, brier `0.4841`, calibration_gap `0.5378`
- 10d: hit_rate `0.3125`, avg `-0.0018`, median `-0.0020`, brier `0.4388`, calibration_gap `0.4753`
- 20d: hit_rate `0.6875`, avg `0.0091`, median `0.0049`, brier `0.2269`, calibration_gap `0.1003`
- 60d: hit_rate `1.0000`, avg `0.0648`, median `0.0619`, brier `0.0453`, calibration_gap `-0.2122`

### strong_signal_only
- sample_size: `20`
- 3d: hit_rate `0.5500`, avg `0.0052`, median `0.0037`, brier `0.2569`, calibration_gap `0.0840`
- 5d: hit_rate `0.7000`, avg `0.0125`, median `0.0126`, brier `0.2237`, calibration_gap `-0.0660`
- 10d: hit_rate `0.6500`, avg `0.0209`, median `0.0205`, brier `0.2349`, calibration_gap `-0.0160`
- 20d: hit_rate `0.7000`, avg `0.0148`, median `0.0241`, brier `0.2174`, calibration_gap `-0.0660`
- 60d: hit_rate `0.8500`, avg `0.0416`, median `0.0661`, brier `0.1730`, calibration_gap `-0.2160`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0071`, median `-0.0067`, brier `0.2692`, calibration_gap `0.1407`
- 5d: hit_rate `0.6250`, avg `0.0143`, median `0.0063`, brier `0.2410`, calibration_gap `-0.0468`
- 10d: hit_rate `0.6875`, avg `0.0150`, median `0.0093`, brier `0.2273`, calibration_gap `-0.1093`
- 20d: hit_rate `0.3750`, avg `-0.0062`, median `-0.0145`, brier `0.2746`, calibration_gap `0.2032`
- 60d: hit_rate `0.6250`, avg `0.0169`, median `0.0385`, brier `0.2358`, calibration_gap `-0.0468`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
