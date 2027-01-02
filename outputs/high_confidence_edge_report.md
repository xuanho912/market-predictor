# High Confidence Edge Report

Generated at: `2027-01-02T02:59:17.274264+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `320`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `320`, gate `stronger_evidence`
- 5d: completed `320`, gate `stronger_evidence`
- 10d: completed `320`, gate `stronger_evidence`
- 20d: completed `320`, gate `stronger_evidence`
- 60d: completed `320`, gate `stronger_evidence`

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
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.000474`, median `-0.0002`, mae `0.015943`
- 5d: sample `80`, hit `0.45`, avg `-0.005304`, median `-0.002525`, mae `0.018448`
- 10d: sample `80`, hit `0.325`, avg `-0.008469`, median `-0.013832`, mae `0.029303`
- 20d: sample `80`, hit `0.4875`, avg `0.000896`, median `-0.001666`, mae `0.043436`
- 60d: sample `80`, hit `0.5125`, avg `0.005096`, median `0.012092`, mae `0.087425`

### NO_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### RISK_WARNING
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.010971`, median `-0.010033`, mae `0.018404`
- 5d: sample `8`, hit `0.25`, avg `-0.018767`, median `-0.022295`, mae `0.021558`
- 10d: sample `8`, hit `0.0`, avg `-0.013003`, median `-0.011432`, mae `0.013003`
- 20d: sample `8`, hit `0.25`, avg `-0.000576`, median `-0.009122`, mae `0.026941`
- 60d: sample `8`, hit `0.375`, avg `-0.004353`, median `-0.03109`, mae `0.06125`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.010971`, median `-0.010033`, mae `0.018404`
- 5d: sample `8`, hit `0.25`, avg `-0.018767`, median `-0.022295`, mae `0.021558`
- 10d: sample `8`, hit `0.0`, avg `-0.013003`, median `-0.011432`, mae `0.013003`
- 20d: sample `8`, hit `0.25`, avg `-0.000576`, median `-0.009122`, mae `0.026941`
- 60d: sample `8`, hit `0.375`, avg `-0.004353`, median `-0.03109`, mae `0.06125`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.010971, 'median_return': -0.010033, 'mean_absolute_return': 0.018404, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.020012}, '5d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.018767, 'median_return': -0.022295, 'mean_absolute_return': 0.021558, 'max_adverse_excursion': -0.040544, 'max_favorable_excursion': 0.00609}, '10d': {'sample_size': 8, 'hit_rate': 0.0, 'avg_return': -0.013003, 'median_return': -0.011432, 'mean_absolute_return': 0.013003, 'max_adverse_excursion': -0.021361, 'max_favorable_excursion': -0.005891}, '20d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.000576, 'median_return': -0.009122, 'mean_absolute_return': 0.026941, 'max_adverse_excursion': -0.033249, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.004353, 'median_return': -0.03109, 'mean_absolute_return': 0.06125, 'max_adverse_excursion': -0.071921, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': 0.000693, 'median_return': 0.000766, 'mean_absolute_return': 0.01567, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.041771}, '5d': {'sample_size': 72, 'hit_rate': 0.4722, 'avg_return': -0.003808, 'median_return': -0.000513, 'mean_absolute_return': 0.018102, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.051659}, '10d': {'sample_size': 72, 'hit_rate': 0.3611, 'avg_return': -0.007965, 'median_return': -0.013832, 'mean_absolute_return': 0.031114, 'max_adverse_excursion': -0.136745, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': 0.001059, 'median_return': 0.00745, 'mean_absolute_return': 0.045269, 'max_adverse_excursion': -0.118199, 'max_favorable_excursion': 0.152433}, '60d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.006146, 'median_return': 0.029164, 'mean_absolute_return': 0.090334, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.5125}, '5d': {'sample_size': 80, 'hit_rate': 0.55}, '10d': {'sample_size': 80, 'hit_rate': 0.675}, '20d': {'sample_size': 80, 'hit_rate': 0.5125}, '60d': {'sample_size': 80, 'hit_rate': 0.4875}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.1, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.675, 'secondary_hit_rate': 0.325, 'primary_minus_secondary': 0.35, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': -0.000959, 'median_return': 0.000766, 'mean_absolute_return': 0.016067, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.036604}, '5d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.005415, 'median_return': -0.00244, 'mean_absolute_return': 0.01744, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.051659}, '10d': {'sample_size': 60, 'hit_rate': 0.3167, 'avg_return': -0.008458, 'median_return': -0.011432, 'mean_absolute_return': 0.028216, 'max_adverse_excursion': -0.136745, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': 0.003294, 'median_return': 0.001463, 'mean_absolute_return': 0.040318, 'max_adverse_excursion': -0.106459, 'max_favorable_excursion': 0.152433}, '60d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': 0.002704, 'median_return': 0.012092, 'mean_absolute_return': 0.08071, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.258847}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': 0.000983, 'median_return': -0.0002, 'mean_absolute_return': 0.015572, 'max_adverse_excursion': -0.033283, 'max_favorable_excursion': 0.041771}, '5d': {'sample_size': 20, 'hit_rate': 0.4, 'avg_return': -0.004971, 'median_return': -0.00789, 'mean_absolute_return': 0.021473, 'max_adverse_excursion': -0.056697, 'max_favorable_excursion': 0.038052}, '10d': {'sample_size': 20, 'hit_rate': 0.35, 'avg_return': -0.008503, 'median_return': -0.020543, 'mean_absolute_return': 0.032564, 'max_adverse_excursion': -0.073108, 'max_favorable_excursion': 0.080442}, '20d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.0063, 'median_return': -0.027406, 'mean_absolute_return': 0.052792, 'max_adverse_excursion': -0.118199, 'max_favorable_excursion': 0.085821}, '60d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.012273, 'median_return': 0.038708, 'mean_absolute_return': 0.107572, 'max_adverse_excursion': -0.203511, 'max_favorable_excursion': 0.194911}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.475`, avg `-0.003665`, median `-0.000285`, mae `0.014362`
- 5d: sample `40`, hit `0.425`, avg `-0.007601`, median `-0.002525`, mae `0.012599`
- 10d: sample `40`, hit `0.225`, avg `-0.011894`, median `-0.013832`, mae `0.020395`
- 20d: sample `40`, hit `0.425`, avg `-0.001639`, median `-0.003522`, mae `0.029276`
- 60d: sample `40`, hit `0.475`, avg `0.002096`, median `-0.004982`, mae `0.059199`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.5`, avg `0.002718`, median `0.000744`, mae `0.017524`
- 5d: sample `40`, hit `0.475`, avg `-0.003007`, median `-0.000413`, mae `0.024297`
- 10d: sample `40`, hit `0.425`, avg `-0.005044`, median `-0.011099`, mae `0.038211`
- 20d: sample `40`, hit `0.55`, avg `0.00343`, median `0.017416`, mae `0.057597`
- 60d: sample `40`, hit `0.55`, avg `0.008097`, median `0.038708`, mae `0.115652`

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
- 3d: sample `40`, hit `0.5`, avg `0.002718`, median `0.000744`, mae `0.017524`
- 5d: sample `40`, hit `0.475`, avg `-0.003007`, median `-0.000413`, mae `0.024297`
- 10d: sample `40`, hit `0.425`, avg `-0.005044`, median `-0.011099`, mae `0.038211`
- 20d: sample `40`, hit `0.55`, avg `0.00343`, median `0.017416`, mae `0.057597`
- 60d: sample `40`, hit `0.55`, avg `0.008097`, median `0.038708`, mae `0.115652`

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
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.000474`, median `-0.0002`, mae `0.015943`
- 5d: sample `80`, hit `0.45`, avg `-0.005304`, median `-0.002525`, mae `0.018448`
- 10d: sample `80`, hit `0.325`, avg `-0.008469`, median `-0.013832`, mae `0.029303`
- 20d: sample `80`, hit `0.4875`, avg `0.000896`, median `-0.001666`, mae `0.043436`
- 60d: sample `80`, hit `0.5125`, avg `0.005096`, median `0.012092`, mae `0.087425`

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
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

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
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

- This report is not proof of alpha; it is a proxy check until forward-only samples mature.
- If strong/high-confirmation buckets do not beat weak/no-edge buckets, model confidence must remain capped.
- Forward completed samples are required before STRONG_EDGE or high-confidence buckets can be treated as validated.
- Breadth buckets remain not_enough_forward_samples until enough forward-only observations complete.
- Flow buckets are proxy-only until true fund-flow / positioning feeds are connected and forward validation matures.
