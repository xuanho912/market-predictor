# High Confidence Edge Report

Generated at: `2026-12-22T19:23:00.830750+00:00`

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
- 3d: sample `80`, hit `0.5`, avg `-0.00303`, median `0.000201`, mae `0.017385`
- 5d: sample `80`, hit `0.425`, avg `-0.004859`, median `-0.003948`, mae `0.020022`
- 10d: sample `80`, hit `0.35`, avg `-0.006587`, median `-0.012743`, mae `0.032458`
- 20d: sample `80`, hit `0.5375`, avg `-0.000893`, median `0.009812`, mae `0.049778`
- 60d: sample `80`, hit `0.55`, avg `0.011909`, median `0.023755`, mae `0.074766`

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
- 3d: sample `8`, hit `0.5`, avg `-0.002335`, median `0.001558`, mae `0.015659`
- 5d: sample `8`, hit `0.5`, avg `4.1e-05`, median `0.000415`, mae `0.01789`
- 10d: sample `8`, hit `0.375`, avg `0.003756`, median `-0.006017`, mae `0.024747`
- 20d: sample `8`, hit `0.625`, avg `0.015217`, median `0.026531`, mae `0.043436`
- 60d: sample `8`, hit `0.5`, avg `0.013132`, median `0.029831`, mae `0.07481`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.625`, avg `0.004152`, median `0.008059`, mae `0.007944`
- 5d: sample `8`, hit `0.5`, avg `-0.000523`, median `0.010011`, mae `0.016143`
- 10d: sample `8`, hit `0.375`, avg `-0.012776`, median `-0.00659`, mae `0.025247`
- 20d: sample `8`, hit `0.5`, avg `-0.043308`, median `0.007748`, mae `0.064945`
- 60d: sample `8`, hit `0.5`, avg `-0.00679`, median `0.033368`, mae `0.063363`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 80, 'by_horizon': {'3d': {'sample_size': 80, 'hit_rate': 0.5, 'avg_return': -0.00303, 'median_return': 0.000201, 'mean_absolute_return': 0.017385, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 80, 'hit_rate': 0.425, 'avg_return': -0.004859, 'median_return': -0.003948, 'mean_absolute_return': 0.020022, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 80, 'hit_rate': 0.35, 'avg_return': -0.006587, 'median_return': -0.012743, 'mean_absolute_return': 0.032458, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 80, 'hit_rate': 0.5375, 'avg_return': -0.000893, 'median_return': 0.009812, 'mean_absolute_return': 0.049778, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 80, 'hit_rate': 0.55, 'avg_return': 0.011909, 'median_return': 0.023755, 'mean_absolute_return': 0.074766, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.232234}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.004152, 'median_return': 0.008059, 'mean_absolute_return': 0.007944, 'max_adverse_excursion': -0.009998, 'max_favorable_excursion': 0.01312}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.000523, 'median_return': 0.010011, 'mean_absolute_return': 0.016143, 'max_adverse_excursion': -0.033106, 'max_favorable_excursion': 0.021927}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.012776, 'median_return': -0.00659, 'mean_absolute_return': 0.025247, 'max_adverse_excursion': -0.062204, 'max_favorable_excursion': 0.036066}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.043308, 'median_return': 0.007748, 'mean_absolute_return': 0.064945, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.049145}, '60d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.00679, 'median_return': 0.033368, 'mean_absolute_return': 0.063363, 'max_adverse_excursion': -0.080041, 'max_favorable_excursion': 0.089174}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.003828, 'median_return': -0.000285, 'mean_absolute_return': 0.018435, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.4167, 'avg_return': -0.005341, 'median_return': -0.004438, 'mean_absolute_return': 0.020453, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.3472, 'avg_return': -0.0059, 'median_return': -0.012743, 'mean_absolute_return': 0.033259, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 72, 'hit_rate': 0.5417, 'avg_return': 0.003819, 'median_return': 0.012599, 'mean_absolute_return': 0.048093, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5556, 'avg_return': 0.013986, 'median_return': 0.023755, 'mean_absolute_return': 0.076033, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.232234}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.5}, '5d': {'sample_size': 80, 'hit_rate': 0.425}, '10d': {'sample_size': 80, 'hit_rate': 0.35}, '20d': {'sample_size': 80, 'hit_rate': 0.5375}, '60d': {'sample_size': 80, 'hit_rate': 0.55}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_minus_secondary': 0.0, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.65, 'primary_minus_secondary': -0.3, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_minus_secondary': 0.075, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.1, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': -0.00282, 'median_return': 0.000201, 'mean_absolute_return': 0.018552, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 60, 'hit_rate': 0.45, 'avg_return': -0.004099, 'median_return': -0.002525, 'mean_absolute_return': 0.02035, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 60, 'hit_rate': 0.3333, 'avg_return': -0.00354, 'median_return': -0.012383, 'mean_absolute_return': 0.03095, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 60, 'hit_rate': 0.55, 'avg_return': 0.007757, 'median_return': 0.012958, 'mean_absolute_return': 0.048539, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.5833, 'avg_return': 0.017952, 'median_return': 0.028986, 'mean_absolute_return': 0.077406, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.232234}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.003661, 'median_return': 0.002173, 'mean_absolute_return': 0.013886, 'max_adverse_excursion': -0.040531, 'max_favorable_excursion': 0.025242}, '5d': {'sample_size': 20, 'hit_rate': 0.35, 'avg_return': -0.007138, 'median_return': -0.004858, 'mean_absolute_return': 0.019039, 'max_adverse_excursion': -0.050569, 'max_favorable_excursion': 0.032634}, '10d': {'sample_size': 20, 'hit_rate': 0.4, 'avg_return': -0.01573, 'median_return': -0.023075, 'mean_absolute_return': 0.03698, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.041222}, '20d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.026844, 'median_return': 0.007748, 'mean_absolute_return': 0.053494, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.070106}, '60d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.00622, 'median_return': -0.031407, 'mean_absolute_return': 0.066845, 'max_adverse_excursion': -0.10388, 'max_favorable_excursion': 0.128257}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.4833`, avg `-0.003961`, median `-0.000285`, mae `0.015109`
- 5d: sample `60`, hit `0.4`, avg `-0.006798`, median `-0.004438`, mae `0.016788`
- 10d: sample `60`, hit `0.2833`, avg `-0.010477`, median `-0.014783`, mae `0.026901`
- 20d: sample `60`, hit `0.5`, avg `-0.011014`, median `0.006421`, mae `0.042743`
- 60d: sample `60`, hit `0.4667`, avg `0.001648`, median `-0.004982`, mae `0.060416`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `-0.000237`, median `0.005213`, mae `0.024214`
- 5d: sample `20`, hit `0.5`, avg `0.000959`, median `0.00284`, mae `0.029725`
- 10d: sample `20`, hit `0.55`, avg `0.005082`, median `0.012111`, mae `0.04913`
- 20d: sample `20`, hit `0.65`, avg `0.029469`, median `0.028955`, mae `0.070883`
- 60d: sample `20`, hit `0.8`, avg `0.042689`, median `0.067625`, mae `0.117816`

