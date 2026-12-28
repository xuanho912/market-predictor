# High Confidence Edge Report

Generated at: `2026-12-28T22:31:38.140197+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `308`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `308`, gate `stronger_evidence`
- 5d: completed `308`, gate `stronger_evidence`
- 10d: completed `308`, gate `stronger_evidence`
- 20d: completed `308`, gate `stronger_evidence`
- 60d: completed `308`, gate `stronger_evidence`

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
- 3d: sample `60`, hit `0.5167`, avg `-0.001418`, median `0.000603`, mae `0.015852`
- 5d: sample `60`, hit `0.4667`, avg `-0.004661`, median `-0.002418`, mae `0.018998`
- 10d: sample `60`, hit `0.35`, avg `-0.003159`, median `-0.009882`, mae `0.026618`
- 20d: sample `60`, hit `0.55`, avg `0.005608`, median `0.010656`, mae `0.04068`
- 60d: sample `60`, hit `0.6167`, avg `0.014385`, median `0.029164`, mae `0.072275`

### WEAK_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.4`, avg `-0.004422`, median `-0.001347`, mae `0.009986`
- 5d: sample `20`, hit `0.3`, avg `-0.010194`, median `-0.004858`, mae `0.017642`
- 10d: sample `20`, hit `0.15`, avg `-0.026866`, median `-0.029183`, mae `0.030638`
- 20d: sample `20`, hit `0.25`, avg `-0.049867`, median `-0.050073`, mae `0.063283`
- 60d: sample `20`, hit `0.2`, avg `-0.056453`, median `-0.073139`, mae `0.088236`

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
- 3d: sample `8`, hit `0.375`, avg `-0.006312`, median `-0.009383`, mae `0.016969`
- 5d: sample `8`, hit `0.375`, avg `0.00028`, median `-0.002525`, mae `0.014434`
- 10d: sample `8`, hit `0.375`, avg `0.003541`, median `-0.003071`, mae `0.022737`
- 20d: sample `8`, hit `0.625`, avg `0.012936`, median `0.022652`, mae `0.034972`
- 60d: sample `8`, hit `0.375`, avg `-0.002627`, median `-0.004982`, mae `0.054562`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.006312`, median `-0.009383`, mae `0.016969`
- 5d: sample `8`, hit `0.375`, avg `0.00028`, median `-0.002525`, mae `0.014434`
- 10d: sample `8`, hit `0.375`, avg `0.003541`, median `-0.003071`, mae `0.022737`
- 20d: sample `8`, hit `0.625`, avg `0.012936`, median `0.022652`, mae `0.034972`
- 60d: sample `8`, hit `0.375`, avg `-0.002627`, median `-0.004982`, mae `0.054562`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': -0.001418, 'median_return': 0.000603, 'mean_absolute_return': 0.015852, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.004661, 'median_return': -0.002418, 'mean_absolute_return': 0.018998, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 60, 'hit_rate': 0.35, 'avg_return': -0.003159, 'median_return': -0.009882, 'mean_absolute_return': 0.026618, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 60, 'hit_rate': 0.55, 'avg_return': 0.005608, 'median_return': 0.010656, 'mean_absolute_return': 0.04068, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.6167, 'avg_return': 0.014385, 'median_return': 0.029164, 'mean_absolute_return': 0.072275, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.006312, 'median_return': -0.009383, 'mean_absolute_return': 0.016969, 'max_adverse_excursion': -0.030499, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.00028, 'median_return': -0.002525, 'mean_absolute_return': 0.014434, 'max_adverse_excursion': -0.031628, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.003541, 'median_return': -0.003071, 'mean_absolute_return': 0.022737, 'max_adverse_excursion': -0.023505, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.012936, 'median_return': 0.022652, 'mean_absolute_return': 0.034972, 'max_adverse_excursion': -0.047316, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.002627, 'median_return': -0.004982, 'mean_absolute_return': 0.054562, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.131774}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': -0.001709, 'median_return': 0.000201, 'mean_absolute_return': 0.014098, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.4306, 'avg_return': -0.006747, 'median_return': -0.003585, 'mean_absolute_return': 0.019129, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.2917, 'avg_return': -0.010489, 'median_return': -0.013317, 'mean_absolute_return': 0.028166, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': -0.010616, 'median_return': -0.001666, 'mean_absolute_return': 0.047593, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': -0.003402, 'median_return': 0.004743, 'mean_absolute_return': 0.078676, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.5375}, '5d': {'sample_size': 80, 'hit_rate': 0.525}, '10d': {'sample_size': 80, 'hit_rate': 0.475}, '20d': {'sample_size': 80, 'hit_rate': 0.6}, '60d': {'sample_size': 80, 'hit_rate': 0.6625}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': 0.025, 'both_hit': 22, 'both_miss': 18}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': 0.0, 'both_hit': 22, 'both_miss': 18}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.325, 'primary_minus_secondary': 0.15, 'both_hit': 12, 'both_miss': 28}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.425, 'primary_minus_secondary': 0.175, 'both_hit': 21, 'both_miss': 19}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.3875, 'primary_minus_secondary': 0.275, 'both_hit': 22, 'both_miss': 18}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.003351, 'median_return': -0.003428, 'mean_absolute_return': 0.015027, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 40, 'hit_rate': 0.3, 'avg_return': -0.010191, 'median_return': -0.011157, 'mean_absolute_return': 0.023301, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 40, 'hit_rate': 0.3, 'avg_return': -0.013809, 'median_return': -0.019988, 'mean_absolute_return': 0.032567, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.017077, 'median_return': -0.004315, 'mean_absolute_return': 0.057132, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': -0.012248, 'median_return': -0.028819, 'mean_absolute_return': 0.08799, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': -0.000987, 'median_return': 0.000766, 'mean_absolute_return': 0.013744, 'max_adverse_excursion': -0.036428, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': -0.001897, 'median_return': 0.000762, 'mean_absolute_return': 0.014017, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 40, 'hit_rate': 0.3, 'avg_return': -0.004362, 'median_return': -0.011432, 'mean_absolute_return': 0.022679, 'max_adverse_excursion': -0.059371, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': 0.000556, 'median_return': 0.006421, 'mean_absolute_return': 0.03553, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.005599, 'median_return': 0.006294, 'mean_absolute_return': 0.06454, 'max_adverse_excursion': -0.158935, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `-0.000987`, median `0.000766`, mae `0.013744`
- 5d: sample `40`, hit `0.55`, avg `-0.001897`, median `0.000762`, mae `0.014017`
- 10d: sample `40`, hit `0.3`, avg `-0.004362`, median `-0.011432`, mae `0.022679`
- 20d: sample `40`, hit `0.525`, avg `0.000556`, median `0.006421`, mae `0.03553`
- 60d: sample `40`, hit `0.55`, avg `0.005599`, median `0.006294`, mae `0.06454`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.003351`, median `-0.003428`, mae `0.015027`
- 5d: sample `40`, hit `0.3`, avg `-0.010191`, median `-0.011157`, mae `0.023301`
- 10d: sample `40`, hit `0.3`, avg `-0.013809`, median `-0.019988`, mae `0.032567`
- 20d: sample `40`, hit `0.425`, avg `-0.017077`, median `-0.004315`, mae `0.057132`
- 60d: sample `40`, hit `0.475`, avg `-0.012248`, median `-0.028819`, mae `0.08799`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `-0.000987`, median `0.000766`, mae `0.013744`
- 5d: sample `40`, hit `0.55`, avg `-0.001897`, median `0.000762`, mae `0.014017`
- 10d: sample `40`, hit `0.3`, avg `-0.004362`, median `-0.011432`, mae `0.022679`
- 20d: sample `40`, hit `0.525`, avg `0.000556`, median `0.006421`, mae `0.03553`
- 60d: sample `40`, hit `0.55`, avg `0.005599`, median `0.006294`, mae `0.06454`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.45`, avg `-0.00228`, median `-0.003428`, mae `0.020068`
- 5d: sample `20`, hit `0.3`, avg `-0.010188`, median `-0.011684`, mae `0.02896`
- 10d: sample `20`, hit `0.45`, avg `-0.000753`, median `-0.001703`, mae `0.034496`
- 20d: sample `20`, hit `0.6`, avg `0.015712`, median `0.012599`, mae `0.050981`
- 60d: sample `20`, hit `0.75`, avg `0.031956`, median `0.059829`, mae `0.087744`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.45`, avg `-0.00228`, median `-0.003428`, mae `0.020068`
- 5d: sample `20`, hit `0.3`, avg `-0.010188`, median `-0.011684`, mae `0.02896`
- 10d: sample `20`, hit `0.45`, avg `-0.000753`, median `-0.001703`, mae `0.034496`
- 20d: sample `20`, hit `0.6`, avg `0.015712`, median `0.012599`, mae `0.050981`
- 60d: sample `20`, hit `0.75`, avg `0.031956`, median `0.059829`, mae `0.087744`

