# High Confidence Edge Report

Generated at: `2026-12-30T03:28:54.704509+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `312`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `312`, gate `stronger_evidence`
- 5d: completed `312`, gate `stronger_evidence`
- 10d: completed `312`, gate `stronger_evidence`
- 20d: completed `312`, gate `stronger_evidence`
- 60d: completed `312`, gate `stronger_evidence`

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
- 3d: sample `60`, hit `0.5`, avg `-0.002572`, median `0.000201`, mae `0.015893`
- 5d: sample `60`, hit `0.4833`, avg `-0.005117`, median `-0.002418`, mae `0.017238`
- 10d: sample `60`, hit `0.35`, avg `-0.003373`, median `-0.010456`, mae `0.023648`
- 20d: sample `60`, hit `0.5667`, avg `0.005628`, median `0.012117`, mae `0.039543`
- 60d: sample `60`, hit `0.6167`, avg `0.006833`, median `0.028986`, mae `0.072676`

### WEAK_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `-0.002171`, median `0.000744`, mae `0.009282`
- 5d: sample `20`, hit `0.35`, avg `-0.007659`, median `-0.003585`, mae `0.017077`
- 10d: sample `20`, hit `0.15`, avg `-0.024175`, median `-0.027945`, mae `0.027948`
- 20d: sample `20`, hit `0.25`, avg `-0.042658`, median `-0.047612`, mae `0.056075`
- 60d: sample `20`, hit `0.3`, avg `-0.051755`, median `-0.068773`, mae `0.088426`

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
- 3d: sample `8`, hit `0.375`, avg `-0.007336`, median `-0.009383`, mae `0.013675`
- 5d: sample `8`, hit `0.25`, avg `-0.01087`, median `-0.004989`, mae `0.012242`
- 10d: sample `8`, hit `0.25`, avg `-0.008041`, median `-0.011432`, mae `0.014749`
- 20d: sample `8`, hit `0.625`, avg `0.011605`, median `0.022652`, mae `0.032163`
- 60d: sample `8`, hit `0.625`, avg `0.021654`, median `0.037425`, mae `0.068021`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.007336`, median `-0.009383`, mae `0.013675`
- 5d: sample `8`, hit `0.25`, avg `-0.01087`, median `-0.004989`, mae `0.012242`
- 10d: sample `8`, hit `0.25`, avg `-0.008041`, median `-0.011432`, mae `0.014749`
- 20d: sample `8`, hit `0.625`, avg `0.011605`, median `0.022652`, mae `0.032163`
- 60d: sample `8`, hit `0.625`, avg `0.021654`, median `0.037425`, mae `0.068021`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': -0.002572, 'median_return': 0.000201, 'mean_absolute_return': 0.015893, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 60, 'hit_rate': 0.4833, 'avg_return': -0.005117, 'median_return': -0.002418, 'mean_absolute_return': 0.017238, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 60, 'hit_rate': 0.35, 'avg_return': -0.003373, 'median_return': -0.010456, 'mean_absolute_return': 0.023648, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.005628, 'median_return': 0.012117, 'mean_absolute_return': 0.039543, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.6167, 'avg_return': 0.006833, 'median_return': 0.028986, 'mean_absolute_return': 0.072676, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.192595}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.007336, 'median_return': -0.009383, 'mean_absolute_return': 0.013675, 'max_adverse_excursion': -0.030499, 'max_favorable_excursion': 0.020012}, '5d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.01087, 'median_return': -0.004989, 'mean_absolute_return': 0.012242, 'max_adverse_excursion': -0.031628, 'max_favorable_excursion': 0.005072}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.008041, 'median_return': -0.011432, 'mean_absolute_return': 0.014749, 'max_adverse_excursion': -0.023505, 'max_favorable_excursion': 0.019233}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.011605, 'median_return': 0.022652, 'mean_absolute_return': 0.032163, 'max_adverse_excursion': -0.047316, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.021654, 'median_return': 0.037425, 'mean_absolute_return': 0.068021, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': -0.001931, 'median_return': 0.000707, 'mean_absolute_return': 0.014303, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.4722, 'avg_return': -0.005183, 'median_return': -0.002418, 'mean_absolute_return': 0.017748, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.3056, 'avg_return': -0.008632, 'median_return': -0.013317, 'mean_absolute_return': 0.025831, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 72, 'hit_rate': 0.4722, 'avg_return': -0.008449, 'median_return': -0.001203, 'mean_absolute_return': 0.044955, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': -0.011088, 'median_return': 0.004743, 'mean_absolute_return': 0.077568, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.192595}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4625}, '5d': {'sample_size': 80, 'hit_rate': 0.525}, '10d': {'sample_size': 80, 'hit_rate': 0.45}, '20d': {'sample_size': 80, 'hit_rate': 0.5375}, '60d': {'sample_size': 80, 'hit_rate': 0.5125}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.075, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_minus_secondary': 0.05, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.1, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_minus_secondary': 0.075, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.002397, 'median_return': 0.00558, 'mean_absolute_return': 0.017439, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.00168, 'median_return': 0.000863, 'mean_absolute_return': 0.022483, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.005581, 'median_return': 0.006604, 'mean_absolute_return': 0.031649, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.016081, 'median_return': 0.014295, 'mean_absolute_return': 0.054276, 'max_adverse_excursion': -0.106459, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.013687, 'median_return': 0.035245, 'mean_absolute_return': 0.092065, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.192595}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': -0.004094, 'median_return': 0.000201, 'mean_absolute_return': 0.013174, 'max_adverse_excursion': -0.040531, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': -0.007109, 'median_return': -0.003452, 'mean_absolute_return': 0.015436, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 60, 'hit_rate': 0.2167, 'avg_return': -0.013292, 'median_return': -0.015123, 'mean_absolute_return': 0.022415, 'max_adverse_excursion': -0.073108, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': -0.013951, 'median_return': -0.003522, 'mean_absolute_return': 0.040143, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.014981, 'median_return': -0.004982, 'mean_absolute_return': 0.071463, 'max_adverse_excursion': -0.203511, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.475`, avg `-0.005056`, median `-0.001428`, mae `0.01512`
- 5d: sample `40`, hit `0.475`, avg `-0.006835`, median `-0.00244`, mae `0.014615`
- 10d: sample `40`, hit `0.25`, avg `-0.00785`, median `-0.013317`, mae `0.019648`
- 20d: sample `40`, hit `0.525`, avg `0.000402`, median `0.006421`, mae `0.032177`
- 60d: sample `40`, hit `0.55`, avg `0.003406`, median `0.006294`, mae `0.062982`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `0.000113`, median `0.002101`, mae `0.01336`
- 5d: sample `40`, hit `0.425`, avg `-0.004669`, median `-0.003452`, mae `0.01978`
- 10d: sample `40`, hit `0.35`, avg `-0.009297`, median `-0.012743`, mae `0.029798`
- 20d: sample `40`, hit `0.45`, avg `-0.013289`, median `-0.002251`, mae `0.055175`
- 60d: sample `40`, hit `0.525`, avg `-0.019034`, median `0.019812`, mae `0.090245`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.475`, avg `-0.005056`, median `-0.001428`, mae `0.01512`
- 5d: sample `40`, hit `0.475`, avg `-0.006835`, median `-0.00244`, mae `0.014615`
- 10d: sample `40`, hit `0.25`, avg `-0.00785`, median `-0.013317`, mae `0.019648`
- 20d: sample `40`, hit `0.525`, avg `0.000402`, median `0.006421`, mae `0.032177`
- 60d: sample `40`, hit `0.55`, avg `0.003406`, median `0.006294`, mae `0.062982`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.002397`, median `0.00558`, mae `0.017439`
- 5d: sample `20`, hit `0.5`, avg `-0.00168`, median `0.000863`, mae `0.022483`
- 10d: sample `20`, hit `0.55`, avg `0.005581`, median `0.006604`, mae `0.031649`
- 20d: sample `20`, hit `0.65`, avg `0.016081`, median `0.014295`, mae `0.054276`
- 60d: sample `20`, hit `0.75`, avg `0.013687`, median `0.035245`, mae `0.092065`

