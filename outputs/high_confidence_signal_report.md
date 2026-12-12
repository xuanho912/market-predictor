# High Confidence Signal Report

Generated at: `2026-12-12T12:18:12.437826+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.2500`, avg `-0.0077`, median `-0.0053`, brier `0.4088`, calibration_gap `0.4647`
- 5d: hit_rate `0.0000`, avg `-0.0198`, median `-0.0226`, brier `0.5109`, calibration_gap `0.7147`
- 10d: hit_rate `0.6250`, avg `0.0024`, median `0.0034`, brier `0.2415`, calibration_gap `0.0897`
- 20d: hit_rate `0.6250`, avg `0.0000`, median `0.0027`, brier `0.2468`, calibration_gap `0.0897`
- 60d: hit_rate `1.0000`, avg `0.0734`, median `0.0730`, brier `0.0814`, calibration_gap `-0.2853`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0036`, median `-0.0046`, brier `0.3491`, calibration_gap `0.3300`
- 5d: hit_rate `0.1875`, avg `-0.0109`, median `-0.0079`, brier `0.4249`, calibration_gap `0.5175`
- 10d: hit_rate `0.5625`, avg `0.0030`, median `0.0022`, brier `0.2655`, calibration_gap `0.1425`
- 20d: hit_rate `0.6875`, avg `0.0110`, median `0.0079`, brier `0.2193`, calibration_gap `0.0175`
- 60d: hit_rate `0.9375`, avg `0.0620`, median `0.0729`, brier `0.1104`, calibration_gap `-0.2325`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5000`, avg `0.0050`, median `0.0021`, brier `0.2558`, calibration_gap `0.0726`
- 5d: hit_rate `0.6875`, avg `0.0135`, median `0.0056`, brier `0.2303`, calibration_gap `-0.1149`
- 10d: hit_rate `0.6250`, avg `0.0118`, median `0.0132`, brier `0.2383`, calibration_gap `-0.0524`
- 20d: hit_rate `0.3750`, avg `0.0026`, median `-0.0040`, brier `0.2735`, calibration_gap `0.1976`
- 60d: hit_rate `0.8125`, avg `0.0682`, median `0.0873`, brier `0.2093`, calibration_gap `-0.2399`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