### bounce_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `-0.000987`, median `0.000766`, mae `0.013744`
- 5d: sample `40`, hit `0.55`, avg `-0.001897`, median `0.000762`, mae `0.014017`
- 10d: sample `40`, hit `0.3`, avg `-0.004362`, median `-0.011432`, mae `0.022679`
- 20d: sample `40`, hit `0.525`, avg `0.000556`, median `0.006421`, mae `0.03553`
- 60d: sample `40`, hit `0.55`, avg `0.005599`, median `0.006294`, mae `0.06454`

### bounce_without_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.45`, avg `-0.00228`, median `-0.003428`, mae `0.020068`
- 5d: sample `20`, hit `0.3`, avg `-0.010188`, median `-0.011684`, mae `0.02896`
- 10d: sample `20`, hit `0.45`, avg `-0.000753`, median `-0.001703`, mae `0.034496`
- 20d: sample `20`, hit `0.6`, avg `0.015712`, median `0.012599`, mae `0.050981`
- 60d: sample `20`, hit `0.75`, avg `0.031956`, median `0.059829`, mae `0.087744`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `20`
- 3d: sample `20`, hit `0.4`, avg `-0.004422`, median `-0.001347`, mae `0.009986`
- 5d: sample `20`, hit `0.3`, avg `-0.010194`, median `-0.004858`, mae `0.017642`
- 10d: sample `20`, hit `0.15`, avg `-0.026866`, median `-0.029183`, mae `0.030638`
- 20d: sample `20`, hit `0.25`, avg `-0.049867`, median `-0.050073`, mae `0.063283`
- 60d: sample `20`, hit `0.2`, avg `-0.056453`, median `-0.073139`, mae `0.088236`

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
- 3d: sample `40`, hit `0.55`, avg `-0.000987`, median `0.000766`, mae `0.013744`
- 5d: sample `40`, hit `0.55`, avg `-0.001897`, median `0.000762`, mae `0.014017`
- 10d: sample `40`, hit `0.3`, avg `-0.004362`, median `-0.011432`, mae `0.022679`
- 20d: sample `40`, hit `0.525`, avg `0.000556`, median `0.006421`, mae `0.03553`
- 60d: sample `40`, hit `0.55`, avg `0.005599`, median `0.006294`, mae `0.06454`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.002169`, median `-0.0002`, mae `0.014385`
- 5d: sample `80`, hit `0.425`, avg `-0.006044`, median `-0.003585`, mae `0.018659`
- 10d: sample `80`, hit `0.3`, avg `-0.009086`, median `-0.013317`, mae `0.027623`
- 20d: sample `80`, hit `0.475`, avg `-0.008261`, median `-0.001203`, mae `0.046331`
- 60d: sample `80`, hit `0.5125`, avg `-0.003324`, median `0.004409`, mae `0.076265`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `60`
- 3d: sample `60`, hit `0.5167`, avg `-0.001418`, median `0.000603`, mae `0.015852`
- 5d: sample `60`, hit `0.4667`, avg `-0.004661`, median `-0.002418`, mae `0.018998`
- 10d: sample `60`, hit `0.35`, avg `-0.003159`, median `-0.009882`, mae `0.026618`
- 20d: sample `60`, hit `0.55`, avg `0.005608`, median `0.010656`, mae `0.04068`
- 60d: sample `60`, hit `0.6167`, avg `0.014385`, median `0.029164`, mae `0.072275`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.002169`, median `-0.0002`, mae `0.014385`
- 5d: sample `80`, hit `0.425`, avg `-0.006044`, median `-0.003585`, mae `0.018659`
- 10d: sample `80`, hit `0.3`, avg `-0.009086`, median `-0.013317`, mae `0.027623`
- 20d: sample `80`, hit `0.475`, avg `-0.008261`, median `-0.001203`, mae `0.046331`
- 60d: sample `80`, hit `0.5125`, avg `-0.003324`, median `0.004409`, mae `0.076265`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `60`
- 3d: sample `60`, hit `0.5167`, avg `-0.001418`, median `0.000603`, mae `0.015852`
- 5d: sample `60`, hit `0.4667`, avg `-0.004661`, median `-0.002418`, mae `0.018998`
- 10d: sample `60`, hit `0.35`, avg `-0.003159`, median `-0.009882`, mae `0.026618`
- 20d: sample `60`, hit `0.55`, avg `0.005608`, median `0.010656`, mae `0.04068`
- 60d: sample `60`, hit `0.6167`, avg `0.014385`, median `0.029164`, mae `0.072275`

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
