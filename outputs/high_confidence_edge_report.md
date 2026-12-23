# High Confidence Edge Report

Generated at: `2026-12-23T00:36:52.127051+00:00`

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
- 3d: sample `80`, hit `0.4625`, avg `-0.004133`, median `-0.003428`, mae `0.017311`
- 5d: sample `80`, hit `0.425`, avg `-0.005555`, median `-0.003948`, mae `0.020582`
- 10d: sample `80`, hit `0.3375`, avg `-0.007373`, median `-0.013317`, mae `0.032814`
- 20d: sample `80`, hit `0.525`, avg `-0.002818`, median `0.007748`, mae `0.050255`
- 60d: sample `80`, hit `0.5375`, avg `0.009057`, median `0.012092`, mae `0.076363`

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
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 80, 'by_horizon': {'3d': {'sample_size': 80, 'hit_rate': 0.4625, 'avg_return': -0.004133, 'median_return': -0.003428, 'mean_absolute_return': 0.017311, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 80, 'hit_rate': 0.425, 'avg_return': -0.005555, 'median_return': -0.003948, 'mean_absolute_return': 0.020582, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 80, 'hit_rate': 0.3375, 'avg_return': -0.007373, 'median_return': -0.013317, 'mean_absolute_return': 0.032814, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 80, 'hit_rate': 0.525, 'avg_return': -0.002818, 'median_return': 0.007748, 'mean_absolute_return': 0.050255, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 80, 'hit_rate': 0.5375, 'avg_return': 0.009057, 'median_return': 0.012092, 'mean_absolute_return': 0.076363, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.232234}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.004152, 'median_return': 0.008059, 'mean_absolute_return': 0.007944, 'max_adverse_excursion': -0.009998, 'max_favorable_excursion': 0.01312}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.000523, 'median_return': 0.010011, 'mean_absolute_return': 0.016143, 'max_adverse_excursion': -0.033106, 'max_favorable_excursion': 0.021927}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.012776, 'median_return': -0.00659, 'mean_absolute_return': 0.025247, 'max_adverse_excursion': -0.062204, 'max_favorable_excursion': 0.036066}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.043308, 'median_return': 0.007748, 'mean_absolute_return': 0.064945, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.049145}, '60d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.00679, 'median_return': 0.033368, 'mean_absolute_return': 0.063363, 'max_adverse_excursion': -0.080041, 'max_favorable_excursion': 0.089174}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': -0.005054, 'median_return': -0.003723, 'mean_absolute_return': 0.018352, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.4167, 'avg_return': -0.006114, 'median_return': -0.004438, 'mean_absolute_return': 0.021075, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.3333, 'avg_return': -0.006773, 'median_return': -0.013317, 'mean_absolute_return': 0.033655, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.001681, 'median_return': 0.012599, 'mean_absolute_return': 0.048622, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5417, 'avg_return': 0.010818, 'median_return': 0.012092, 'mean_absolute_return': 0.077808, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.232234}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4625}, '5d': {'sample_size': 80, 'hit_rate': 0.425}, '10d': {'sample_size': 80, 'hit_rate': 0.3375}, '20d': {'sample_size': 80, 'hit_rate': 0.525}, '60d': {'sample_size': 80, 'hit_rate': 0.5375}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.075, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.3375, 'secondary_hit_rate': 0.6625, 'primary_minus_secondary': -0.325, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_minus_secondary': 0.05, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_minus_secondary': 0.075, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.003453, 'median_return': -0.003428, 'mean_absolute_return': 0.018456, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.003726, 'median_return': -0.001796, 'mean_absolute_return': 0.020508, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 60, 'hit_rate': 0.3333, 'avg_return': -0.003355, 'median_return': -0.012383, 'mean_absolute_return': 0.031049, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 60, 'hit_rate': 0.55, 'avg_return': 0.006956, 'median_return': 0.012958, 'mean_absolute_return': 0.047738, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.5833, 'avg_return': 0.018442, 'median_return': 0.028986, 'mean_absolute_return': 0.077387, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.232234}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.006173, 'median_return': -0.001347, 'mean_absolute_return': 0.013874, 'max_adverse_excursion': -0.040531, 'max_favorable_excursion': 0.015949}, '5d': {'sample_size': 20, 'hit_rate': 0.3, 'avg_return': -0.011041, 'median_return': -0.009682, 'mean_absolute_return': 0.020805, 'max_adverse_excursion': -0.056697, 'max_favorable_excursion': 0.032634}, '10d': {'sample_size': 20, 'hit_rate': 0.35, 'avg_return': -0.019428, 'median_return': -0.02395, 'mean_absolute_return': 0.038109, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.041222}, '20d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.032137, 'median_return': -0.034016, 'mean_absolute_return': 0.057806, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.070106}, '60d': {'sample_size': 20, 'hit_rate': 0.4, 'avg_return': -0.019096, 'median_return': -0.036478, 'mean_absolute_return': 0.073292, 'max_adverse_excursion': -0.193228, 'max_favorable_excursion': 0.128257}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.45`, avg `-0.005192`, median `-0.003723`, mae `0.015136`
- 5d: sample `60`, hit `0.4`, avg `-0.007941`, median `-0.004438`, mae `0.01732`
- 10d: sample `60`, hit `0.2667`, avg `-0.011667`, median `-0.015123`, mae `0.027234`
- 20d: sample `60`, hit `0.4833`, avg `-0.012711`, median `-0.001203`, mae `0.044248`
- 60d: sample `60`, hit `0.45`, avg `-0.002389`, median `-0.005523`, mae `0.06231`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.000958`, median `0.000967`, mae `0.023836`
- 5d: sample `20`, hit `0.5`, avg `0.001603`, median `0.004408`, mae `0.030369`
- 10d: sample `20`, hit `0.55`, avg `0.005507`, median `0.012111`, mae `0.049554`
- 20d: sample `20`, hit `0.65`, avg `0.026862`, median `0.028955`, mae `0.068276`
- 60d: sample `20`, hit `0.8`, avg `0.043395`, median `0.067625`, mae `0.118521`

### breadth_confirmed_bounce_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.45`, avg `-0.005192`, median `-0.003723`, mae `0.015136`
- 5d: sample `60`, hit `0.4`, avg `-0.007941`, median `-0.004438`, mae `0.01732`
- 10d: sample `60`, hit `0.2667`, avg `-0.011667`, median `-0.015123`, mae `0.027234`
- 20d: sample `60`, hit `0.4833`, avg `-0.012711`, median `-0.001203`, mae `0.044248`
- 60d: sample `60`, hit `0.45`, avg `-0.002389`, median `-0.005523`, mae `0.06231`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.000958`, median `0.000967`, mae `0.023836`
- 5d: sample `20`, hit `0.5`, avg `0.001603`, median `0.004408`, mae `0.030369`
- 10d: sample `20`, hit `0.55`, avg `0.005507`, median `0.012111`, mae `0.049554`
- 20d: sample `20`, hit `0.65`, avg `0.026862`, median `0.028955`, mae `0.068276`
- 60d: sample `20`, hit `0.8`, avg `0.043395`, median `0.067625`, mae `0.118521`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.000958`, median `0.000967`, mae `0.023836`
- 5d: sample `20`, hit `0.5`, avg `0.001603`, median `0.004408`, mae `0.030369`
- 10d: sample `20`, hit `0.55`, avg `0.005507`, median `0.012111`, mae `0.049554`
- 20d: sample `20`, hit `0.65`, avg `0.026862`, median `0.028955`, mae `0.068276`
- 60d: sample `20`, hit `0.8`, avg `0.043395`, median `0.067625`, mae `0.118521`