### breadth_confirmed_bounce_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.4833`, avg `-0.003961`, median `-0.000285`, mae `0.015109`
- 5d: sample `60`, hit `0.4`, avg `-0.006798`, median `-0.004438`, mae `0.016788`
- 10d: sample `60`, hit `0.2833`, avg `-0.010477`, median `-0.014783`, mae `0.026901`
- 20d: sample `60`, hit `0.5`, avg `-0.011014`, median `0.006421`, mae `0.042743`
- 60d: sample `60`, hit `0.4667`, avg `0.001648`, median `-0.004982`, mae `0.060416`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `-0.000237`, median `0.005213`, mae `0.024214`
- 5d: sample `20`, hit `0.5`, avg `0.000959`, median `0.00284`, mae `0.029725`
- 10d: sample `20`, hit `0.55`, avg `0.005082`, median `0.012111`, mae `0.04913`
- 20d: sample `20`, hit `0.65`, avg `0.029469`, median `0.028955`, mae `0.070883`
- 60d: sample `20`, hit `0.8`, avg `0.042689`, median `0.067625`, mae `0.117816`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `-0.000237`, median `0.005213`, mae `0.024214`
- 5d: sample `20`, hit `0.5`, avg `0.000959`, median `0.00284`, mae `0.029725`
- 10d: sample `20`, hit `0.55`, avg `0.005082`, median `0.012111`, mae `0.04913`
- 20d: sample `20`, hit `0.65`, avg `0.029469`, median `0.028955`, mae `0.070883`
- 60d: sample `20`, hit `0.8`, avg `0.042689`, median `0.067625`, mae `0.117816`

