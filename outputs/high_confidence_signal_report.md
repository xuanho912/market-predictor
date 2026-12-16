# High Confidence Signal Report

Generated at: `2026-12-16T21:07:10.216059+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `0.1250`, avg `-0.0131`, median `-0.0068`, brier `0.5663`, calibration_gap `0.6759`
- 5d: hit_rate `0.0000`, avg `-0.0144`, median `-0.0099`, brier `0.6416`, calibration_gap `0.8009`
- 10d: hit_rate `0.3750`, avg `-0.0018`, median `-0.0016`, brier `0.4111`, calibration_gap `0.4259`
- 20d: hit_rate `0.6250`, avg `0.0010`, median `0.0049`, brier `0.2662`, calibration_gap `0.1759`
- 60d: hit_rate `1.0000`, avg `0.0642`, median `0.0619`, brier `0.0398`, calibration_gap `-0.1991`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.3750`, avg `-0.0054`, median `-0.0045`, brier `0.4131`, calibration_gap `0.4133`
- 5d: hit_rate `0.2500`, avg `-0.0082`, median `-0.0077`, brier `0.4849`, calibration_gap `0.5383`
- 10d: hit_rate `0.2500`, avg `-0.0054`, median `-0.0037`, brier `0.4726`, calibration_gap `0.5383`
- 20d: hit_rate `0.6875`, avg `0.0067`, median `0.0049`, brier `0.2272`, calibration_gap `0.1008`
- 60d: hit_rate `1.0000`, avg `0.0630`, median `0.0619`, brier `0.0451`, calibration_gap `-0.2117`

### strong_signal_only
- sample_size: `0`
- 3d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 5d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 10d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 20d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`
- 60d: hit_rate `n/a`, avg `n/a`, median `n/a`, brier `n/a`, calibration_gap `n/a`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.4375`, avg `-0.0060`, median `-0.0060`, brier `0.2698`, calibration_gap `0.1406`
- 5d: hit_rate `0.6250`, avg `0.0141`, median `0.0039`, brier `0.2418`, calibration_gap `-0.0469`
- 10d: hit_rate `0.6875`, avg `0.0136`, median `0.0093`, brier `0.2282`, calibration_gap `-0.1094`
- 20d: hit_rate `0.4375`, avg `0.0012`, median `-0.0090`, brier `0.2665`, calibration_gap `0.1406`
- 60d: hit_rate `0.6875`, avg `0.0319`, median `0.0571`, brier `0.2268`, calibration_gap `-0.1094`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
