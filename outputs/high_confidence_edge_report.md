# High Confidence Edge Report

Generated at: `2026-12-31T11:37:00.316024+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `316`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `316`, gate `stronger_evidence`
- 5d: completed `316`, gate `stronger_evidence`
- 10d: completed `316`, gate `stronger_evidence`
- 20d: completed `316`, gate `stronger_evidence`
- 60d: completed `316`, gate `stronger_evidence`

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
- 3d: sample `20`, hit `0.3`, avg `-0.0104`, median `-0.010033`, mae `0.015338`
- 5d: sample `20`, hit `0.3`, avg `-0.012122`, median `-0.012956`, mae `0.017557`
- 10d: sample `20`, hit `0.35`, avg `-0.00271`, median `-0.006017`, mae `0.019608`
- 20d: sample `20`, hit `0.65`, avg `0.013097`, median `0.026531`, mae `0.033448`
- 60d: sample `20`, hit `0.5`, avg `0.018572`, median `0.012092`, mae `0.066155`

### WEAK_EDGE
- sample_size: `60`
- 3d: sample `60`, hit `0.45`, avg `-0.001785`, median `-0.003428`, mae `0.015896`
- 5d: sample `60`, hit `0.5`, avg `-0.002729`, median `0.000548`, mae `0.018903`
- 10d: sample `60`, hit `0.4833`, avg `-0.002411`, median `-0.00304`, mae `0.027188`
- 20d: sample `60`, hit `0.6167`, avg `0.010057`, median `0.017416`, mae `0.046333`
- 60d: sample `60`, hit `0.7333`, avg `0.042668`, median `0.057625`, mae `0.079994`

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
- 3d: sample `8`, hit `0.25`, avg `-0.010867`, median `-0.010033`, mae `0.013686`
- 5d: sample `8`, hit `0.25`, avg `-0.012589`, median `-0.012956`, mae `0.014215`
- 10d: sample `8`, hit `0.25`, avg `-0.008238`, median `-0.010456`, mae `0.015368`
- 20d: sample `8`, hit `0.5`, avg `0.003064`, median `0.012958`, mae `0.03434`
- 60d: sample `8`, hit `0.5`, avg `0.003783`, median `0.029831`, mae `0.074376`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.010867`, median `-0.010033`, mae `0.013686`
- 5d: sample `8`, hit `0.25`, avg `-0.012589`, median `-0.012956`, mae `0.014215`
- 10d: sample `8`, hit `0.25`, avg `-0.008238`, median `-0.010456`, mae `0.015368`
- 20d: sample `8`, hit `0.5`, avg `0.003064`, median `0.012958`, mae `0.03434`
- 60d: sample `8`, hit `0.5`, avg `0.003783`, median `0.029831`, mae `0.074376`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.3, 'avg_return': -0.0104, 'median_return': -0.010033, 'mean_absolute_return': 0.015338, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.017427}, '5d': {'sample_size': 20, 'hit_rate': 0.3, 'avg_return': -0.012122, 'median_return': -0.012956, 'mean_absolute_return': 0.017557, 'max_adverse_excursion': -0.042713, 'max_favorable_excursion': 0.023986}, '10d': {'sample_size': 20, 'hit_rate': 0.35, 'avg_return': -0.00271, 'median_return': -0.006017, 'mean_absolute_return': 0.019608, 'max_adverse_excursion': -0.049389, 'max_favorable_excursion': 0.035895}, '20d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.013097, 'median_return': 0.026531, 'mean_absolute_return': 0.033448, 'max_adverse_excursion': -0.047796, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.018572, 'median_return': 0.012092, 'mean_absolute_return': 0.066155, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.144029}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.010867, 'median_return': -0.010033, 'mean_absolute_return': 0.013686, 'max_adverse_excursion': -0.030499, 'max_favorable_excursion': 0.009718}, '5d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.012589, 'median_return': -0.012956, 'mean_absolute_return': 0.014215, 'max_adverse_excursion': -0.031628, 'max_favorable_excursion': 0.00609}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.008238, 'median_return': -0.010456, 'mean_absolute_return': 0.015368, 'max_adverse_excursion': -0.023505, 'max_favorable_excursion': 0.020918}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.003064, 'median_return': 0.012958, 'mean_absolute_return': 0.03434, 'max_adverse_excursion': -0.047316, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.003783, 'median_return': 0.029831, 'mean_absolute_return': 0.074376, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4306, 'avg_return': -0.003169, 'median_return': -0.003594, 'mean_absolute_return': 0.015986, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.4722, 'avg_return': -0.004242, 'median_return': -0.000379, 'mean_absolute_return': 0.01905, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.4722, 'avg_return': -0.001846, 'median_return': -0.003071, 'mean_absolute_return': 0.026396, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 72, 'hit_rate': 0.6389, 'avg_return': 0.011678, 'median_return': 0.020068, 'mean_absolute_return': 0.044086, 'max_adverse_excursion': -0.095492, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.6944, 'avg_return': 0.040295, 'median_return': 0.055067, 'mean_absolute_return': 0.076774, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.192595}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4375}, '5d': {'sample_size': 80, 'hit_rate': 0.4125}, '10d': {'sample_size': 80, 'hit_rate': 0.4}, '20d': {'sample_size': 80, 'hit_rate': 0.45}, '60d': {'sample_size': 80, 'hit_rate': 0.375}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.4625, 'primary_minus_secondary': -0.025, 'both_hit': 6, 'both_miss': 14}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.475, 'primary_minus_secondary': -0.0625, 'both_hit': 6, 'both_miss': 15}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': -0.125, 'both_hit': 7, 'both_miss': 13}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.625, 'primary_minus_secondary': -0.175, 'both_hit': 13, 'both_miss': 7}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.375, 'secondary_hit_rate': 0.625, 'primary_minus_secondary': -0.25, 'both_hit': 10, 'both_miss': 10}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.35, 'avg_return': -0.007088, 'median_return': -0.008307, 'mean_absolute_return': 0.012231, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.017427}, '5d': {'sample_size': 40, 'hit_rate': 0.375, 'avg_return': -0.009667, 'median_return': -0.006464, 'mean_absolute_return': 0.014481, 'max_adverse_excursion': -0.042713, 'max_favorable_excursion': 0.023986}, '10d': {'sample_size': 40, 'hit_rate': 0.35, 'avg_return': -0.004777, 'median_return': -0.007491, 'mean_absolute_return': 0.019611, 'max_adverse_excursion': -0.049389, 'max_favorable_excursion': 0.035901}, '20d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.002907, 'median_return': 0.020068, 'mean_absolute_return': 0.033367, 'max_adverse_excursion': -0.095492, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.019276, 'median_return': 0.029831, 'mean_absolute_return': 0.064167, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.144029}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': -0.000788, 'median_return': -0.003428, 'mean_absolute_return': 0.019282, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': -0.000487, 'median_return': 0.00175, 'mean_absolute_return': 0.022652, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': -0.000194, 'median_return': 0.004462, 'mean_absolute_return': 0.030976, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.018727, 'median_return': 0.019265, 'mean_absolute_return': 0.052856, 'max_adverse_excursion': -0.093242, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.8, 'avg_return': 0.054012, 'median_return': 0.058598, 'mean_absolute_return': 0.088902, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.192595}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.35`, avg `-0.007088`, median `-0.008307`, mae `0.012231`
- 5d: sample `40`, hit `0.375`, avg `-0.009667`, median `-0.006464`, mae `0.014481`
- 10d: sample `40`, hit `0.35`, avg `-0.004777`, median `-0.007491`, mae `0.019611`
- 20d: sample `40`, hit `0.575`, avg `0.002907`, median `0.020068`, mae `0.033367`
- 60d: sample `40`, hit `0.55`, avg `0.019276`, median `0.029831`, mae `0.064167`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.475`, avg `-0.000788`, median `-0.003428`, mae `0.019282`
- 5d: sample `40`, hit `0.525`, avg `-0.000487`, median `0.00175`, mae `0.022652`
- 10d: sample `40`, hit `0.55`, avg `-0.000194`, median `0.004462`, mae `0.030976`
- 20d: sample `40`, hit `0.675`, avg `0.018727`, median `0.019265`, mae `0.052856`
- 60d: sample `40`, hit `0.8`, avg `0.054012`, median `0.058598`, mae `0.088902`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.35`, avg `-0.007088`, median `-0.008307`, mae `0.012231`
- 5d: sample `40`, hit `0.375`, avg `-0.009667`, median `-0.006464`, mae `0.014481`
- 10d: sample `40`, hit `0.35`, avg `-0.004777`, median `-0.007491`, mae `0.019611`
- 20d: sample `40`, hit `0.575`, avg `0.002907`, median `0.020068`, mae `0.033367`
- 60d: sample `40`, hit `0.55`, avg `0.019276`, median `0.029831`, mae `0.064167`