### bounce_with_breadth_support
- sample_size: `60`
- 3d: sample `60`, hit `0.45`, avg `-0.005192`, median `-0.003723`, mae `0.015136`
- 5d: sample `60`, hit `0.4`, avg `-0.007941`, median `-0.004438`, mae `0.01732`
- 10d: sample `60`, hit `0.2667`, avg `-0.011667`, median `-0.015123`, mae `0.027234`
- 20d: sample `60`, hit `0.4833`, avg `-0.012711`, median `-0.001203`, mae `0.044248`
- 60d: sample `60`, hit `0.45`, avg `-0.002389`, median `-0.005523`, mae `0.06231`

### bounce_without_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.000958`, median `0.000967`, mae `0.023836`
- 5d: sample `20`, hit `0.5`, avg `0.001603`, median `0.004408`, mae `0.030369`
- 10d: sample `20`, hit `0.55`, avg `0.005507`, median `0.012111`, mae `0.049554`
- 20d: sample `20`, hit `0.65`, avg `0.026862`, median `0.028955`, mae `0.068276`
- 60d: sample `20`, hit `0.8`, avg `0.043395`, median `0.067625`, mae `0.118521`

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
- 3d: sample `60`, hit `0.4667`, avg `-0.003453`, median `-0.003428`, mae `0.018456`
- 5d: sample `60`, hit `0.4667`, avg `-0.003726`, median `-0.001796`, mae `0.020508`
- 10d: sample `60`, hit `0.3333`, avg `-0.003355`, median `-0.012383`, mae `0.031049`
- 20d: sample `60`, hit `0.55`, avg `0.006956`, median `0.012958`, mae `0.047738`
- 60d: sample `60`, hit `0.5833`, avg `0.018442`, median `0.028986`, mae `0.077387`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `60`
- 3d: sample `60`, hit `0.4667`, avg `-0.003453`, median `-0.003428`, mae `0.018456`
- 5d: sample `60`, hit `0.4667`, avg `-0.003726`, median `-0.001796`, mae `0.020508`
- 10d: sample `60`, hit `0.3333`, avg `-0.003355`, median `-0.012383`, mae `0.031049`
- 20d: sample `60`, hit `0.55`, avg `0.006956`, median `0.012958`, mae `0.047738`
- 60d: sample `60`, hit `0.5833`, avg `0.018442`, median `0.028986`, mae `0.077387`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.4625`, avg `-0.004133`, median `-0.003428`, mae `0.017311`
- 5d: sample `80`, hit `0.425`, avg `-0.005555`, median `-0.003948`, mae `0.020582`
- 10d: sample `80`, hit `0.3375`, avg `-0.007373`, median `-0.013317`, mae `0.032814`
- 20d: sample `80`, hit `0.525`, avg `-0.002818`, median `0.007748`, mae `0.050255`
- 60d: sample `80`, hit `0.5375`, avg `0.009057`, median `0.012092`, mae `0.076363`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.4625`, avg `-0.004133`, median `-0.003428`, mae `0.017311`
- 5d: sample `80`, hit `0.425`, avg `-0.005555`, median `-0.003948`, mae `0.020582`
- 10d: sample `80`, hit `0.3375`, avg `-0.007373`, median `-0.013317`, mae `0.032814`
- 20d: sample `80`, hit `0.525`, avg `-0.002818`, median `0.007748`, mae `0.050255`
- 60d: sample `80`, hit `0.5375`, avg `0.009057`, median `0.012092`, mae `0.076363`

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
