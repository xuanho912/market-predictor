# High Confidence Signal Report

Generated at: `2026-12-22T19:23:00.826642+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.3750`, avg `-0.0086`, median `-0.0090`, brier `0.3868`, calibration_gap `0.3906`
- 5d: hit_rate `0.5000`, avg `-0.0059`, median `-0.0020`, brier `0.3217`, calibration_gap `0.2656`
- 10d: hit_rate `0.2500`, avg `-0.0111`, median `-0.0165`, brier `0.4518`, calibration_gap `0.5156`
- 20d: hit_rate `0.3750`, avg `-0.0207`, median `-0.0373`, brier `0.3877`, calibration_gap `0.3906`
- 60d: hit_rate `0.3750`, avg `-0.0310`, median `-0.0484`, brier `0.3877`, calibration_gap `0.3906`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0030`, median `-0.0077`, brier `0.3452`, calibration_gap `0.3142`
- 5d: hit_rate `0.5625`, avg `0.0003`, median `0.0011`, brier `0.2830`, calibration_gap `0.1892`
- 10d: hit_rate `0.2500`, avg `-0.0036`, median `-0.0128`, brier `0.4383`, calibration_gap `0.5017`
- 20d: hit_rate `0.6250`, avg `0.0054`, median `0.0165`, brier `0.2598`, calibration_gap `0.1267`
- 60d: hit_rate `0.4375`, avg `-0.0050`, median `-0.0252`, brier `0.3489`, calibration_gap `0.3142`

### strong_signal_only
- sample_size: `80`
- 3d: hit_rate `0.5000`, avg `-0.0030`, median `-0.0000`, brier `0.2895`, calibration_gap `0.1870`
- 5d: hit_rate `0.4250`, avg `-0.0049`, median `-0.0042`, brier `0.3128`, calibration_gap `0.2620`
- 10d: hit_rate `0.3500`, avg `-0.0066`, median `-0.0130`, brier `0.3550`, calibration_gap `0.3370`
- 20d: hit_rate `0.5375`, avg `-0.0009`, median `0.0088`, brier `0.2791`, calibration_gap `0.1495`
- 60d: hit_rate `0.5500`, avg `0.0119`, median `0.0179`, brier `0.2766`, calibration_gap `0.1370`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.5625`, avg `0.0047`, median `0.0032`, brier `0.2505`, calibration_gap `0.0689`
- 5d: hit_rate `0.4375`, avg `0.0021`, median `-0.0068`, brier `0.2825`, calibration_gap `0.1939`
- 10d: hit_rate `0.5000`, avg `0.0069`, median `-0.0014`, brier `0.2668`, calibration_gap `0.1314`
- 20d: hit_rate `0.6875`, avg `0.0207`, median `0.0132`, brier `0.2184`, calibration_gap `-0.0561`
- 60d: hit_rate `0.6875`, avg `0.0373`, median `0.0516`, brier `0.2191`, calibration_gap `-0.0561`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
