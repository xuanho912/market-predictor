# High Confidence Edge Report

Generated at: `2026-12-24T07:31:12.368611+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `300`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `300`, gate `stronger_evidence`
- 5d: completed `300`, gate `stronger_evidence`
- 10d: completed `300`, gate `stronger_evidence`
- 20d: completed `300`, gate `stronger_evidence`
- 60d: completed `300`, gate `stronger_evidence`

## By Edge Status

### STRONG_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### MODERATE_EDGE
- sample_size: `60`
- 3d: sample `60`, hit `0.5167`, avg `-0.001221`, median `0.000603`, mae `0.016713`
- 5d: sample `60`, hit `0.5167`, avg `-0.001529`, median `0.000762`, mae `0.01935`
- 10d: sample `60`, hit `0.35`, avg `-7.8e-05`, median `-0.009882`, mae `0.026972`
- 20d: sample `60`, hit `0.5667`, avg `0.00709`, median `0.012599`, mae `0.044346`
- 60d: sample `60`, hit `0.5667`, avg `0.010445`, median `0.018072`, mae `0.074009`

### WEAK_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.4`, avg `-0.005479`, median `-0.003723`, mae `0.013891`
- 5d: sample `20`, hit `0.3`, avg `-0.011207`, median `-0.013323`, mae `0.019844`
- 10d: sample `20`, hit `0.3`, avg `-0.014964`, median `-0.02395`, mae `0.030695`
- 20d: sample `20`, hit `0.4`, avg `-0.035355`, median `-0.044361`, mae `0.056514`
- 60d: sample `20`, hit `0.35`, avg `-0.028302`, median `-0.049003`, mae `0.079473`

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
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': -0.001221, 'median_return': 0.000603, 'mean_absolute_return': 0.016713, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': -0.001529, 'median_return': 0.000762, 'mean_absolute_return': 0.01935, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 60, 'hit_rate': 0.35, 'avg_return': -7.8e-05, 'median_return': -0.009882, 'mean_absolute_return': 0.026972, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.00709, 'median_return': 0.012599, 'mean_absolute_return': 0.044346, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.010445, 'median_return': 0.018072, 'mean_absolute_return': 0.074009, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.002589, 'median_return': 0.001558, 'mean_absolute_return': 0.015913, 'max_adverse_excursion': -0.030499, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.002204, 'median_return': 0.000415, 'mean_absolute_return': 0.015727, 'max_adverse_excursion': -0.031628, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.002367, 'median_return': -0.015123, 'mean_absolute_return': 0.026136, 'max_adverse_excursion': -0.023505, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.008512, 'median_return': 0.022652, 'mean_absolute_return': 0.03673, 'max_adverse_excursion': -0.047316, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.008723, 'median_return': -0.02013, 'mean_absolute_return': 0.060657, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.131774}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.002252, 'median_return': -0.001347, 'mean_absolute_return': 0.016018, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': -0.004632, 'median_return': -0.003452, 'mean_absolute_return': 0.01989, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.3333, 'avg_return': -0.004484, 'median_return': -0.010413, 'mean_absolute_return': 0.0281, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': -0.004858, 'median_return': 0.006421, 'mean_absolute_return': 0.048572, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.001811, 'median_return': 0.006294, 'mean_absolute_return': 0.07701, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4875}, '5d': {'sample_size': 80, 'hit_rate': 0.4625}, '10d': {'sample_size': 80, 'hit_rate': 0.3375}, '20d': {'sample_size': 80, 'hit_rate': 0.525}, '60d': {'sample_size': 80, 'hit_rate': 0.5125}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.05, 'both_hit': 31, 'both_miss': 29}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.1, 'both_hit': 31, 'both_miss': 29}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.3375, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': -0.1, 'both_hit': 21, 'both_miss': 39}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.05, 'both_hit': 34, 'both_miss': 26}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.5875, 'primary_minus_secondary': -0.075, 'both_hit': 34, 'both_miss': 26}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': -0.000774, 'median_return': 0.002101, 'mean_absolute_return': 0.016506, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.004456, 'median_return': -0.003948, 'mean_absolute_return': 0.023916, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.003016, 'median_return': -0.00659, 'mean_absolute_return': 0.035498, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': -0.008341, 'median_return': -0.000786, 'mean_absolute_return': 0.060356, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.004141, 'median_return': 0.028986, 'mean_absolute_return': 0.091447, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.003797, 'median_return': -0.002654, 'mean_absolute_return': 0.01551, 'max_adverse_excursion': -0.036428, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': -0.003441, 'median_return': 0.000415, 'mean_absolute_return': 0.015031, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 40, 'hit_rate': 0.25, 'avg_return': -0.004582, 'median_return': -0.01051, 'mean_absolute_return': 0.020308, 'max_adverse_excursion': -0.035191, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.001299, 'median_return': 0.012958, 'mean_absolute_return': 0.034419, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': -0.002625, 'median_return': -0.003049, 'mean_absolute_return': 0.059302, 'max_adverse_excursion': -0.158935, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.003797`, median `-0.002654`, mae `0.01551`
- 5d: sample `40`, hit `0.5`, avg `-0.003441`, median `0.000415`, mae `0.015031`
- 10d: sample `40`, hit `0.25`, avg `-0.004582`, median `-0.01051`, mae `0.020308`
- 20d: sample `40`, hit `0.575`, avg `0.001299`, median `0.012958`, mae `0.034419`
- 60d: sample `40`, hit `0.475`, avg `-0.002625`, median `-0.003049`, mae `0.059302`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.003931`, median `0.005213`, mae `0.01912`
- 5d: sample `20`, hit `0.55`, avg `0.002294`, median `0.008922`, mae `0.027989`
- 10d: sample `20`, hit `0.55`, avg `0.008932`, median `0.009955`, mae `0.040301`
- 20d: sample `20`, hit `0.55`, avg `0.018672`, median `0.012599`, mae `0.064198`
- 60d: sample `20`, hit `0.75`, avg `0.036584`, median `0.059829`, mae `0.103421`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.003797`, median `-0.002654`, mae `0.01551`
- 5d: sample `40`, hit `0.5`, avg `-0.003441`, median `0.000415`, mae `0.015031`
- 10d: sample `40`, hit `0.25`, avg `-0.004582`, median `-0.01051`, mae `0.020308`
- 20d: sample `40`, hit `0.575`, avg `0.001299`, median `0.012958`, mae `0.034419`
- 60d: sample `40`, hit `0.475`, avg `-0.002625`, median `-0.003049`, mae `0.059302`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.003931`, median `0.005213`, mae `0.01912`
- 5d: sample `20`, hit `0.55`, avg `0.002294`, median `0.008922`, mae `0.027989`
- 10d: sample `20`, hit `0.55`, avg `0.008932`, median `0.009955`, mae `0.040301`
- 20d: sample `20`, hit `0.55`, avg `0.018672`, median `0.012599`, mae `0.064198`
- 60d: sample `20`, hit `0.75`, avg `0.036584`, median `0.059829`, mae `0.103421`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.003797`, median `-0.002654`, mae `0.01551`
- 5d: sample `40`, hit `0.5`, avg `-0.003441`, median `0.000415`, mae `0.015031`
- 10d: sample `40`, hit `0.25`, avg `-0.004582`, median `-0.01051`, mae `0.020308`
- 20d: sample `40`, hit `0.575`, avg `0.001299`, median `0.012958`, mae `0.034419`
- 60d: sample `40`, hit `0.475`, avg `-0.002625`, median `-0.003049`, mae `0.059302`

