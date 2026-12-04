# High Confidence Signal Report

Generated at: `2026-12-04T02:10:49.279910+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.3750`, avg `-0.0064`, median `-0.0058`, brier `0.3631`, calibration_gap `0.3457`
- 5d: hit_rate `0.5000`, avg `-0.0045`, median `-0.0056`, brier `0.3113`, calibration_gap `0.2207`
- 10d: hit_rate `0.3750`, avg `-0.0038`, median `-0.0032`, brier `0.3631`, calibration_gap `0.3457`
- 20d: hit_rate `1.0000`, avg `0.0526`, median `0.0557`, brier `0.0782`, calibration_gap `-0.2793`
- 60d: hit_rate `1.0000`, avg `0.1064`, median `0.1108`, brier `0.0782`, calibration_gap `-0.2793`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0017`, median `-0.0015`, brier `0.3211`, calibration_gap `0.2638`
- 5d: hit_rate `0.5000`, avg `-0.0021`, median `-0.0002`, brier `0.2953`, calibration_gap `0.2013`
- 10d: hit_rate `0.4375`, avg `-0.0088`, median `-0.0032`, brier `0.3211`, calibration_gap `0.2638`
- 20d: hit_rate `0.9375`, avg `0.0466`, median `0.0498`, brier `0.1124`, calibration_gap `-0.2362`
- 60d: hit_rate `1.0000`, avg `0.0994`, median `0.0960`, brier `0.0897`, calibration_gap `-0.2987`

### strong_signal_only
- sample_size: `60`
- 3d: hit_rate `0.6167`, avg `0.0045`, median `0.0047`, brier `0.2454`, calibration_gap `0.0095`
- 5d: hit_rate `0.5500`, avg `0.0067`, median `0.0080`, brier `0.2666`, calibration_gap `0.0762`
- 10d: hit_rate `0.7000`, avg `0.0153`, median `0.0145`, brier `0.2308`, calibration_gap `-0.0738`
- 20d: hit_rate `0.8667`, avg `0.0425`, median `0.0442`, brier `0.1789`, calibration_gap `-0.2405`
- 60d: hit_rate `0.9500`, avg `0.1043`, median `0.1132`, brier `0.1525`, calibration_gap `-0.3238`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.6875`, avg `0.0088`, median `0.0117`, brier `0.2487`, calibration_gap `-0.1750`
- 5d: hit_rate `0.8125`, avg `0.0204`, median `0.0233`, brier `0.2428`, calibration_gap `-0.3000`
- 10d: hit_rate `0.9375`, avg `0.0424`, median `0.0370`, brier `0.2388`, calibration_gap `-0.4250`
- 20d: hit_rate `0.8125`, avg `0.0645`, median `0.0718`, brier `0.2403`, calibration_gap `-0.3000`
- 60d: hit_rate `1.0000`, avg `0.1643`, median `0.1428`, brier `0.2378`, calibration_gap `-0.4875`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
