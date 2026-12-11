# High Confidence Signal Report

Generated at: `2026-12-11T20:08:04.107155+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0104`, median `-0.0053`, brier `0.4575`, calibration_gap `0.5882`
- 5d: hit_rate `0.0000`, avg `-0.0197`, median `-0.0226`, brier `0.5087`, calibration_gap `0.7132`
- 10d: hit_rate `0.5000`, avg `0.0012`, median `0.0004`, brier `0.2929`, calibration_gap `0.2132`
- 20d: hit_rate `0.6250`, avg `-0.0012`, median `0.0027`, brier `0.2457`, calibration_gap `0.0882`
- 60d: hit_rate `1.0000`, avg `0.0711`, median `0.0730`, brier `0.0823`, calibration_gap `-0.2868`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0036`, median `-0.0046`, brier `0.3477`, calibration_gap `0.3288`
- 5d: hit_rate `0.1875`, avg `-0.0109`, median `-0.0079`, brier `0.4235`, calibration_gap `0.5163`
- 10d: hit_rate `0.5625`, avg `0.0030`, median `0.0022`, brier `0.2653`, calibration_gap `0.1413`
- 20d: hit_rate `0.6875`, avg `0.0110`, median `0.0079`, brier `0.2185`, calibration_gap `0.0163`
- 60d: hit_rate `0.9375`, avg `0.0620`, median `0.0729`, brier `0.1111`, calibration_gap `-0.2337`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6250`, avg `0.0098`, median `0.0058`, brier `0.2359`, calibration_gap `-0.0530`
- 5d: hit_rate `0.8125`, avg `0.0180`, median `0.0061`, brier `0.2104`, calibration_gap `-0.2405`
- 10d: hit_rate `0.6250`, avg `0.0117`, median `0.0146`, brier `0.2378`, calibration_gap `-0.0530`
- 20d: hit_rate `0.4375`, avg `-0.0012`, median `-0.0070`, brier `0.2639`, calibration_gap `0.1345`
- 60d: hit_rate `0.7500`, avg `0.0672`, median `0.0405`, brier `0.2184`, calibration_gap `-0.1780`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