### bounce_without_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `-0.000774`, median `0.002101`, mae `0.016506`
- 5d: sample `40`, hit `0.425`, avg `-0.004456`, median `-0.003948`, mae `0.023916`
- 10d: sample `40`, hit `0.425`, avg `-0.003016`, median `-0.00659`, mae `0.035498`
- 20d: sample `40`, hit `0.475`, avg `-0.008341`, median `-0.000786`, mae `0.060356`
- 60d: sample `40`, hit `0.55`, avg `0.004141`, median `0.028986`, mae `0.091447`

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
- 3d: sample `40`, hit `0.45`, avg `-0.003797`, median `-0.002654`, mae `0.01551`
- 5d: sample `40`, hit `0.5`, avg `-0.003441`, median `0.000415`, mae `0.015031`
- 10d: sample `40`, hit `0.25`, avg `-0.004582`, median `-0.01051`, mae `0.020308`
- 20d: sample `40`, hit `0.575`, avg `0.001299`, median `0.012958`, mae `0.034419`
- 60d: sample `40`, hit `0.475`, avg `-0.002625`, median `-0.003049`, mae `0.059302`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.002285`, median `-0.001347`, mae `0.016008`
- 5d: sample `80`, hit `0.4625`, avg `-0.003949`, median `-0.003452`, mae `0.019474`
- 10d: sample `80`, hit `0.3375`, avg `-0.003799`, median `-0.010456`, mae `0.027903`
- 20d: sample `80`, hit `0.525`, avg `-0.003521`, median `0.006993`, mae `0.047388`
- 60d: sample `80`, hit `0.5125`, avg `0.000758`, median `0.004409`, mae `0.075375`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.002285`, median `-0.001347`, mae `0.016008`
- 5d: sample `80`, hit `0.4625`, avg `-0.003949`, median `-0.003452`, mae `0.019474`
- 10d: sample `80`, hit `0.3375`, avg `-0.003799`, median `-0.010456`, mae `0.027903`
- 20d: sample `80`, hit `0.525`, avg `-0.003521`, median `0.006993`, mae `0.047388`
- 60d: sample `80`, hit `0.5125`, avg `0.000758`, median `0.004409`, mae `0.075375`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.002285`, median `-0.001347`, mae `0.016008`
- 5d: sample `80`, hit `0.4625`, avg `-0.003949`, median `-0.003452`, mae `0.019474`
- 10d: sample `80`, hit `0.3375`, avg `-0.003799`, median `-0.010456`, mae `0.027903`
- 20d: sample `80`, hit `0.525`, avg `-0.003521`, median `0.006993`, mae `0.047388`
- 60d: sample `80`, hit `0.5125`, avg `0.000758`, median `0.004409`, mae `0.075375`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.002285`, median `-0.001347`, mae `0.016008`
- 5d: sample `80`, hit `0.4625`, avg `-0.003949`, median `-0.003452`, mae `0.019474`
- 10d: sample `80`, hit `0.3375`, avg `-0.003799`, median `-0.010456`, mae `0.027903`
- 20d: sample `80`, hit `0.525`, avg `-0.003521`, median `0.006993`, mae `0.047388`
- 60d: sample `80`, hit `0.5125`, avg `0.000758`, median `0.004409`, mae `0.075375`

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