### bounce_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.475`, avg `-0.005056`, median `-0.001428`, mae `0.01512`
- 5d: sample `40`, hit `0.475`, avg `-0.006835`, median `-0.00244`, mae `0.014615`
- 10d: sample `40`, hit `0.25`, avg `-0.00785`, median `-0.013317`, mae `0.019648`
- 20d: sample `40`, hit `0.525`, avg `0.000402`, median `0.006421`, mae `0.032177`
- 60d: sample `40`, hit `0.55`, avg `0.003406`, median `0.006294`, mae `0.062982`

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
- 3d: sample `40`, hit `0.55`, avg `0.000113`, median `0.002101`, mae `0.01336`
- 5d: sample `40`, hit `0.425`, avg `-0.004669`, median `-0.003452`, mae `0.01978`
- 10d: sample `40`, hit `0.35`, avg `-0.009297`, median `-0.012743`, mae `0.029798`
- 20d: sample `40`, hit `0.45`, avg `-0.013289`, median `-0.002251`, mae `0.055175`
- 60d: sample `40`, hit `0.525`, avg `-0.019034`, median `0.019812`, mae `0.090245`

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
- 3d: sample `40`, hit `0.475`, avg `-0.005056`, median `-0.001428`, mae `0.01512`
- 5d: sample `40`, hit `0.475`, avg `-0.006835`, median `-0.00244`, mae `0.014615`
- 10d: sample `40`, hit `0.25`, avg `-0.00785`, median `-0.013317`, mae `0.019648`
- 20d: sample `40`, hit `0.525`, avg `0.000402`, median `0.006421`, mae `0.032177`
- 60d: sample `40`, hit `0.55`, avg `0.003406`, median `0.006294`, mae `0.062982`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.5125`, avg `-0.002471`, median `0.000603`, mae `0.01424`
- 5d: sample `80`, hit `0.45`, avg `-0.005752`, median `-0.002525`, mae `0.017197`
- 10d: sample `80`, hit `0.3`, avg `-0.008573`, median `-0.013317`, mae `0.024723`
- 20d: sample `80`, hit `0.4875`, avg `-0.006443`, median `-0.000786`, mae `0.043676`
- 60d: sample `80`, hit `0.5375`, avg `-0.007814`, median `0.006294`, mae `0.076613`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `40`
- 3d: sample `40`, hit `0.475`, avg `-0.005056`, median `-0.001428`, mae `0.01512`
- 5d: sample `40`, hit `0.475`, avg `-0.006835`, median `-0.00244`, mae `0.014615`
- 10d: sample `40`, hit `0.25`, avg `-0.00785`, median `-0.013317`, mae `0.019648`
- 20d: sample `40`, hit `0.525`, avg `0.000402`, median `0.006421`, mae `0.032177`
- 60d: sample `40`, hit `0.55`, avg `0.003406`, median `0.006294`, mae `0.062982`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.5125`, avg `-0.002471`, median `0.000603`, mae `0.01424`
- 5d: sample `80`, hit `0.45`, avg `-0.005752`, median `-0.002525`, mae `0.017197`
- 10d: sample `80`, hit `0.3`, avg `-0.008573`, median `-0.013317`, mae `0.024723`
- 20d: sample `80`, hit `0.4875`, avg `-0.006443`, median `-0.000786`, mae `0.043676`
- 60d: sample `80`, hit `0.5375`, avg `-0.007814`, median `0.006294`, mae `0.076613`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `40`
- 3d: sample `40`, hit `0.475`, avg `-0.005056`, median `-0.001428`, mae `0.01512`
- 5d: sample `40`, hit `0.475`, avg `-0.006835`, median `-0.00244`, mae `0.014615`
- 10d: sample `40`, hit `0.25`, avg `-0.00785`, median `-0.013317`, mae `0.019648`
- 20d: sample `40`, hit `0.525`, avg `0.000402`, median `0.006421`, mae `0.032177`
- 60d: sample `40`, hit `0.55`, avg `0.003406`, median `0.006294`, mae `0.062982`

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
