# High Confidence Edge Report

Generated at: `2026-12-11T20:08:04.113239+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `268`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `268`, gate `stronger_evidence`
- 5d: completed `268`, gate `stronger_evidence`
- 10d: completed `268`, gate `stronger_evidence`
- 20d: completed `268`, gate `stronger_evidence`
- 60d: completed `268`, gate `stronger_evidence`

## By Edge Status

### STRONG_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### MODERATE_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### WEAK_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### NO_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, hit `0.5125`, avg `0.000673`, median `0.003885`, mae `0.018932`
- 5d: sample `80`, hit `0.5375`, avg `0.005115`, median `0.003048`, mae `0.024216`
- 10d: sample `80`, hit `0.575`, avg `0.009512`, median `0.006183`, mae `0.027864`
- 20d: sample `80`, hit `0.6125`, avg `0.013283`, median `0.008871`, mae `0.035775`
- 60d: sample `80`, hit `0.7875`, avg `0.053514`, median `0.062004`, mae `0.070107`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `-0.002017`, median `0.006098`, mae `0.016444`
- 5d: sample `8`, hit `0.25`, avg `-0.006261`, median `-0.008099`, mae `0.019155`
- 10d: sample `8`, hit `0.625`, avg `0.008567`, median `0.004768`, mae `0.014103`
- 20d: sample `8`, hit `0.75`, avg `0.017817`, median `0.008871`, mae `0.026144`
- 60d: sample `8`, hit `1.0`, avg `0.076081`, median `0.082523`, mae `0.076081`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.000724`, median `-0.000756`, mae `0.01704`
- 5d: sample `8`, hit `0.125`, avg `-0.010202`, median `-0.006798`, mae `0.013629`
- 10d: sample `8`, hit `0.5`, avg `0.004687`, median `0.004301`, mae `0.009806`
- 20d: sample `8`, hit `0.625`, avg `0.007415`, median `0.007017`, mae `0.018175`
- 60d: sample `8`, hit `1.0`, avg `0.072569`, median `0.073126`, mae `0.072569`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.000724, 'median_return': -0.000756, 'mean_absolute_return': 0.01704, 'max_adverse_excursion': -0.03272, 'max_favorable_excursion': 0.031732}, '5d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.010202, 'median_return': -0.006798, 'mean_absolute_return': 0.013629, 'max_adverse_excursion': -0.032974, 'max_favorable_excursion': 0.01371}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.004687, 'median_return': 0.004301, 'mean_absolute_return': 0.009806, 'max_adverse_excursion': -0.011849, 'max_favorable_excursion': 0.038296}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.007415, 'median_return': 0.007017, 'mean_absolute_return': 0.018175, 'max_adverse_excursion': -0.027614, 'max_favorable_excursion': 0.041903}, '60d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.072569, 'median_return': 0.073126, 'mean_absolute_return': 0.072569, 'max_adverse_excursion': 0.054522, 'max_favorable_excursion': 0.103268}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.000828, 'median_return': 0.003987, 'mean_absolute_return': 0.019142, 'max_adverse_excursion': -0.060978, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.006817, 'median_return': 0.003435, 'mean_absolute_return': 0.025393, 'max_adverse_excursion': -0.059128, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.010048, 'median_return': 0.006881, 'mean_absolute_return': 0.02987, 'max_adverse_excursion': -0.136745, 'max_favorable_excursion': 0.111263}, '20d': {'sample_size': 72, 'hit_rate': 0.6111, 'avg_return': 0.013935, 'median_return': 0.009145, 'mean_absolute_return': 0.03773, 'max_adverse_excursion': -0.102583, 'max_favorable_excursion': 0.11379}, '60d': {'sample_size': 72, 'hit_rate': 0.7639, 'avg_return': 0.051397, 'median_return': 0.060438, 'mean_absolute_return': 0.069834, 'max_adverse_excursion': -0.090957, 'max_favorable_excursion': 0.333515}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4875}, '5d': {'sample_size': 80, 'hit_rate': 0.4625}, '10d': {'sample_size': 80, 'hit_rate': 0.4125}, '20d': {'sample_size': 80, 'hit_rate': 0.3875}, '60d': {'sample_size': 80, 'hit_rate': 0.2125}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.075, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.1625, 'both_hit': 0, 'both_miss': 1}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.225, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.2125, 'secondary_hit_rate': 0.7875, 'primary_minus_secondary': -0.575, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.001237, 'median_return': 0.005785, 'mean_absolute_return': 0.018283, 'max_adverse_excursion': -0.049442, 'max_favorable_excursion': 0.037095}, '5d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.004535, 'median_return': 0.003248, 'mean_absolute_return': 0.021991, 'max_adverse_excursion': -0.059128, 'max_favorable_excursion': 0.045434}, '10d': {'sample_size': 40, 'hit_rate': 0.6, 'avg_return': 0.013646, 'median_return': 0.007161, 'mean_absolute_return': 0.025618, 'max_adverse_excursion': -0.037736, 'max_favorable_excursion': 0.111263}, '20d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.02563, 'median_return': 0.022824, 'mean_absolute_return': 0.035666, 'max_adverse_excursion': -0.060735, 'max_favorable_excursion': 0.11379}, '60d': {'sample_size': 40, 'hit_rate': 0.775, 'avg_return': 0.051973, 'median_return': 0.057501, 'mean_absolute_return': 0.065962, 'max_adverse_excursion': -0.090957, 'max_favorable_excursion': 0.333515}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': 0.000109, 'median_return': -0.001603, 'mean_absolute_return': 0.019581, 'max_adverse_excursion': -0.060978, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': 0.005695, 'median_return': 0.003048, 'mean_absolute_return': 0.026441, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.005378, 'median_return': 0.006053, 'mean_absolute_return': 0.03011, 'max_adverse_excursion': -0.136745, 'max_favorable_excursion': 0.107737}, '20d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': 0.000936, 'median_return': 0.001285, 'mean_absolute_return': 0.035884, 'max_adverse_excursion': -0.102583, 'max_favorable_excursion': 0.089385}, '60d': {'sample_size': 40, 'hit_rate': 0.8, 'avg_return': 0.055055, 'median_return': 0.073126, 'mean_absolute_return': 0.074253, 'max_adverse_excursion': -0.087865, 'max_favorable_excursion': 0.207142}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.000224`, median `0.006098`, mae `0.01783`
- 5d: sample `20`, hit `0.45`, avg `0.00157`, median `-0.000484`, mae `0.019653`
- 10d: sample `20`, hit `0.6`, avg `0.011482`, median `0.007161`, mae `0.020667`
- 20d: sample `20`, hit `0.8`, avg `0.025979`, median `0.025074`, mae `0.031494`
- 60d: sample `20`, hit `0.9`, avg `0.059359`, median `0.061823`, mae `0.061243`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `0.000109`, median `-0.001603`, mae `0.019581`
- 5d: sample `40`, hit `0.525`, avg `0.005695`, median `0.003048`, mae `0.026441`
- 10d: sample `40`, hit `0.55`, avg `0.005378`, median `0.006053`, mae `0.03011`
- 20d: sample `40`, hit `0.5`, avg `0.000936`, median `0.001285`, mae `0.035884`
- 60d: sample `40`, hit `0.8`, avg `0.055055`, median `0.073126`, mae `0.074253`

### breadth_confirmed_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_without_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `0.000109`, median `-0.001603`, mae `0.019581`
- 5d: sample `40`, hit `0.525`, avg `0.005695`, median `0.003048`, mae `0.026441`
- 10d: sample `40`, hit `0.55`, avg `0.005378`, median `0.006053`, mae `0.03011`
- 20d: sample `40`, hit `0.5`, avg `0.000936`, median `0.001285`, mae `0.035884`
- 60d: sample `40`, hit `0.8`, avg `0.055055`, median `0.073126`, mae `0.074253`

## Internal Resonance Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare aligned internals against surface-only cases before raising confidence.`

