# High Confidence Edge Report

Generated at: `2026-12-10T11:14:51.716011+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `260`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `historical_proxy_supports_higher_confidence_but_forward_validation_required`

## Forward Sample Gates

- 3d: completed `260`, gate `stronger_evidence`
- 5d: completed `260`, gate `stronger_evidence`
- 10d: completed `260`, gate `stronger_evidence`
- 20d: completed `260`, gate `stronger_evidence`
- 60d: completed `260`, gate `stronger_evidence`

## By Edge Status

### STRONG_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.2`, avg `-0.009859`, median `-0.009362`, mae `0.014139`
- 5d: sample `20`, hit `0.2`, avg `-0.014523`, median `-0.015413`, mae `0.017241`
- 10d: sample `20`, hit `0.45`, avg `-0.005209`, median `-0.007491`, mae `0.019044`
- 20d: sample `20`, hit `0.75`, avg `0.015806`, median `0.025178`, mae `0.022822`
- 60d: sample `20`, hit `0.75`, avg `0.046846`, median `0.073482`, mae `0.064369`

### MODERATE_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.45`, avg `0.000783`, median `-0.000261`, mae `0.016644`
- 5d: sample `20`, hit `0.6`, avg `-0.003402`, median `0.001737`, mae `0.022528`
- 10d: sample `20`, hit `0.4`, avg `0.004481`, median `-0.008215`, mae `0.030182`
- 20d: sample `20`, hit `0.8`, avg `0.026409`, median `0.028063`, mae `0.036967`
- 60d: sample `20`, hit `0.8`, avg `0.068792`, median `0.097492`, mae `0.105647`

### WEAK_EDGE
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.001279`, median `-0.004769`, mae `0.022036`
- 5d: sample `40`, hit `0.45`, avg `-0.001647`, median `-0.006798`, mae `0.025223`
- 10d: sample `40`, hit `0.475`, avg `-0.002646`, median `-0.00174`, mae `0.024617`
- 20d: sample `40`, hit `0.4`, avg `-0.011488`, median `-0.009122`, mae `0.041202`
- 60d: sample `40`, hit `0.6`, avg `0.010696`, median `0.054522`, mae `0.086743`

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
- 3d: sample `8`, hit `0.0`, avg `-0.011365`, median `-0.009499`, mae `0.011365`
- 5d: sample `8`, hit `0.25`, avg `-0.015114`, median `-0.017712`, mae `0.019137`
- 10d: sample `8`, hit `0.625`, avg `-0.000346`, median `0.005691`, mae `0.017096`
- 20d: sample `8`, hit `0.75`, avg `0.017877`, median `0.029862`, mae `0.021472`
- 60d: sample `8`, hit `0.625`, avg `0.033314`, median `0.073482`, mae `0.064299`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.0`, avg `-0.011365`, median `-0.009499`, mae `0.011365`
- 5d: sample `8`, hit `0.25`, avg `-0.015114`, median `-0.017712`, mae `0.019137`
- 10d: sample `8`, hit `0.625`, avg `-0.000346`, median `0.005691`, mae `0.017096`
- 20d: sample `8`, hit `0.75`, avg `0.017877`, median `0.029862`, mae `0.021472`
- 60d: sample `8`, hit `0.625`, avg `0.033314`, median `0.073482`, mae `0.064299`

