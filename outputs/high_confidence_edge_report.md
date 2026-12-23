# High Confidence Edge Report

Generated at: `2026-12-23T19:03:29.547596+00:00`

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
- 3d: sample `80`, hit `0.4875`, avg `-0.00199`, median `-0.001347`, mae `0.01738`
- 5d: sample `80`, hit `0.4875`, avg `-0.002776`, median `-0.001796`, mae `0.021189`
- 10d: sample `80`, hit `0.3625`, avg `-0.005306`, median `-0.010456`, mae `0.032292`
- 20d: sample `80`, hit `0.525`, avg `-0.003259`, median `0.006993`, mae `0.049333`
- 60d: sample `80`, hit `0.5125`, avg `0.003618`, median `0.004409`, mae `0.075159`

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
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 80, 'by_horizon': {'3d': {'sample_size': 80, 'hit_rate': 0.4875, 'avg_return': -0.00199, 'median_return': -0.001347, 'mean_absolute_return': 0.01738, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 80, 'hit_rate': 0.4875, 'avg_return': -0.002776, 'median_return': -0.001796, 'mean_absolute_return': 0.021189, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 80, 'hit_rate': 0.3625, 'avg_return': -0.005306, 'median_return': -0.010456, 'mean_absolute_return': 0.032292, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 80, 'hit_rate': 0.525, 'avg_return': -0.003259, 'median_return': 0.006993, 'mean_absolute_return': 0.049333, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 80, 'hit_rate': 0.5125, 'avg_return': 0.003618, 'median_return': 0.004409, 'mean_absolute_return': 0.075159, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.232234}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.002589, 'median_return': 0.001558, 'mean_absolute_return': 0.015913, 'max_adverse_excursion': -0.030499, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.002204, 'median_return': 0.000415, 'mean_absolute_return': 0.015727, 'max_adverse_excursion': -0.031628, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.002367, 'median_return': -0.015123, 'mean_absolute_return': 0.026136, 'max_adverse_excursion': -0.023505, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.008512, 'median_return': 0.022652, 'mean_absolute_return': 0.03673, 'max_adverse_excursion': -0.047316, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.008723, 'median_return': -0.02013, 'mean_absolute_return': 0.060657, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.131774}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.001923, 'median_return': -0.001347, 'mean_absolute_return': 0.017543, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.00333, 'median_return': -0.001796, 'mean_absolute_return': 0.021796, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.3611, 'avg_return': -0.006159, 'median_return': -0.010413, 'mean_absolute_return': 0.032976, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': -0.004567, 'median_return': 0.006421, 'mean_absolute_return': 0.050734, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.004989, 'median_return': 0.00727, 'mean_absolute_return': 0.07677, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.232234}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4875}, '5d': {'sample_size': 80, 'hit_rate': 0.4875}, '10d': {'sample_size': 80, 'hit_rate': 0.3625}, '20d': {'sample_size': 80, 'hit_rate': 0.525}, '60d': {'sample_size': 80, 'hit_rate': 0.5125}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.075, 'both_hit': 12, 'both_miss': 8}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.05, 'both_hit': 11, 'both_miss': 9}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6625, 'primary_minus_secondary': -0.3, 'both_hit': 11, 'both_miss': 9}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.5, 'primary_minus_secondary': 0.025, 'both_hit': 11, 'both_miss': 9}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.1, 'both_hit': 15, 'both_miss': 5}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': -0.001975, 'median_return': 0.000967, 'mean_absolute_return': 0.018848, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.004504, 'median_return': -0.004858, 'mean_absolute_return': 0.026773, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.007167, 'median_return': -0.001703, 'mean_absolute_return': 0.043634, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': -0.00797, 'median_return': 0.006993, 'mean_absolute_return': 0.063715, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.011084, 'median_return': 0.028986, 'mean_absolute_return': 0.090324, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.232234}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': -0.002004, 'median_return': -0.00162, 'mean_absolute_return': 0.015912, 'max_adverse_excursion': -0.036428, 'max_favorable_excursion': 0.038451}, '5d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': -0.001048, 'median_return': 0.001624, 'mean_absolute_return': 0.015605, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.042123}, '10d': {'sample_size': 40, 'hit_rate': 0.275, 'avg_return': -0.003446, 'median_return': -0.01051, 'mean_absolute_return': 0.020951, 'max_adverse_excursion': -0.035191, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.001452, 'median_return': 0.012291, 'mean_absolute_return': 0.034952, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.003849, 'median_return': -0.004982, 'mean_absolute_return': 0.059994, 'max_adverse_excursion': -0.158935, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.45`, avg `-0.003321`, median `-0.002654`, mae `0.015786`
- 5d: sample `60`, hit `0.4667`, avg `-0.004265`, median `-0.002525`, mae `0.017853`
- 10d: sample `60`, hit `0.3`, avg `-0.008609`, median `-0.012383`, mae `0.026898`
- 20d: sample `60`, hit `0.5167`, avg `-0.009935`, median `0.006421`, mae `0.04246`
- 60d: sample `60`, hit `0.4333`, avg `-0.00919`, median `-0.012792`, mae `0.063919`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.6`, avg `0.002004`, median `0.005213`, mae `0.022162`
- 5d: sample `20`, hit `0.55`, avg `0.001691`, median `0.008036`, mae `0.031197`
- 10d: sample `20`, hit `0.55`, avg `0.004603`, median `0.009955`, mae `0.048476`
- 20d: sample `20`, hit `0.55`, avg `0.01677`, median `0.012153`, mae `0.069953`
- 60d: sample `20`, hit `0.75`, avg `0.04204`, median `0.062737`, mae `0.108877`

### breadth_confirmed_bounce_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.45`, avg `-0.003321`, median `-0.002654`, mae `0.015786`
- 5d: sample `60`, hit `0.4667`, avg `-0.004265`, median `-0.002525`, mae `0.017853`
- 10d: sample `60`, hit `0.3`, avg `-0.008609`, median `-0.012383`, mae `0.026898`
- 20d: sample `60`, hit `0.5167`, avg `-0.009935`, median `0.006421`, mae `0.04246`
- 60d: sample `60`, hit `0.4333`, avg `-0.00919`, median `-0.012792`, mae `0.063919`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.6`, avg `0.002004`, median `0.005213`, mae `0.022162`
- 5d: sample `20`, hit `0.55`, avg `0.001691`, median `0.008036`, mae `0.031197`
- 10d: sample `20`, hit `0.55`, avg `0.004603`, median `0.009955`, mae `0.048476`
- 20d: sample `20`, hit `0.55`, avg `0.01677`, median `0.012153`, mae `0.069953`
- 60d: sample `20`, hit `0.75`, avg `0.04204`, median `0.062737`, mae `0.108877`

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
- sample_size: `60`
- 3d: sample `60`, hit `0.45`, avg `-0.003321`, median `-0.002654`, mae `0.015786`
- 5d: sample `60`, hit `0.4667`, avg `-0.004265`, median `-0.002525`, mae `0.017853`
- 10d: sample `60`, hit `0.3`, avg `-0.008609`, median `-0.012383`, mae `0.026898`
- 20d: sample `60`, hit `0.5167`, avg `-0.009935`, median `0.006421`, mae `0.04246`
- 60d: sample `60`, hit `0.4333`, avg `-0.00919`, median `-0.012792`, mae `0.063919`

### bounce_without_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.6`, avg `0.002004`, median `0.005213`, mae `0.022162`
- 5d: sample `20`, hit `0.55`, avg `0.001691`, median `0.008036`, mae `0.031197`
- 10d: sample `20`, hit `0.55`, avg `0.004603`, median `0.009955`, mae `0.048476`
- 20d: sample `20`, hit `0.55`, avg `0.01677`, median `0.012153`, mae `0.069953`
- 60d: sample `20`, hit `0.75`, avg `0.04204`, median `0.062737`, mae `0.108877`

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
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.00199`, median `-0.001347`, mae `0.01738`
- 5d: sample `80`, hit `0.4875`, avg `-0.002776`, median `-0.001796`, mae `0.021189`
- 10d: sample `80`, hit `0.3625`, avg `-0.005306`, median `-0.010456`, mae `0.032292`
- 20d: sample `80`, hit `0.525`, avg `-0.003259`, median `0.006993`, mae `0.049333`
- 60d: sample `80`, hit `0.5125`, avg `0.003618`, median `0.004409`, mae `0.075159`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.00199`, median `-0.001347`, mae `0.01738`
- 5d: sample `80`, hit `0.4875`, avg `-0.002776`, median `-0.001796`, mae `0.021189`
- 10d: sample `80`, hit `0.3625`, avg `-0.005306`, median `-0.010456`, mae `0.032292`
- 20d: sample `80`, hit `0.525`, avg `-0.003259`, median `0.006993`, mae `0.049333`
- 60d: sample `80`, hit `0.5125`, avg `0.003618`, median `0.004409`, mae `0.075159`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.00199`, median `-0.001347`, mae `0.01738`
- 5d: sample `80`, hit `0.4875`, avg `-0.002776`, median `-0.001796`, mae `0.021189`
- 10d: sample `80`, hit `0.3625`, avg `-0.005306`, median `-0.010456`, mae `0.032292`
- 20d: sample `80`, hit `0.525`, avg `-0.003259`, median `0.006993`, mae `0.049333`
- 60d: sample `80`, hit `0.5125`, avg `0.003618`, median `0.004409`, mae `0.075159`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.00199`, median `-0.001347`, mae `0.01738`
- 5d: sample `80`, hit `0.4875`, avg `-0.002776`, median `-0.001796`, mae `0.021189`
- 10d: sample `80`, hit `0.3625`, avg `-0.005306`, median `-0.010456`, mae `0.032292`
- 20d: sample `80`, hit `0.525`, avg `-0.003259`, median `0.006993`, mae `0.049333`
- 60d: sample `80`, hit `0.5125`, avg `0.003618`, median `0.004409`, mae `0.075159`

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