### breadth_conflicted_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_confirmed_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.3`, avg `-0.0104`, median `-0.010033`, mae `0.015338`
- 5d: sample `20`, hit `0.3`, avg `-0.012122`, median `-0.012956`, mae `0.017557`
- 10d: sample `20`, hit `0.35`, avg `-0.00271`, median `-0.006017`, mae `0.019608`
- 20d: sample `20`, hit `0.65`, avg `0.013097`, median `0.026531`, mae `0.033448`
- 60d: sample `20`, hit `0.5`, avg `0.018572`, median `0.012092`, mae `0.066155`

### breadth_conflicted_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.35`, avg `-0.007088`, median `-0.008307`, mae `0.012231`
- 5d: sample `40`, hit `0.375`, avg `-0.009667`, median `-0.006464`, mae `0.014481`
- 10d: sample `40`, hit `0.35`, avg `-0.004777`, median `-0.007491`, mae `0.019611`
- 20d: sample `40`, hit `0.575`, avg `0.002907`, median `0.020068`, mae `0.033367`
- 60d: sample `40`, hit `0.55`, avg `0.019276`, median `0.029831`, mae `0.064167`

### bounce_without_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### trend_reversal_with_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.3`, avg `-0.0104`, median `-0.010033`, mae `0.015338`
- 5d: sample `20`, hit `0.3`, avg `-0.012122`, median `-0.012956`, mae `0.017557`
- 10d: sample `20`, hit `0.35`, avg `-0.00271`, median `-0.006017`, mae `0.019608`
- 20d: sample `20`, hit `0.65`, avg `0.013097`, median `0.026531`, mae `0.033448`
- 60d: sample `20`, hit `0.5`, avg `0.018572`, median `0.012092`, mae `0.066155`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `40`
- 3d: sample `40`, hit `0.475`, avg `-0.000788`, median `-0.003428`, mae `0.019282`
- 5d: sample `40`, hit `0.525`, avg `-0.000487`, median `0.00175`, mae `0.022652`
- 10d: sample `40`, hit `0.55`, avg `-0.000194`, median `0.004462`, mae `0.030976`
- 20d: sample `40`, hit `0.675`, avg `0.018727`, median `0.019265`, mae `0.052856`
- 60d: sample `40`, hit `0.8`, avg `0.054012`, median `0.058598`, mae `0.088902`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.35`, avg `-0.007088`, median `-0.008307`, mae `0.012231`
- 5d: sample `40`, hit `0.375`, avg `-0.009667`, median `-0.006464`, mae `0.014481`
- 10d: sample `40`, hit `0.35`, avg `-0.004777`, median `-0.007491`, mae `0.019611`
- 20d: sample `40`, hit `0.575`, avg `0.002907`, median `0.020068`, mae `0.033367`
- 60d: sample `40`, hit `0.55`, avg `0.019276`, median `0.029831`, mae `0.064167`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.4125`, avg `-0.003938`, median `-0.004565`, mae `0.015756`
- 5d: sample `80`, hit `0.45`, avg `-0.005077`, median `-0.002525`, mae `0.018566`
- 10d: sample `80`, hit `0.45`, avg `-0.002486`, median `-0.005891`, mae `0.025293`
- 20d: sample `80`, hit `0.625`, avg `0.010817`, median `0.019265`, mae `0.043112`
- 60d: sample `80`, hit `0.675`, avg `0.036644`, median `0.046132`, mae `0.076535`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `40`
- 3d: sample `40`, hit `0.35`, avg `-0.007088`, median `-0.008307`, mae `0.012231`
- 5d: sample `40`, hit `0.375`, avg `-0.009667`, median `-0.006464`, mae `0.014481`
- 10d: sample `40`, hit `0.35`, avg `-0.004777`, median `-0.007491`, mae `0.019611`
- 20d: sample `40`, hit `0.575`, avg `0.002907`, median `0.020068`, mae `0.033367`
- 60d: sample `40`, hit `0.55`, avg `0.019276`, median `0.029831`, mae `0.064167`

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
