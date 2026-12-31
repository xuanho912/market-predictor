# High Confidence Edge Report

Generated at: `2026-12-31T19:53:41.164253+00:00`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.003152`, median `0.000766`, mae `0.012666`
- 5d: sample `20`, hit `0.45`, avg `-0.007037`, median `-0.00244`, mae `0.011714`
- 10d: sample `20`, hit `0.35`, avg `-0.012285`, median `-0.013412`, mae `0.022677`
- 20d: sample `20`, hit `0.55`, avg `0.009531`, median `0.01927`, mae `0.030014`
- 60d: sample `20`, hit `0.6`, avg `0.021359`, median `0.040393`, mae `0.054367`

### WEAK_EDGE
- sample_size: `60`
- 3d: sample `60`, hit `0.4667`, avg `-0.001888`, median `-0.001797`, mae `0.017325`
- 5d: sample `60`, hit `0.4333`, avg `-0.007206`, median `-0.00789`, mae `0.022429`
- 10d: sample `60`, hit `0.3333`, avg `-0.007714`, median `-0.014739`, mae `0.033899`
- 20d: sample `60`, hit `0.4667`, avg `0.000739`, median `-0.001666`, mae `0.046752`
- 60d: sample `60`, hit `0.5333`, avg `0.000306`, median `0.02971`, mae `0.094092`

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
- 3d: sample `8`, hit `0.625`, avg `0.002412`, median `0.009176`, mae `0.012502`
- 5d: sample `8`, hit `0.5`, avg `-0.005432`, median `0.000688`, mae `0.010289`
- 10d: sample `8`, hit `0.25`, avg `-0.015708`, median `-0.013412`, mae `0.026106`
- 20d: sample `8`, hit `0.25`, avg `-0.011181`, median `-0.008452`, mae `0.031572`
- 60d: sample `8`, hit `0.5`, avg `0.008637`, median `0.004409`, mae `0.046416`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.625`, avg `0.002412`, median `0.009176`, mae `0.012502`
- 5d: sample `8`, hit `0.5`, avg `-0.005432`, median `0.000688`, mae `0.010289`
- 10d: sample `8`, hit `0.25`, avg `-0.015708`, median `-0.013412`, mae `0.026106`
- 20d: sample `8`, hit `0.25`, avg `-0.011181`, median `-0.008452`, mae `0.031572`
- 60d: sample `8`, hit `0.5`, avg `0.008637`, median `0.004409`, mae `0.046416`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.003152, 'median_return': 0.000766, 'mean_absolute_return': 0.012666, 'max_adverse_excursion': -0.031875, 'max_favorable_excursion': 0.023395}, '5d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.007037, 'median_return': -0.00244, 'mean_absolute_return': 0.011714, 'max_adverse_excursion': -0.033868, 'max_favorable_excursion': 0.013411}, '10d': {'sample_size': 20, 'hit_rate': 0.35, 'avg_return': -0.012285, 'median_return': -0.013412, 'mean_absolute_return': 0.022677, 'max_adverse_excursion': -0.06798, 'max_favorable_excursion': 0.035901}, '20d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.009531, 'median_return': 0.01927, 'mean_absolute_return': 0.030014, 'max_adverse_excursion': -0.074984, 'max_favorable_excursion': 0.063619}, '60d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.021359, 'median_return': 0.040393, 'mean_absolute_return': 0.054367, 'max_adverse_excursion': -0.060589, 'max_favorable_excursion': 0.117605}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.002412, 'median_return': 0.009176, 'mean_absolute_return': 0.012502, 'max_adverse_excursion': -0.016621, 'max_favorable_excursion': 0.023395}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.005432, 'median_return': 0.000688, 'mean_absolute_return': 0.010289, 'max_adverse_excursion': -0.033868, 'max_favorable_excursion': 0.010394}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.015708, 'median_return': -0.013412, 'mean_absolute_return': 0.026106, 'max_adverse_excursion': -0.06798, 'max_favorable_excursion': 0.035901}, '20d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.011181, 'median_return': -0.008452, 'mean_absolute_return': 0.031572, 'max_adverse_excursion': -0.074984, 'max_favorable_excursion': 0.042268}, '60d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.008637, 'median_return': 0.004409, 'mean_absolute_return': 0.046416, 'max_adverse_excursion': -0.060589, 'max_favorable_excursion': 0.098228}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': -0.002717, 'median_return': -0.002755, 'mean_absolute_return': 0.016567, 'max_adverse_excursion': -0.044671, 'max_favorable_excursion': 0.041771}, '5d': {'sample_size': 72, 'hit_rate': 0.4306, 'avg_return': -0.007356, 'median_return': -0.008093, 'mean_absolute_return': 0.020801, 'max_adverse_excursion': -0.079529, 'max_favorable_excursion': 0.051659}, '10d': {'sample_size': 72, 'hit_rate': 0.3472, 'avg_return': -0.008095, 'median_return': -0.014739, 'mean_absolute_return': 0.031647, 'max_adverse_excursion': -0.136745, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': 0.004506, 'median_return': 0.00745, 'mean_absolute_return': 0.043789, 'max_adverse_excursion': -0.118199, 'max_favorable_excursion': 0.152433}, '60d': {'sample_size': 72, 'hit_rate': 0.5556, 'avg_return': 0.005228, 'median_return': 0.029831, 'mean_absolute_return': 0.088355, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.525}, '5d': {'sample_size': 80, 'hit_rate': 0.5625}, '10d': {'sample_size': 80, 'hit_rate': 0.6625}, '20d': {'sample_size': 80, 'hit_rate': 0.5125}, '60d': {'sample_size': 80, 'hit_rate': 0.45}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_minus_secondary': 0.05, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.125, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.3375, 'primary_minus_secondary': 0.325, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.1, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.003152, 'median_return': 0.000766, 'mean_absolute_return': 0.012666, 'max_adverse_excursion': -0.031875, 'max_favorable_excursion': 0.023395}, '5d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.007037, 'median_return': -0.00244, 'mean_absolute_return': 0.011714, 'max_adverse_excursion': -0.033868, 'max_favorable_excursion': 0.013411}, '10d': {'sample_size': 20, 'hit_rate': 0.35, 'avg_return': -0.012285, 'median_return': -0.013412, 'mean_absolute_return': 0.022677, 'max_adverse_excursion': -0.06798, 'max_favorable_excursion': 0.035901}, '20d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.009531, 'median_return': 0.01927, 'mean_absolute_return': 0.030014, 'max_adverse_excursion': -0.074984, 'max_favorable_excursion': 0.063619}, '60d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.021359, 'median_return': 0.040393, 'mean_absolute_return': 0.054367, 'max_adverse_excursion': -0.060589, 'max_favorable_excursion': 0.117605}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.001888, 'median_return': -0.001797, 'mean_absolute_return': 0.017325, 'max_adverse_excursion': -0.044671, 'max_favorable_excursion': 0.041771}, '5d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': -0.007206, 'median_return': -0.00789, 'mean_absolute_return': 0.022429, 'max_adverse_excursion': -0.079529, 'max_favorable_excursion': 0.051659}, '10d': {'sample_size': 60, 'hit_rate': 0.3333, 'avg_return': -0.007714, 'median_return': -0.014739, 'mean_absolute_return': 0.033899, 'max_adverse_excursion': -0.136745, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': 0.000739, 'median_return': -0.001666, 'mean_absolute_return': 0.046752, 'max_adverse_excursion': -0.118199, 'max_favorable_excursion': 0.152433}, '60d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': 0.000306, 'median_return': 0.02971, 'mean_absolute_return': 0.094092, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.5`, avg `-0.00363`, median `0.000766`, mae `0.014794`
- 5d: sample `40`, hit `0.45`, avg `-0.007814`, median `-0.004438`, mae `0.013456`
- 10d: sample `40`, hit `0.3`, avg `-0.010593`, median `-0.013412`, mae `0.020886`
- 20d: sample `40`, hit `0.5`, avg `0.006815`, median `0.006559`, mae `0.029473`
- 60d: sample `40`, hit `0.55`, avg `0.015015`, median `0.029164`, mae `0.061092`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.000778`, median `-0.001797`, mae `0.017527`
- 5d: sample `40`, hit `0.425`, avg `-0.006514`, median `-0.008093`, mae `0.026044`
- 10d: sample `40`, hit `0.375`, avg `-0.00712`, median `-0.014881`, mae `0.041301`
- 20d: sample `40`, hit `0.475`, avg `-0.000941`, median `-0.00018`, mae `0.055662`
- 60d: sample `40`, hit `0.55`, avg `-0.003877`, median `0.032612`, mae `0.10723`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.003152`, median `0.000766`, mae `0.012666`
- 5d: sample `20`, hit `0.45`, avg `-0.007037`, median `-0.00244`, mae `0.011714`
- 10d: sample `20`, hit `0.35`, avg `-0.012285`, median `-0.013412`, mae `0.022677`
- 20d: sample `20`, hit `0.55`, avg `0.009531`, median `0.01927`, mae `0.030014`
- 60d: sample `20`, hit `0.6`, avg `0.021359`, median `0.040393`, mae `0.054367`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.003152`, median `0.000766`, mae `0.012666`
- 5d: sample `20`, hit `0.45`, avg `-0.007037`, median `-0.00244`, mae `0.011714`
- 10d: sample `20`, hit `0.35`, avg `-0.012285`, median `-0.013412`, mae `0.022677`
- 20d: sample `20`, hit `0.55`, avg `0.009531`, median `0.01927`, mae `0.030014`
- 60d: sample `20`, hit `0.6`, avg `0.021359`, median `0.040393`, mae `0.054367`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.000778`, median `-0.001797`, mae `0.017527`
- 5d: sample `40`, hit `0.425`, avg `-0.006514`, median `-0.008093`, mae `0.026044`
- 10d: sample `40`, hit `0.375`, avg `-0.00712`, median `-0.014881`, mae `0.041301`
- 20d: sample `40`, hit `0.475`, avg `-0.000941`, median `-0.00018`, mae `0.055662`
- 60d: sample `40`, hit `0.55`, avg `-0.003877`, median `0.032612`, mae `0.10723`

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
- 3d: sample `80`, hit `0.475`, avg `-0.002204`, median `-0.001797`, mae `0.01616`
- 5d: sample `80`, hit `0.4375`, avg `-0.007164`, median `-0.006464`, mae `0.01975`
- 10d: sample `80`, hit `0.3375`, avg `-0.008856`, median `-0.014739`, mae `0.031093`
- 20d: sample `80`, hit `0.4875`, avg `0.002937`, median `-0.00018`, mae `0.042568`
- 60d: sample `80`, hit `0.55`, avg `0.005569`, median `0.02971`, mae `0.084161`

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
