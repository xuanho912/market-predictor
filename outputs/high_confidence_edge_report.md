# High Confidence Edge Report

Generated at: `2026-12-24T00:34:29.985452+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `296`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `296`, gate `stronger_evidence`
- 5d: completed `296`, gate `stronger_evidence`
- 10d: completed `296`, gate `stronger_evidence`
- 20d: completed `296`, gate `stronger_evidence`
- 60d: completed `296`, gate `stronger_evidence`

## By Edge Status

### STRONG_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### MODERATE_EDGE
- sample_size: `80`
- 3d: sample `80`, hit `0.475`, avg `-0.003252`, median `-0.00162`, mae `0.016812`
- 5d: sample `80`, hit `0.475`, avg `-0.004052`, median `-0.002525`, mae `0.020421`
- 10d: sample `80`, hit `0.35`, avg `-0.006996`, median `-0.010456`, mae `0.030849`
- 20d: sample `80`, hit `0.5125`, avg `-0.005676`, median `0.006421`, mae `0.046973`
- 60d: sample `80`, hit `0.5125`, avg `-8.4e-05`, median `0.004409`, mae `0.071457`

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
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `-0.002589`, median `0.001558`, mae `0.015913`
- 5d: sample `8`, hit `0.5`, avg `0.002204`, median `0.000415`, mae `0.015727`
- 10d: sample `8`, hit `0.375`, avg `0.002367`, median `-0.015123`, mae `0.026136`
- 20d: sample `8`, hit `0.625`, avg `0.008512`, median `0.022652`, mae `0.03673`
- 60d: sample `8`, hit `0.375`, avg `-0.008723`, median `-0.02013`, mae `0.060657`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `-0.002589`, median `0.001558`, mae `0.015913`
- 5d: sample `8`, hit `0.5`, avg `0.002204`, median `0.000415`, mae `0.015727`
- 10d: sample `8`, hit `0.375`, avg `0.002367`, median `-0.015123`, mae `0.026136`
- 20d: sample `8`, hit `0.625`, avg `0.008512`, median `0.022652`, mae `0.03673`
- 60d: sample `8`, hit `0.375`, avg `-0.008723`, median `-0.02013`, mae `0.060657`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 80, 'by_horizon': {'3d': {'sample_size': 80, 'hit_rate': 0.475, 'avg_return': -0.003252, 'median_return': -0.00162, 'mean_absolute_return': 0.016812, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 80, 'hit_rate': 0.475, 'avg_return': -0.004052, 'median_return': -0.002525, 'mean_absolute_return': 0.020421, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 80, 'hit_rate': 0.35, 'avg_return': -0.006996, 'median_return': -0.010456, 'mean_absolute_return': 0.030849, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 80, 'hit_rate': 0.5125, 'avg_return': -0.005676, 'median_return': 0.006421, 'mean_absolute_return': 0.046973, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 80, 'hit_rate': 0.5125, 'avg_return': -8.4e-05, 'median_return': 0.004409, 'mean_absolute_return': 0.071457, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.002589, 'median_return': 0.001558, 'mean_absolute_return': 0.015913, 'max_adverse_excursion': -0.030499, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.002204, 'median_return': 0.000415, 'mean_absolute_return': 0.015727, 'max_adverse_excursion': -0.031628, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.002367, 'median_return': -0.015123, 'mean_absolute_return': 0.026136, 'max_adverse_excursion': -0.023505, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.008512, 'median_return': 0.022652, 'mean_absolute_return': 0.03673, 'max_adverse_excursion': -0.047316, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.008723, 'median_return': -0.02013, 'mean_absolute_return': 0.060657, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.131774}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4722, 'avg_return': -0.003326, 'median_return': -0.00162, 'mean_absolute_return': 0.016912, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.4722, 'avg_return': -0.004747, 'median_return': -0.002525, 'mean_absolute_return': 0.020942, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.3472, 'avg_return': -0.008037, 'median_return': -0.010413, 'mean_absolute_return': 0.031373, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': -0.007252, 'median_return': 0.001463, 'mean_absolute_return': 0.048111, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.000876, 'median_return': 0.006294, 'mean_absolute_return': 0.072657, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.475}, '5d': {'sample_size': 80, 'hit_rate': 0.475}, '10d': {'sample_size': 80, 'hit_rate': 0.35}, '20d': {'sample_size': 80, 'hit_rate': 0.5125}, '60d': {'sample_size': 80, 'hit_rate': 0.5125}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.475, 'primary_minus_secondary': 0.0, 'both_hit': 18, 'both_miss': 22}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.075, 'both_hit': 21, 'both_miss': 19}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.4, 'primary_minus_secondary': -0.05, 'both_hit': 10, 'both_miss': 30}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.025, 'both_hit': 22, 'both_miss': 18}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.075, 'both_hit': 18, 'both_miss': 22}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': -0.002844, 'median_return': 0.000967, 'mean_absolute_return': 0.017979, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.005495, 'median_return': -0.004858, 'mean_absolute_return': 0.025782, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.009478, 'median_return': -0.001703, 'mean_absolute_return': 0.041323, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': -0.011611, 'median_return': -0.000786, 'mean_absolute_return': 0.060187, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.005946, 'median_return': 0.026715, 'mean_absolute_return': 0.085186, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.00366, 'median_return': -0.002654, 'mean_absolute_return': 0.015646, 'max_adverse_excursion': -0.036428, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': -0.002609, 'median_return': 0.000762, 'mean_absolute_return': 0.01506, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 40, 'hit_rate': 0.25, 'avg_return': -0.004514, 'median_return': -0.01051, 'mean_absolute_return': 0.020376, 'max_adverse_excursion': -0.035191, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.00026, 'median_return': 0.012291, 'mean_absolute_return': 0.033759, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.006115, 'median_return': -0.004982, 'mean_absolute_return': 0.057728, 'max_adverse_excursion': -0.158935, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.00366`, median `-0.002654`, mae `0.015646`
- 5d: sample `40`, hit `0.525`, avg `-0.002609`, median `0.000762`, mae `0.01506`
- 10d: sample `40`, hit `0.25`, avg `-0.004514`, median `-0.01051`, mae `0.020376`
- 20d: sample `40`, hit `0.55`, avg `0.00026`, median `0.012291`, mae `0.033759`
- 60d: sample `40`, hit `0.45`, avg `-0.006115`, median `-0.004982`, mae `0.057728`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.6`, avg `0.000266`, median `0.004977`, mae `0.020425`
- 5d: sample `20`, hit `0.55`, avg `-0.000291`, median `0.008036`, mae `0.029215`
- 10d: sample `20`, hit `0.55`, avg `-2e-05`, median `0.007952`, mae `0.043854`
- 20d: sample `20`, hit `0.5`, avg `0.009488`, median `0.006993`, mae `0.062897`
- 60d: sample `20`, hit `0.75`, avg `0.031764`, median `0.059829`, mae `0.098601`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.00366`, median `-0.002654`, mae `0.015646`
- 5d: sample `40`, hit `0.525`, avg `-0.002609`, median `0.000762`, mae `0.01506`
- 10d: sample `40`, hit `0.25`, avg `-0.004514`, median `-0.01051`, mae `0.020376`
- 20d: sample `40`, hit `0.55`, avg `0.00026`, median `0.012291`, mae `0.033759`
- 60d: sample `40`, hit `0.45`, avg `-0.006115`, median `-0.004982`, mae `0.057728`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.6`, avg `0.000266`, median `0.004977`, mae `0.020425`
- 5d: sample `20`, hit `0.55`, avg `-0.000291`, median `0.008036`, mae `0.029215`
- 10d: sample `20`, hit `0.55`, avg `-2e-05`, median `0.007952`, mae `0.043854`
- 20d: sample `20`, hit `0.5`, avg `0.009488`, median `0.006993`, mae `0.062897`
- 60d: sample `20`, hit `0.75`, avg `0.031764`, median `0.059829`, mae `0.098601`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.6`, avg `0.000266`, median `0.004977`, mae `0.020425`
- 5d: sample `20`, hit `0.55`, avg `-0.000291`, median `0.008036`, mae `0.029215`
- 10d: sample `20`, hit `0.55`, avg `-2e-05`, median `0.007952`, mae `0.043854`
- 20d: sample `20`, hit `0.5`, avg `0.009488`, median `0.006993`, mae `0.062897`
- 60d: sample `20`, hit `0.75`, avg `0.031764`, median `0.059829`, mae `0.098601`