### confidence validation
- `{'strong_edge': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.2, 'avg_return': -0.009859, 'median_return': -0.009362, 'mean_absolute_return': 0.014139, 'max_adverse_excursion': -0.031875, 'max_favorable_excursion': 0.015419}, '5d': {'sample_size': 20, 'hit_rate': 0.2, 'avg_return': -0.014523, 'median_return': -0.015413, 'mean_absolute_return': 0.017241, 'max_adverse_excursion': -0.033868, 'max_favorable_excursion': 0.01145}, '10d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.005209, 'median_return': -0.007491, 'mean_absolute_return': 0.019044, 'max_adverse_excursion': -0.038784, 'max_favorable_excursion': 0.035901}, '20d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.015806, 'median_return': 0.025178, 'mean_absolute_return': 0.022822, 'max_adverse_excursion': -0.02849, 'max_favorable_excursion': 0.042268}, '60d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.046846, 'median_return': 0.073482, 'mean_absolute_return': 0.064369, 'max_adverse_excursion': -0.053675, 'max_favorable_excursion': 0.098228}}}, 'moderate_edge': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': 0.000783, 'median_return': -0.000261, 'mean_absolute_return': 0.016644, 'max_adverse_excursion': -0.037263, 'max_favorable_excursion': 0.052736}, '5d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': -0.003402, 'median_return': 0.001737, 'mean_absolute_return': 0.022528, 'max_adverse_excursion': -0.078114, 'max_favorable_excursion': 0.04253}, '10d': {'sample_size': 20, 'hit_rate': 0.4, 'avg_return': 0.004481, 'median_return': -0.008215, 'mean_absolute_return': 0.030182, 'max_adverse_excursion': -0.060434, 'max_favorable_excursion': 0.097457}, '20d': {'sample_size': 20, 'hit_rate': 0.8, 'avg_return': 0.026409, 'median_return': 0.028063, 'mean_absolute_return': 0.036967, 'max_adverse_excursion': -0.047767, 'max_favorable_excursion': 0.111385}, '60d': {'sample_size': 20, 'hit_rate': 0.8, 'avg_return': 0.068792, 'median_return': 0.097492, 'mean_absolute_return': 0.105647, 'max_adverse_excursion': -0.137725, 'max_favorable_excursion': 0.195631}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.0, 'avg_return': -0.011365, 'median_return': -0.009499, 'mean_absolute_return': 0.011365, 'max_adverse_excursion': -0.019647, 'max_favorable_excursion': -0.001641}, '5d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.015114, 'median_return': -0.017712, 'mean_absolute_return': 0.019137, 'max_adverse_excursion': -0.033868, 'max_favorable_excursion': 0.01145}, '10d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': -0.000346, 'median_return': 0.005691, 'mean_absolute_return': 0.017096, 'max_adverse_excursion': -0.038784, 'max_favorable_excursion': 0.031945}, '20d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.017877, 'median_return': 0.029862, 'mean_absolute_return': 0.021472, 'max_adverse_excursion': -0.012567, 'max_favorable_excursion': 0.036447}, '60d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.033314, 'median_return': 0.073482, 'mean_absolute_return': 0.064299, 'max_adverse_excursion': -0.053675, 'max_favorable_excursion': 0.088884}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4167, 'avg_return': -0.001969, 'median_return': -0.005064, 'mean_absolute_return': 0.019531, 'max_adverse_excursion': -0.053339, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': -0.004215, 'median_return': -0.006798, 'mean_absolute_return': 0.022933, 'max_adverse_excursion': -0.078114, 'max_favorable_excursion': 0.063815}, '10d': {'sample_size': 72, 'hit_rate': 0.4306, 'avg_return': -0.001634, 'median_return': -0.005891, 'mean_absolute_return': 0.025451, 'max_adverse_excursion': -0.087598, 'max_favorable_excursion': 0.097457}, '20d': {'sample_size': 72, 'hit_rate': 0.5694, 'avg_return': 0.003357, 'median_return': 0.007017, 'mean_absolute_return': 0.037112, 'max_adverse_excursion': -0.179965, 'max_favorable_excursion': 0.111385}, '60d': {'sample_size': 72, 'hit_rate': 0.6944, 'avg_return': 0.034362, 'median_return': 0.073126, 'mean_absolute_return': 0.088273, 'max_adverse_excursion': -0.386383, 'max_favorable_excursion': 0.195631}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.45}, '5d': {'sample_size': 80, 'hit_rate': 0.475}, '10d': {'sample_size': 80, 'hit_rate': 0.475}, '20d': {'sample_size': 80, 'hit_rate': 0.6875}, '60d': {'sample_size': 80, 'hit_rate': 0.5875}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.375, 'primary_minus_secondary': 0.075, 'both_hit': 13, 'both_miss': 27}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.425, 'primary_minus_secondary': 0.05, 'both_hit': 16, 'both_miss': 24}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.025, 'both_hit': 17, 'both_miss': 23}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.6875, 'secondary_hit_rate': 0.5875, 'primary_minus_secondary': 0.1, 'both_hit': 31, 'both_miss': 9}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.6875, 'primary_minus_secondary': -0.1, 'both_hit': 31, 'both_miss': 9}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.3167, 'avg_return': -0.006109, 'median_return': -0.007463, 'mean_absolute_return': 0.015813, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.052736}, '5d': {'sample_size': 60, 'hit_rate': 0.3333, 'avg_return': -0.011354, 'median_return': -0.013034, 'mean_absolute_return': 0.019469, 'max_adverse_excursion': -0.078114, 'max_favorable_excursion': 0.04253}, '10d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': -0.001487, 'median_return': -0.005891, 'mean_absolute_return': 0.022289, 'max_adverse_excursion': -0.060434, 'max_favorable_excursion': 0.097457}, '20d': {'sample_size': 60, 'hit_rate': 0.7, 'avg_return': 0.017706, 'median_return': 0.01927, 'mean_absolute_return': 0.029398, 'max_adverse_excursion': -0.047796, 'max_favorable_excursion': 0.111385}, '60d': {'sample_size': 60, 'hit_rate': 0.7333, 'avg_return': 0.051736, 'median_return': 0.074393, 'mean_absolute_return': 0.081551, 'max_adverse_excursion': -0.137725, 'max_favorable_excursion': 0.195631}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.006694, 'median_return': 0.016111, 'mean_absolute_return': 0.027417, 'max_adverse_excursion': -0.053339, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.012842, 'median_return': 0.013949, 'mean_absolute_return': 0.031806, 'max_adverse_excursion': -0.059627, 'max_favorable_excursion': 0.063815}, '10d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.00156, 'median_return': 0.006298, 'mean_absolute_return': 0.031594, 'max_adverse_excursion': -0.087598, 'max_favorable_excursion': 0.078661}, '20d': {'sample_size': 20, 'hit_rate': 0.25, 'avg_return': -0.03388, 'median_return': -0.019678, 'mean_absolute_return': 0.053997, 'max_adverse_excursion': -0.179965, 'max_favorable_excursion': 0.089385}, '60d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': -0.01818, 'median_return': 0.029973, 'mean_absolute_return': 0.098847, 'max_adverse_excursion': -0.386383, 'max_favorable_excursion': 0.123231}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.2`, avg `-0.009859`, median `-0.009362`, mae `0.014139`
- 5d: sample `20`, hit `0.2`, avg `-0.014523`, median `-0.015413`, mae `0.017241`
- 10d: sample `20`, hit `0.45`, avg `-0.005209`, median `-0.007491`, mae `0.019044`
- 20d: sample `20`, hit `0.75`, avg `0.015806`, median `0.025178`, mae `0.022822`
- 60d: sample `20`, hit `0.75`, avg `0.046846`, median `0.073482`, mae `0.064369`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.001279`, median `-0.004769`, mae `0.022036`
- 5d: sample `40`, hit `0.45`, avg `-0.001647`, median `-0.006798`, mae `0.025223`
- 10d: sample `40`, hit `0.475`, avg `-0.002646`, median `-0.00174`, mae `0.024617`
- 20d: sample `40`, hit `0.4`, avg `-0.011488`, median `-0.009122`, mae `0.041202`
- 60d: sample `40`, hit `0.6`, avg `0.010696`, median `0.054522`, mae `0.086743`

### breadth_confirmed_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.2`, avg `-0.009859`, median `-0.009362`, mae `0.014139`
- 5d: sample `20`, hit `0.2`, avg `-0.014523`, median `-0.015413`, mae `0.017241`
- 10d: sample `20`, hit `0.45`, avg `-0.005209`, median `-0.007491`, mae `0.019044`
- 20d: sample `20`, hit `0.75`, avg `0.015806`, median `0.025178`, mae `0.022822`
- 60d: sample `20`, hit `0.75`, avg `0.046846`, median `0.073482`, mae `0.064369`

