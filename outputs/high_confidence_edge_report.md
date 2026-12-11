# High Confidence Edge Report

Generated at: `2026-12-11T16:29:29.397005+00:00`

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
- 3d: sample `80`, hit `0.4875`, avg `-0.00097`, median `-0.000422`, mae `0.020261`
- 5d: sample `80`, hit `0.55`, avg `0.004452`, median `0.003248`, mae `0.023228`
- 10d: sample `80`, hit `0.575`, avg `0.007009`, median `0.004834`, mae `0.027727`
- 20d: sample `80`, hit `0.625`, avg `0.01125`, median `0.009145`, mae `0.042533`
- 60d: sample `80`, hit `0.8`, avg `0.053376`, median `0.068046`, mae `0.078422`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.010371`, median `-0.013814`, mae `0.02532`
- 5d: sample `8`, hit `0.625`, avg `0.006877`, median `0.003248`, mae `0.023919`
- 10d: sample `8`, hit `0.375`, avg `-0.001711`, median `-0.004774`, mae `0.019925`
- 20d: sample `8`, hit `0.625`, avg `0.015576`, median `0.01614`, mae `0.04314`
- 60d: sample `8`, hit `0.375`, avg `0.011469`, median `-0.011982`, mae `0.061664`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.000724`, median `-0.000756`, mae `0.01704`
- 5d: sample `8`, hit `0.125`, avg `-0.010202`, median `-0.006798`, mae `0.013629`
- 10d: sample `8`, hit `0.5`, avg `0.004687`, median `0.004301`, mae `0.009806`
- 20d: sample `8`, hit `0.625`, avg `0.007415`, median `0.007017`, mae `0.018175`
- 60d: sample `8`, hit `1.0`, avg `0.072569`, median `0.073126`, mae `0.072569`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.000724, 'median_return': -0.000756, 'mean_absolute_return': 0.01704, 'max_adverse_excursion': -0.03272, 'max_favorable_excursion': 0.031732}, '5d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.010202, 'median_return': -0.006798, 'mean_absolute_return': 0.013629, 'max_adverse_excursion': -0.032974, 'max_favorable_excursion': 0.01371}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.004687, 'median_return': 0.004301, 'mean_absolute_return': 0.009806, 'max_adverse_excursion': -0.011849, 'max_favorable_excursion': 0.038296}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.007415, 'median_return': 0.007017, 'mean_absolute_return': 0.018175, 'max_adverse_excursion': -0.027614, 'max_favorable_excursion': 0.041903}, '60d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.072569, 'median_return': 0.073126, 'mean_absolute_return': 0.072569, 'max_adverse_excursion': 0.054522, 'max_favorable_excursion': 0.103268}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': -0.000997, 'median_return': 0.001471, 'mean_absolute_return': 0.020619, 'max_adverse_excursion': -0.060978, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.5972, 'avg_return': 0.006081, 'median_return': 0.003435, 'mean_absolute_return': 0.024294, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.070288}, '10d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.007267, 'median_return': 0.006183, 'mean_absolute_return': 0.029718, 'max_adverse_excursion': -0.136745, 'max_favorable_excursion': 0.111263}, '20d': {'sample_size': 72, 'hit_rate': 0.625, 'avg_return': 0.011676, 'median_return': 0.011091, 'mean_absolute_return': 0.045239, 'max_adverse_excursion': -0.207737, 'max_favorable_excursion': 0.11379}, '60d': {'sample_size': 72, 'hit_rate': 0.7778, 'avg_return': 0.051243, 'median_return': 0.066636, 'mean_absolute_return': 0.079073, 'max_adverse_excursion': -0.340852, 'max_favorable_excursion': 0.333515}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.5125}, '5d': {'sample_size': 80, 'hit_rate': 0.45}, '10d': {'sample_size': 80, 'hit_rate': 0.4125}, '20d': {'sample_size': 80, 'hit_rate': 0.375}, '60d': {'sample_size': 80, 'hit_rate': 0.2}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.1, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.1625, 'both_hit': 0, 'both_miss': 1}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.375, 'secondary_hit_rate': 0.625, 'primary_minus_secondary': -0.25, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.2, 'secondary_hit_rate': 0.8, 'primary_minus_secondary': -0.6, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': -0.001583, 'median_return': 0.004886, 'mean_absolute_return': 0.020251, 'max_adverse_excursion': -0.060289, 'max_favorable_excursion': 0.033003}, '5d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.005386, 'median_return': 0.003248, 'mean_absolute_return': 0.023336, 'max_adverse_excursion': -0.04267, 'max_favorable_excursion': 0.045434}, '10d': {'sample_size': 40, 'hit_rate': 0.6, 'avg_return': 0.014172, 'median_return': 0.006756, 'mean_absolute_return': 0.025437, 'max_adverse_excursion': -0.037736, 'max_favorable_excursion': 0.111263}, '20d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.023156, 'median_return': 0.016292, 'mean_absolute_return': 0.042371, 'max_adverse_excursion': -0.114731, 'max_favorable_excursion': 0.11379}, '60d': {'sample_size': 40, 'hit_rate': 0.75, 'avg_return': 0.044432, 'median_return': 0.058024, 'mean_absolute_return': 0.078048, 'max_adverse_excursion': -0.340852, 'max_favorable_excursion': 0.333515}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.000357, 'median_return': -0.001603, 'mean_absolute_return': 0.020271, 'max_adverse_excursion': -0.060978, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.003519, 'median_return': 0.003384, 'mean_absolute_return': 0.02312, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.070288}, '10d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': -0.000154, 'median_return': 0.004834, 'mean_absolute_return': 0.030017, 'max_adverse_excursion': -0.136745, 'max_favorable_excursion': 0.069699}, '20d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': -0.000656, 'median_return': 0.004818, 'mean_absolute_return': 0.042695, 'max_adverse_excursion': -0.207737, 'max_favorable_excursion': 0.089385}, '60d': {'sample_size': 40, 'hit_rate': 0.85, 'avg_return': 0.062319, 'median_return': 0.074922, 'mean_absolute_return': 0.078796, 'max_adverse_excursion': -0.087865, 'max_favorable_excursion': 0.207142}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `-0.001583`, median `0.004886`, mae `0.020251`
- 5d: sample `40`, hit `0.55`, avg `0.005386`, median `0.003248`, mae `0.023336`
- 10d: sample `40`, hit `0.6`, avg `0.014172`, median `0.006756`, mae `0.025437`
- 20d: sample `40`, hit `0.7`, avg `0.023156`, median `0.016292`, mae `0.042371`
- 60d: sample `40`, hit `0.75`, avg `0.044432`, median `0.058024`, mae `0.078048`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.000357`, median `-0.001603`, mae `0.020271`
- 5d: sample `40`, hit `0.55`, avg `0.003519`, median `0.003384`, mae `0.02312`
- 10d: sample `40`, hit `0.55`, avg `-0.000154`, median `0.004834`, mae `0.030017`
- 20d: sample `40`, hit `0.55`, avg `-0.000656`, median `0.004818`, mae `0.042695`
- 60d: sample `40`, hit `0.85`, avg `0.062319`, median `0.074922`, mae `0.078796`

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
- 3d: sample `40`, hit `0.45`, avg `-0.000357`, median `-0.001603`, mae `0.020271`
- 5d: sample `40`, hit `0.55`, avg `0.003519`, median `0.003384`, mae `0.02312`
- 10d: sample `40`, hit `0.55`, avg `-0.000154`, median `0.004834`, mae `0.030017`
- 20d: sample `40`, hit `0.55`, avg `-0.000656`, median `0.004818`, mae `0.042695`
- 60d: sample `40`, hit `0.85`, avg `0.062319`, median `0.074922`, mae `0.078796`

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
- 3d: sample `20`, hit `0.55`, avg `-0.000749`, median `0.006098`, mae `0.018198`
- 5d: sample `20`, hit `0.45`, avg `0.00206`, median `-0.000484`, mae `0.021032`
- 10d: sample `20`, hit `0.65`, avg `0.013352`, median `0.007259`, mae `0.021816`
- 20d: sample `20`, hit `0.8`, avg `0.030651`, median `0.03451`, mae `0.036167`
- 60d: sample `20`, hit `0.9`, avg `0.064973`, median `0.072365`, mae `0.066857`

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
- 3d: sample `80`, hit `0.4875`, avg `-0.00097`, median `-0.000422`, mae `0.020261`
- 5d: sample `80`, hit `0.55`, avg `0.004452`, median `0.003248`, mae `0.023228`
- 10d: sample `80`, hit `0.575`, avg `0.007009`, median `0.004834`, mae `0.027727`
- 20d: sample `80`, hit `0.625`, avg `0.01125`, median `0.009145`, mae `0.042533`
- 60d: sample `80`, hit `0.8`, avg `0.053376`, median `0.068046`, mae `0.078422`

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
- 3d: sample `80`, hit `0.4875`, avg `-0.00097`, median `-0.000422`, mae `0.020261`
- 5d: sample `80`, hit `0.55`, avg `0.004452`, median `0.003248`, mae `0.023228`
- 10d: sample `80`, hit `0.575`, avg `0.007009`, median `0.004834`, mae `0.027727`
- 20d: sample `80`, hit `0.625`, avg `0.01125`, median `0.009145`, mae `0.042533`
- 60d: sample `80`, hit `0.8`, avg `0.053376`, median `0.068046`, mae `0.078422`

- This report is not proof of alpha; it is a proxy check until forward-only samples mature.
- If strong/high-confirmation buckets do not beat weak/no-edge buckets, model confidence must remain capped.
- Forward completed samples are required before STRONG_EDGE or high-confidence buckets can be treated as validated.
- Breadth buckets remain not_enough_forward_samples until enough forward-only observations complete.
- Flow buckets are proxy-only until true fund-flow / positioning feeds are connected and forward validation matures.
