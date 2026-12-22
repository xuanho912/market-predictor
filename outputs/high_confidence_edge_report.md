# High Confidence Edge Report

Generated at: `2026-12-22T02:53:18.509481+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `292`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `292`, gate `stronger_evidence`
- 5d: completed `292`, gate `stronger_evidence`
- 10d: completed `292`, gate `stronger_evidence`
- 20d: completed `292`, gate `stronger_evidence`
- 60d: completed `292`, gate `stronger_evidence`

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
- 3d: sample `80`, hit `0.4625`, avg `-0.002493`, median `-0.003428`, mae `0.015491`
- 5d: sample `80`, hit `0.425`, avg `-0.006307`, median `-0.004989`, mae `0.020878`
- 10d: sample `80`, hit `0.375`, avg `-0.013432`, median `-0.013412`, mae `0.034812`
- 20d: sample `80`, hit `0.475`, avg `-0.012528`, median `-0.001666`, mae `0.04984`
- 60d: sample `80`, hit `0.575`, avg `0.000305`, median `0.009092`, mae `0.072421`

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
- 3d: sample `8`, hit `0.5`, avg `-0.001968`, median `0.001558`, mae `0.014673`
- 5d: sample `8`, hit `0.5`, avg `0.002468`, median `0.018379`, mae `0.023517`
- 10d: sample `8`, hit `0.625`, avg `0.007641`, median `0.018897`, mae `0.037736`
- 20d: sample `8`, hit `0.75`, avg `0.022063`, median `0.026531`, mae `0.035682`
- 60d: sample `8`, hit `0.625`, avg `0.017563`, median `0.029831`, mae `0.070032`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `-0.001968`, median `0.001558`, mae `0.014673`
- 5d: sample `8`, hit `0.5`, avg `0.002468`, median `0.018379`, mae `0.023517`
- 10d: sample `8`, hit `0.625`, avg `0.007641`, median `0.018897`, mae `0.037736`
- 20d: sample `8`, hit `0.75`, avg `0.022063`, median `0.026531`, mae `0.035682`
- 60d: sample `8`, hit `0.625`, avg `0.017563`, median `0.029831`, mae `0.070032`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 80, 'by_horizon': {'3d': {'sample_size': 80, 'hit_rate': 0.4625, 'avg_return': -0.002493, 'median_return': -0.003428, 'mean_absolute_return': 0.015491, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 80, 'hit_rate': 0.425, 'avg_return': -0.006307, 'median_return': -0.004989, 'mean_absolute_return': 0.020878, 'max_adverse_excursion': -0.062419, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 80, 'hit_rate': 0.375, 'avg_return': -0.013432, 'median_return': -0.013412, 'mean_absolute_return': 0.034812, 'max_adverse_excursion': -0.106943, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 80, 'hit_rate': 0.475, 'avg_return': -0.012528, 'median_return': -0.001666, 'mean_absolute_return': 0.04984, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 80, 'hit_rate': 0.575, 'avg_return': 0.000305, 'median_return': 0.009092, 'mean_absolute_return': 0.072421, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.202437}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.001968, 'median_return': 0.001558, 'mean_absolute_return': 0.014673, 'max_adverse_excursion': -0.030499, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.002468, 'median_return': 0.018379, 'mean_absolute_return': 0.023517, 'max_adverse_excursion': -0.034548, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.007641, 'median_return': 0.018897, 'mean_absolute_return': 0.037736, 'max_adverse_excursion': -0.085295, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.022063, 'median_return': 0.026531, 'mean_absolute_return': 0.035682, 'max_adverse_excursion': -0.039739, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.017563, 'median_return': 0.029831, 'mean_absolute_return': 0.070032, 'max_adverse_excursion': -0.158935, 'max_favorable_excursion': 0.134409}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': -0.002551, 'median_return': -0.003574, 'mean_absolute_return': 0.015582, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.4167, 'avg_return': -0.007282, 'median_return': -0.00514, 'mean_absolute_return': 0.020585, 'max_adverse_excursion': -0.062419, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.3472, 'avg_return': -0.015773, 'median_return': -0.015123, 'mean_absolute_return': 0.034488, 'max_adverse_excursion': -0.106943, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': -0.016372, 'median_return': -0.005657, 'mean_absolute_return': 0.051413, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5694, 'avg_return': -0.001613, 'median_return': 0.009092, 'mean_absolute_return': 0.072687, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.202437}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4625}, '5d': {'sample_size': 80, 'hit_rate': 0.425}, '10d': {'sample_size': 80, 'hit_rate': 0.375}, '20d': {'sample_size': 80, 'hit_rate': 0.475}, '60d': {'sample_size': 80, 'hit_rate': 0.575}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.075, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.375, 'secondary_hit_rate': 0.625, 'primary_minus_secondary': -0.25, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': -0.05, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_minus_secondary': 0.15, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': -0.003061, 'median_return': -0.003823, 'mean_absolute_return': 0.01584, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 60, 'hit_rate': 0.4167, 'avg_return': -0.007281, 'median_return': -0.00514, 'mean_absolute_return': 0.020798, 'max_adverse_excursion': -0.062419, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 60, 'hit_rate': 0.35, 'avg_return': -0.015536, 'median_return': -0.013412, 'mean_absolute_return': 0.035492, 'max_adverse_excursion': -0.106943, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.014219, 'median_return': -0.004315, 'mean_absolute_return': 0.052942, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.6, 'avg_return': 0.00538, 'median_return': 0.009574, 'mean_absolute_return': 0.070257, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.202437}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': -0.000786, 'median_return': 0.003785, 'mean_absolute_return': 0.014442, 'max_adverse_excursion': -0.036428, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.003385, 'median_return': -0.004438, 'mean_absolute_return': 0.021117, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.007119, 'median_return': -0.011432, 'mean_absolute_return': 0.032775, 'max_adverse_excursion': -0.085295, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.007458, 'median_return': 0.001463, 'mean_absolute_return': 0.040532, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.014922, 'median_return': 0.008234, 'mean_absolute_return': 0.078914, 'max_adverse_excursion': -0.184479, 'max_favorable_excursion': 0.134409}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `-0.000398`, median `0.001534`, mae `0.013478`
- 5d: sample `40`, hit `0.5`, avg `-0.002846`, median `0.000415`, mae `0.017222`
- 10d: sample `40`, hit `0.375`, avg `-0.010582`, median `-0.011432`, mae `0.029726`
- 20d: sample `40`, hit `0.5`, avg `-0.007974`, median `0.001463`, mae `0.038559`
- 60d: sample `40`, hit `0.525`, avg `-0.012417`, median `0.004409`, mae `0.064512`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.4`, avg `-0.005241`, median `-0.003574`, mae `0.019739`
- 5d: sample `20`, hit `0.35`, avg `-0.009676`, median `-0.010729`, mae `0.026901`
- 10d: sample `20`, hit `0.45`, avg `-0.010867`, median `-0.001703`, mae `0.04022`
- 20d: sample `20`, hit `0.5`, avg `0.00565`, median `0.006993`, mae `0.060869`
- 60d: sample `20`, hit `0.8`, avg `0.032643`, median `0.059829`, mae `0.099206`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `-0.000398`, median `0.001534`, mae `0.013478`
- 5d: sample `40`, hit `0.5`, avg `-0.002846`, median `0.000415`, mae `0.017222`
- 10d: sample `40`, hit `0.375`, avg `-0.010582`, median `-0.011432`, mae `0.029726`
- 20d: sample `40`, hit `0.5`, avg `-0.007974`, median `0.001463`, mae `0.038559`
- 60d: sample `40`, hit `0.525`, avg `-0.012417`, median `0.004409`, mae `0.064512`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.4`, avg `-0.005241`, median `-0.003574`, mae `0.019739`
- 5d: sample `20`, hit `0.35`, avg `-0.009676`, median `-0.010729`, mae `0.026901`
- 10d: sample `20`, hit `0.45`, avg `-0.010867`, median `-0.001703`, mae `0.04022`
- 20d: sample `20`, hit `0.5`, avg `0.00565`, median `0.006993`, mae `0.060869`
- 60d: sample `20`, hit `0.8`, avg `0.032643`, median `0.059829`, mae `0.099206`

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
- 3d: sample `40`, hit `0.525`, avg `-0.000398`, median `0.001534`, mae `0.013478`
- 5d: sample `40`, hit `0.5`, avg `-0.002846`, median `0.000415`, mae `0.017222`
- 10d: sample `40`, hit `0.375`, avg `-0.010582`, median `-0.011432`, mae `0.029726`
- 20d: sample `40`, hit `0.5`, avg `-0.007974`, median `0.001463`, mae `0.038559`
- 60d: sample `40`, hit `0.525`, avg `-0.012417`, median `0.004409`, mae `0.064512`

### bounce_without_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.4`, avg `-0.004587`, median `-0.003823`, mae `0.017504`
- 5d: sample `40`, hit `0.35`, avg `-0.009768`, median `-0.007071`, mae `0.024534`
- 10d: sample `40`, hit `0.375`, avg `-0.016281`, median `-0.015432`, mae `0.039899`
- 20d: sample `40`, hit `0.45`, avg `-0.017082`, median `-0.004315`, mae `0.06112`
- 60d: sample `40`, hit `0.625`, avg `0.013027`, median `0.029945`, mae `0.080331`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `20`
- 3d: sample `20`, hit `0.4`, avg `-0.005241`, median `-0.003574`, mae `0.019739`
- 5d: sample `20`, hit `0.35`, avg `-0.009676`, median `-0.010729`, mae `0.026901`
- 10d: sample `20`, hit `0.45`, avg `-0.010867`, median `-0.001703`, mae `0.04022`
- 20d: sample `20`, hit `0.5`, avg `0.00565`, median `0.006993`, mae `0.060869`
- 60d: sample `20`, hit `0.8`, avg `0.032643`, median `0.059829`, mae `0.099206`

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
- 3d: sample `80`, hit `0.4625`, avg `-0.002493`, median `-0.003428`, mae `0.015491`
- 5d: sample `80`, hit `0.425`, avg `-0.006307`, median `-0.004989`, mae `0.020878`
- 10d: sample `80`, hit `0.375`, avg `-0.013432`, median `-0.013412`, mae `0.034812`
- 20d: sample `80`, hit `0.475`, avg `-0.012528`, median `-0.001666`, mae `0.04984`
- 60d: sample `80`, hit `0.575`, avg `0.000305`, median `0.009092`, mae `0.072421`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `80`
- 3d: sample `80`, hit `0.4625`, avg `-0.002493`, median `-0.003428`, mae `0.015491`
- 5d: sample `80`, hit `0.425`, avg `-0.006307`, median `-0.004989`, mae `0.020878`
- 10d: sample `80`, hit `0.375`, avg `-0.013432`, median `-0.013412`, mae `0.034812`
- 20d: sample `80`, hit `0.475`, avg `-0.012528`, median `-0.001666`, mae `0.04984`
- 60d: sample `80`, hit `0.575`, avg `0.000305`, median `0.009092`, mae `0.072421`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.4625`, avg `-0.002493`, median `-0.003428`, mae `0.015491`
- 5d: sample `80`, hit `0.425`, avg `-0.006307`, median `-0.004989`, mae `0.020878`
- 10d: sample `80`, hit `0.375`, avg `-0.013432`, median `-0.013412`, mae `0.034812`
- 20d: sample `80`, hit `0.475`, avg `-0.012528`, median `-0.001666`, mae `0.04984`
- 60d: sample `80`, hit `0.575`, avg `0.000305`, median `0.009092`, mae `0.072421`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.4625`, avg `-0.002493`, median `-0.003428`, mae `0.015491`
- 5d: sample `80`, hit `0.425`, avg `-0.006307`, median `-0.004989`, mae `0.020878`
- 10d: sample `80`, hit `0.375`, avg `-0.013432`, median `-0.013412`, mae `0.034812`
- 20d: sample `80`, hit `0.475`, avg `-0.012528`, median `-0.001666`, mae `0.04984`
- 60d: sample `80`, hit `0.575`, avg `0.000305`, median `0.009092`, mae `0.072421`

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