### breadth_conflicted_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_confirmed_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.2`, avg `-0.009859`, median `-0.009362`, mae `0.014139`
- 5d: sample `20`, hit `0.2`, avg `-0.014523`, median `-0.015413`, mae `0.017241`
- 10d: sample `20`, hit `0.45`, avg `-0.005209`, median `-0.007491`, mae `0.019044`
- 20d: sample `20`, hit `0.75`, avg `0.015806`, median `0.025178`, mae `0.022822`
- 60d: sample `20`, hit `0.75`, avg `0.046846`, median `0.073482`, mae `0.064369`

### breadth_conflicted_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.2`, avg `-0.009859`, median `-0.009362`, mae `0.014139`
- 5d: sample `20`, hit `0.2`, avg `-0.014523`, median `-0.015413`, mae `0.017241`
- 10d: sample `20`, hit `0.45`, avg `-0.005209`, median `-0.007491`, mae `0.019044`
- 20d: sample `20`, hit `0.75`, avg `0.015806`, median `0.025178`, mae `0.022822`
- 60d: sample `20`, hit `0.75`, avg `0.046846`, median `0.073482`, mae `0.064369`

### bounce_without_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.45`, avg `0.000783`, median `-0.000261`, mae `0.016644`
- 5d: sample `20`, hit `0.6`, avg `-0.003402`, median `0.001737`, mae `0.022528`
- 10d: sample `20`, hit `0.4`, avg `0.004481`, median `-0.008215`, mae `0.030182`
- 20d: sample `20`, hit `0.8`, avg `0.026409`, median `0.028063`, mae `0.036967`
- 60d: sample `20`, hit `0.8`, avg `0.068792`, median `0.097492`, mae `0.105647`