### bounce_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.00366`, median `-0.002654`, mae `0.015646`
- 5d: sample `40`, hit `0.525`, avg `-0.002609`, median `0.000762`, mae `0.01506`
- 10d: sample `40`, hit `0.25`, avg `-0.004514`, median `-0.01051`, mae `0.020376`
- 20d: sample `40`, hit `0.55`, avg `0.00026`, median `0.012291`, mae `0.033759`
- 60d: sample `40`, hit `0.45`, avg `-0.006115`, median `-0.004982`, mae `0.057728`

### bounce_without_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.5`, avg `-0.002844`, median `0.000967`, mae `0.017979`
- 5d: sample `40`, hit `0.425`, avg `-0.005495`, median `-0.004858`, mae `0.025782`
- 10d: sample `40`, hit `0.45`, avg `-0.009478`, median `-0.001703`, mae `0.041323`
- 20d: sample `40`, hit `0.475`, avg `-0.011611`, median `-0.000786`, mae `0.060187`
- 60d: sample `40`, hit `0.575`, avg `0.005946`, median `0.026715`, mae `0.085186`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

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
- 3d: sample `40`, hit `0.45`, avg `-0.00366`, median `-0.002654`, mae `0.015646`
- 5d: sample `40`, hit `0.525`, avg `-0.002609`, median `0.000762`, mae `0.01506`
- 10d: sample `40`, hit `0.25`, avg `-0.004514`, median `-0.01051`, mae `0.020376`
- 20d: sample `40`, hit `0.55`, avg `0.00026`, median `0.012291`, mae `0.033759`
- 60d: sample `40`, hit `0.45`, avg `-0.006115`, median `-0.004982`, mae `0.057728`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.475`, avg `-0.003252`, median `-0.00162`, mae `0.016812`
- 5d: sample `80`, hit `0.475`, avg `-0.004052`, median `-0.002525`, mae `0.020421`
- 10d: sample `80`, hit `0.35`, avg `-0.006996`, median `-0.010456`, mae `0.030849`
- 20d: sample `80`, hit `0.5125`, avg `-0.005676`, median `0.006421`, mae `0.046973`
- 60d: sample `80`, hit `0.5125`, avg `-8.4e-05`, median `0.004409`, mae `0.071457`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `80`
- 3d: sample `80`, hit `0.475`, avg `-0.003252`, median `-0.00162`, mae `0.016812`
- 5d: sample `80`, hit `0.475`, avg `-0.004052`, median `-0.002525`, mae `0.020421`
- 10d: sample `80`, hit `0.35`, avg `-0.006996`, median `-0.010456`, mae `0.030849`
- 20d: sample `80`, hit `0.5125`, avg `-0.005676`, median `0.006421`, mae `0.046973`
- 60d: sample `80`, hit `0.5125`, avg `-8.4e-05`, median `0.004409`, mae `0.071457`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.475`, avg `-0.003252`, median `-0.00162`, mae `0.016812`
- 5d: sample `80`, hit `0.475`, avg `-0.004052`, median `-0.002525`, mae `0.020421`
- 10d: sample `80`, hit `0.35`, avg `-0.006996`, median `-0.010456`, mae `0.030849`
- 20d: sample `80`, hit `0.5125`, avg `-0.005676`, median `0.006421`, mae `0.046973`
- 60d: sample `80`, hit `0.5125`, avg `-8.4e-05`, median `0.004409`, mae `0.071457`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.475`, avg `-0.003252`, median `-0.00162`, mae `0.016812`
- 5d: sample `80`, hit `0.475`, avg `-0.004052`, median `-0.002525`, mae `0.020421`
- 10d: sample `80`, hit `0.35`, avg `-0.006996`, median `-0.010456`, mae `0.030849`
- 20d: sample `80`, hit `0.5125`, avg `-0.005676`, median `0.006421`, mae `0.046973`
- 60d: sample `80`, hit `0.5125`, avg `-8.4e-05`, median `0.004409`, mae `0.071457`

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
