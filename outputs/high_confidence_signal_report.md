# High Confidence Signal Report

Generated at: `2026-12-23T00:36:52.123171+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.3750`, avg `-0.0086`, median `-0.0090`, brier `0.3875`, calibration_gap `0.3904`
- 5d: hit_rate `0.5000`, avg `-0.0059`, median `-0.0020`, brier `0.3204`, calibration_gap `0.2654`
- 10d: hit_rate `0.2500`, avg `-0.0111`, median `-0.0165`, brier `0.4528`, calibration_gap `0.5154`
- 20d: hit_rate `0.3750`, avg `-0.0207`, median `-0.0373`, brier `0.3885`, calibration_gap `0.3904`
- 60d: hit_rate `0.3750`, avg `-0.0310`, median `-0.0484`, brier `0.3885`, calibration_gap `0.3904`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0030`, median `-0.0077`, brier `0.3463`, calibration_gap `0.3148`
- 5d: hit_rate `0.5625`, avg `0.0003`, median `0.0011`, brier `0.2828`, calibration_gap `0.1898`
- 10d: hit_rate `0.2500`, avg `-0.0036`, median `-0.0128`, brier `0.4398`, calibration_gap `0.5023`
- 20d: hit_rate `0.6250`, avg `0.0054`, median `0.0165`, brier `0.2599`, calibration_gap `0.1273`
- 60d: hit_rate `0.4375`, avg `-0.0050`, median `-0.0252`, brier `0.3495`, calibration_gap `0.3148`

### strong_signal_only
- sample_size: `80`
- 3d: hit_rate `0.4625`, avg `-0.0041`, median `-0.0035`, brier `0.3016`, calibration_gap `0.2253`
- 5d: hit_rate `0.4250`, avg `-0.0056`, median `-0.0042`, brier `0.3112`, calibration_gap `0.2628`
- 10d: hit_rate `0.3375`, avg `-0.0074`, median `-0.0134`, brier `0.3592`, calibration_gap `0.3503`
- 20d: hit_rate `0.5250`, avg `-0.0028`, median `0.0074`, brier `0.2827`, calibration_gap `0.1628`
- 60d: hit_rate `0.5375`, avg `0.0091`, median `0.0097`, brier `0.2801`, calibration_gap `0.1503`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0003`, median `-0.0035`, brier `0.2832`, calibration_gap `0.1954`
- 5d: hit_rate `0.3750`, avg `-0.0004`, median `-0.0115`, brier `0.2993`, calibration_gap `0.2579`
- 10d: hit_rate `0.5000`, avg `0.0064`, median `-0.0014`, brier `0.2671`, calibration_gap `0.1329`
- 20d: hit_rate `0.6875`, avg `0.0191`, median `0.0163`, brier `0.2176`, calibration_gap `-0.0546`
- 60d: hit_rate `0.6250`, avg `0.0338`, median `0.0471`, brier `0.2348`, calibration_gap `0.0079`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