### trend_reversal_with_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.2`, avg `-0.009859`, median `-0.009362`, mae `0.014139`
- 5d: sample `20`, hit `0.2`, avg `-0.014523`, median `-0.015413`, mae `0.017241`
- 10d: sample `20`, hit `0.45`, avg `-0.005209`, median `-0.007491`, mae `0.019044`
- 20d: sample `20`, hit `0.75`, avg `0.015806`, median `0.025178`, mae `0.022822`
- 60d: sample `20`, hit `0.75`, avg `0.046846`, median `0.073482`, mae `0.064369`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.001279`, median `-0.004769`, mae `0.022036`
- 5d: sample `40`, hit `0.45`, avg `-0.001647`, median `-0.006798`, mae `0.025223`
- 10d: sample `40`, hit `0.475`, avg `-0.002646`, median `-0.00174`, mae `0.024617`
- 20d: sample `40`, hit `0.4`, avg `-0.011488`, median `-0.009122`, mae `0.041202`
- 60d: sample `40`, hit `0.6`, avg `0.010696`, median `0.054522`, mae `0.086743`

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
- 3d: sample `20`, hit `0.2`, avg `-0.009859`, median `-0.009362`, mae `0.014139`
- 5d: sample `20`, hit `0.2`, avg `-0.014523`, median `-0.015413`, mae `0.017241`
- 10d: sample `20`, hit `0.45`, avg `-0.005209`, median `-0.007491`, mae `0.019044`
- 20d: sample `20`, hit `0.75`, avg `0.015806`, median `0.025178`, mae `0.022822`
- 60d: sample `20`, hit `0.75`, avg `0.046846`, median `0.073482`, mae `0.064369`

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