### bounce_with_breadth_support
- sample_size: `60`
- 3d: sample `60`, hit `0.4833`, avg `-0.003961`, median `-0.000285`, mae `0.015109`
- 5d: sample `60`, hit `0.4`, avg `-0.006798`, median `-0.004438`, mae `0.016788`
- 10d: sample `60`, hit `0.2833`, avg `-0.010477`, median `-0.014783`, mae `0.026901`
- 20d: sample `60`, hit `0.5`, avg `-0.011014`, median `0.006421`, mae `0.042743`
- 60d: sample `60`, hit `0.4667`, avg `0.001648`, median `-0.004982`, mae `0.060416`

### bounce_without_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `-0.000237`, median `0.005213`, mae `0.024214`
- 5d: sample `20`, hit `0.5`, avg `0.000959`, median `0.00284`, mae `0.029725`
- 10d: sample `20`, hit `0.55`, avg `0.005082`, median `0.012111`, mae `0.04913`
- 20d: sample `20`, hit `0.65`, avg `0.029469`, median `0.028955`, mae `0.070883`
- 60d: sample `20`, hit `0.8`, avg `0.042689`, median `0.067625`, mae `0.117816`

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
- sample_size: `60`
- 3d: sample `60`, hit `0.5`, avg `-0.00282`, median `0.000201`, mae `0.018552`
- 5d: sample `60`, hit `0.45`, avg `-0.004099`, median `-0.002525`, mae `0.02035`
- 10d: sample `60`, hit `0.3333`, avg `-0.00354`, median `-0.012383`, mae `0.03095`
- 20d: sample `60`, hit `0.55`, avg `0.007757`, median `0.012958`, mae `0.048539`
- 60d: sample `60`, hit `0.5833`, avg `0.017952`, median `0.028986`, mae `0.077406`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `60`
- 3d: sample `60`, hit `0.5`, avg `-0.00282`, median `0.000201`, mae `0.018552`
- 5d: sample `60`, hit `0.45`, avg `-0.004099`, median `-0.002525`, mae `0.02035`
- 10d: sample `60`, hit `0.3333`, avg `-0.00354`, median `-0.012383`, mae `0.03095`
- 20d: sample `60`, hit `0.55`, avg `0.007757`, median `0.012958`, mae `0.048539`
- 60d: sample `60`, hit `0.5833`, avg `0.017952`, median `0.028986`, mae `0.077406`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.5`, avg `-0.00303`, median `0.000201`, mae `0.017385`
- 5d: sample `80`, hit `0.425`, avg `-0.004859`, median `-0.003948`, mae `0.020022`
- 10d: sample `80`, hit `0.35`, avg `-0.006587`, median `-0.012743`, mae `0.032458`
- 20d: sample `80`, hit `0.5375`, avg `-0.000893`, median `0.009812`, mae `0.049778`
- 60d: sample `80`, hit `0.55`, avg `0.011909`, median `0.023755`, mae `0.074766`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.5`, avg `-0.00303`, median `0.000201`, mae `0.017385`
- 5d: sample `80`, hit `0.425`, avg `-0.004859`, median `-0.003948`, mae `0.020022`
- 10d: sample `80`, hit `0.35`, avg `-0.006587`, median `-0.012743`, mae `0.032458`
- 20d: sample `80`, hit `0.5375`, avg `-0.000893`, median `0.009812`, mae `0.049778`
- 60d: sample `80`, hit `0.55`, avg `0.011909`, median `0.023755`, mae `0.074766`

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