### aligned_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### mixed_internal_resonance
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.000224`, median `0.006098`, mae `0.01783`
- 5d: sample `20`, hit `0.45`, avg `0.00157`, median `-0.000484`, mae `0.019653`
- 10d: sample `20`, hit `0.6`, avg `0.011482`, median `0.007161`, mae `0.020667`
- 20d: sample `20`, hit `0.8`, avg `0.025979`, median `0.025074`, mae `0.031494`
- 60d: sample `20`, hit `0.9`, avg `0.059359`, median `0.061823`, mae `0.061243`

### surface_only_strength
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### flow_conflicted_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.5125`, avg `0.000673`, median `0.003885`, mae `0.018932`
- 5d: sample `80`, hit `0.5375`, avg `0.005115`, median `0.003048`, mae `0.024216`
- 10d: sample `80`, hit `0.575`, avg `0.009512`, median `0.006183`, mae `0.027864`
- 20d: sample `80`, hit `0.6125`, avg `0.013283`, median `0.008871`, mae `0.035775`
- 60d: sample `80`, hit `0.7875`, avg `0.053514`, median `0.062004`, mae `0.070107`

### bounce_with_flow_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_conflict
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### risk_path_with_flow_conflict
- sample_size: `80`
- 3d: sample `80`, hit `0.5125`, avg `0.000673`, median `0.003885`, mae `0.018932`
- 5d: sample `80`, hit `0.5375`, avg `0.005115`, median `0.003048`, mae `0.024216`
- 10d: sample `80`, hit `0.575`, avg `0.009512`, median `0.006183`, mae `0.027864`
- 20d: sample `80`, hit `0.6125`, avg `0.013283`, median `0.008871`, mae `0.035775`
- 60d: sample `80`, hit `0.7875`, avg `0.053514`, median `0.062004`, mae `0.070107`

- This report is not proof of alpha; it is a proxy check until forward-only samples mature.
- If strong/high-confirmation buckets do not beat weak/no-edge buckets, model confidence must remain capped.
- Forward completed samples are required before STRONG_EDGE or high-confidence buckets can be treated as validated.
- Breadth buckets remain not_enough_forward_samples until enough forward-only observations complete.
- Flow buckets are proxy-only until true fund-flow / positioning feeds are connected and forward validation matures.
