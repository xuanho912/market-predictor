# High Confidence Signal Report

Generated at: `2027-01-01T01:39:41.120663+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.6250`, avg `-0.0003`, median `0.0020`, brier `0.2404`, calibration_gap `0.0220`
- 5d: hit_rate `0.2500`, avg `-0.0052`, median `-0.0083`, brier `0.3515`, calibration_gap `0.3970`
- 10d: hit_rate `0.5000`, avg `0.0047`, median `0.0013`, brier `0.2799`, calibration_gap `0.1470`
- 20d: hit_rate `0.8750`, avg `0.0432`, median `0.0441`, brier `0.1596`, calibration_gap `-0.2280`
- 60d: hit_rate `0.8750`, avg `0.0870`, median `0.0921`, brier `0.1642`, calibration_gap `-0.2280`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0065`, median `0.0079`, brier `0.2215`, calibration_gap `-0.0513`
- 5d: hit_rate `0.5625`, avg `0.0061`, median `0.0045`, brier `0.2620`, calibration_gap `0.0737`
- 10d: hit_rate `0.7500`, avg `0.0111`, median `0.0050`, brier `0.2101`, calibration_gap `-0.1138`
- 20d: hit_rate `0.8125`, avg `0.0409`, median `0.0477`, brier `0.1817`, calibration_gap `-0.1763`
- 60d: hit_rate `0.9375`, avg `0.0951`, median `0.1058`, brier `0.1522`, calibration_gap `-0.3013`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.7667`, avg `0.0117`, median `0.0141`, brier `0.2366`, calibration_gap `-0.1897`
- 5d: hit_rate `0.7333`, avg `0.0176`, median `0.0159`, brier `0.2469`, calibration_gap `-0.1563`
- 10d: hit_rate `0.8333`, avg `0.0316`, median `0.0245`, brier `0.2187`, calibration_gap `-0.2563`
- 20d: hit_rate `0.8667`, avg `0.0630`, median `0.0596`, brier `0.2074`, calibration_gap `-0.2897`
- 60d: hit_rate `0.9500`, avg `0.1277`, median `0.1209`, brier `0.1861`, calibration_gap `-0.3730`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `1.0000`, avg `0.0280`, median `0.0291`, brier `0.2625`, calibration_gap `-0.5122`
- 5d: hit_rate `1.0000`, avg `0.0433`, median `0.0494`, brier `0.2625`, calibration_gap `-0.5122`
- 10d: hit_rate `0.9375`, avg `0.0698`, median `0.0803`, brier `0.2595`, calibration_gap `-0.4497`
- 20d: hit_rate `0.9375`, avg `0.1062`, median `0.1142`, brier `0.2595`, calibration_gap `-0.4497`
- 60d: hit_rate `0.8750`, avg `0.1701`, median `0.1946`, brier `0.2559`, calibration_gap `-0.3872`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
