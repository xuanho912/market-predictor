# High Confidence Signal Report

Generated at: `2026-12-24T01:58:25.345351+00:00`

This report does not confirm alpha. It checks whether higher-confidence historical analog candidates look better than lower-confidence candidates.

Status: `historical_proxy_only_not_forward_confirmed`
Sample size: `80`
Conclusion: `confidence_not_yet_validated`

## Bucket Metrics

### top_10_confidence_signals
- sample_size: `8`
- 3d: hit_rate `1.0000`, avg `0.0196`, median `0.0197`, brier `0.1186`, calibration_gap `-0.3443`
- 5d: hit_rate `1.0000`, avg `0.0230`, median `0.0225`, brier `0.1186`, calibration_gap `-0.3443`
- 10d: hit_rate `0.8750`, avg `0.0329`, median `0.0259`, brier `0.1560`, calibration_gap `-0.2193`
- 20d: hit_rate `1.0000`, avg `0.0483`, median `0.0420`, brier `0.1186`, calibration_gap `-0.3443`
- 60d: hit_rate `1.0000`, avg `0.0946`, median `0.0937`, brier `0.1186`, calibration_gap `-0.3443`

### top_20_confidence_signals
- sample_size: `16`
- 3d: hit_rate `0.9375`, avg `0.0145`, median `0.0152`, brier `0.1419`, calibration_gap `-0.2911`
- 5d: hit_rate `0.8125`, avg `0.0170`, median `0.0134`, brier `0.1751`, calibration_gap `-0.1661`
- 10d: hit_rate `0.8125`, avg `0.0236`, median `0.0239`, brier `0.1775`, calibration_gap `-0.1661`
- 20d: hit_rate `1.0000`, avg `0.0471`, median `0.0404`, brier `0.1252`, calibration_gap `-0.3536`
- 60d: hit_rate `0.9375`, avg `0.0846`, median `0.0932`, brier `0.1420`, calibration_gap `-0.2911`

### strong_signal_only
- sample_size: `80`
- 3d: hit_rate `0.7625`, avg `0.0090`, median `0.0122`, brier `0.2129`, calibration_gap `-0.1777`
- 5d: hit_rate `0.6625`, avg `0.0109`, median `0.0113`, brier `0.2252`, calibration_gap `-0.0777`
- 10d: hit_rate `0.7375`, avg `0.0169`, median `0.0155`, brier `0.2199`, calibration_gap `-0.1527`
- 20d: hit_rate `0.8250`, avg `0.0412`, median `0.0387`, brier `0.1991`, calibration_gap `-0.2402`
- 60d: hit_rate `0.8500`, avg `0.0824`, median `0.0968`, brier `0.1936`, calibration_gap `-0.2652`

### low_confidence_reference
- sample_size: `16`
- 3d: hit_rate `0.8750`, avg `0.0172`, median `0.0169`, brier `0.2273`, calibration_gap `-0.3414`
- 5d: hit_rate `0.6875`, avg `0.0183`, median `0.0182`, brier `0.2319`, calibration_gap `-0.1539`
- 10d: hit_rate `0.8125`, avg `0.0307`, median `0.0191`, brier `0.2320`, calibration_gap `-0.2789`
- 20d: hit_rate `0.8750`, avg `0.0567`, median `0.0476`, brier `0.2299`, calibration_gap `-0.3414`
- 60d: hit_rate `0.7500`, avg `0.0897`, median `0.1157`, brier `0.2359`, calibration_gap `-0.2164`

## Interpretation

- If high-confidence buckets do not beat low-confidence buckets, confidence is not yet usable.
- Forward-only validation still matters more than this historical proxy report.
- Alpha v1 remains RESEARCH ALPHA CANDIDATE.
