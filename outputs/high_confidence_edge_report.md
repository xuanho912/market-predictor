# High Confidence Edge Report

Generated at: `2026-12-08T02:13:36.740736+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `252`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `252`, gate `stronger_evidence`
- 5d: completed `252`, gate `stronger_evidence`
- 10d: completed `252`, gate `stronger_evidence`
- 20d: completed `252`, gate `stronger_evidence`
- 60d: completed `252`, gate `stronger_evidence`

## By Edge Status

### STRONG_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### MODERATE_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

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
- sample_size: `80`
- 3d: sample `80`, hit `0.5875`, avg `0.004582`, median `0.005908`, mae `0.020706`
- 5d: sample `80`, hit `0.5375`, avg `0.008877`, median `0.006609`, mae `0.025151`
- 10d: sample `80`, hit `0.675`, avg `0.023277`, median `0.015974`, mae `0.039043`
- 20d: sample `80`, hit `0.925`, avg `0.067912`, median `0.06925`, mae `0.069701`
- 60d: sample `80`, hit `0.975`, avg `0.139843`, median `0.130581`, mae `0.140623`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.005707`, median `-0.001299`, mae `0.015001`
- 5d: sample `8`, hit `0.125`, avg `-0.010815`, median `-0.010073`, mae `0.01743`
- 10d: sample `8`, hit `0.5`, avg `0.001924`, median `0.015974`, mae `0.024035`
- 20d: sample `8`, hit `0.875`, avg `0.05776`, median `0.06925`, mae `0.059081`
- 60d: sample `8`, hit `1.0`, avg `0.125325`, median `0.124768`, mae `0.125325`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.005707`, median `-0.001299`, mae `0.015001`
- 5d: sample `8`, hit `0.125`, avg `-0.010815`, median `-0.010073`, mae `0.01743`
- 10d: sample `8`, hit `0.5`, avg `0.001924`, median `0.015974`, mae `0.024035`
- 20d: sample `8`, hit `0.875`, avg `0.05776`, median `0.06925`, mae `0.059081`
- 60d: sample `8`, hit `1.0`, avg `0.125325`, median `0.124768`, mae `0.125325`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.005707, 'median_return': -0.001299, 'mean_absolute_return': 0.015001, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.0207}, '5d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.010815, 'median_return': -0.010073, 'mean_absolute_return': 0.01743, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.026456}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.001924, 'median_return': 0.015974, 'mean_absolute_return': 0.024035, 'max_adverse_excursion': -0.042579, 'max_favorable_excursion': 0.034952}, '20d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.05776, 'median_return': 0.06925, 'mean_absolute_return': 0.059081, 'max_adverse_excursion': -0.005283, 'max_favorable_excursion': 0.092742}, '60d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.125325, 'median_return': 0.124768, 'mean_absolute_return': 0.125325, 'max_adverse_excursion': 0.099512, 'max_favorable_excursion': 0.156899}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.6111, 'avg_return': 0.005725, 'median_return': 0.007316, 'mean_absolute_return': 0.02134, 'max_adverse_excursion': -0.076776, 'max_favorable_excursion': 0.052736}, '5d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.011065, 'median_return': 0.009709, 'mean_absolute_return': 0.026009, 'max_adverse_excursion': -0.040291, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 72, 'hit_rate': 0.6944, 'avg_return': 0.02565, 'median_return': 0.017201, 'mean_absolute_return': 0.040711, 'max_adverse_excursion': -0.058014, 'max_favorable_excursion': 0.125958}, '20d': {'sample_size': 72, 'hit_rate': 0.9306, 'avg_return': 0.06904, 'median_return': 0.071921, 'mean_absolute_return': 0.070881, 'max_adverse_excursion': -0.037043, 'max_favorable_excursion': 0.177814}, '60d': {'sample_size': 72, 'hit_rate': 0.9722, 'avg_return': 0.141456, 'median_return': 0.130669, 'mean_absolute_return': 0.142323, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.283191}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4375}, '5d': {'sample_size': 80, 'hit_rate': 0.4375}, '10d': {'sample_size': 80, 'hit_rate': 0.4}, '20d': {'sample_size': 80, 'hit_rate': 0.25}, '60d': {'sample_size': 80, 'hit_rate': 0.275}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.125, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.125, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_minus_secondary': -0.2, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.25, 'secondary_hit_rate': 0.75, 'primary_minus_secondary': -0.5, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.275, 'secondary_hit_rate': 0.725, 'primary_minus_secondary': -0.45, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 80, 'non_close_call_sample_size': 0, 'close_call_metrics': {'sample_size': 80, 'by_horizon': {'3d': {'sample_size': 80, 'hit_rate': 0.5875, 'avg_return': 0.004582, 'median_return': 0.005908, 'mean_absolute_return': 0.020706, 'max_adverse_excursion': -0.076776, 'max_favorable_excursion': 0.052736}, '5d': {'sample_size': 80, 'hit_rate': 0.5375, 'avg_return': 0.008877, 'median_return': 0.006609, 'mean_absolute_return': 0.025151, 'max_adverse_excursion': -0.040291, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 80, 'hit_rate': 0.675, 'avg_return': 0.023277, 'median_return': 0.015974, 'mean_absolute_return': 0.039043, 'max_adverse_excursion': -0.058014, 'max_favorable_excursion': 0.125958}, '20d': {'sample_size': 80, 'hit_rate': 0.925, 'avg_return': 0.067912, 'median_return': 0.06925, 'mean_absolute_return': 0.069701, 'max_adverse_excursion': -0.037043, 'max_favorable_excursion': 0.177814}, '60d': {'sample_size': 80, 'hit_rate': 0.975, 'avg_return': 0.139843, 'median_return': 0.130581, 'mean_absolute_return': 0.140623, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.283191}}}, 'non_close_call_metrics': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.55`, avg `0.003817`, median `0.001999`, mae `0.017792`
- 5d: sample `60`, hit `0.5`, avg `0.004427`, median `0.002462`, mae `0.021546`
- 10d: sample `60`, hit `0.6333`, avg `0.012238`, median `0.008464`, mae `0.030285`
- 20d: sample `60`, hit `0.9`, avg `0.051034`, median `0.053054`, mae `0.053419`
- 60d: sample `60`, hit `0.9667`, avg `0.109545`, median `0.117852`, mae `0.110585`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.006877`, median `0.019613`, mae `0.029451`
- 5d: sample `20`, hit `0.65`, avg `0.022226`, median `0.0446`, mae `0.035965`
- 10d: sample `20`, hit `0.8`, avg `0.056397`, median `0.076849`, mae `0.06532`
- 20d: sample `20`, hit `1.0`, avg `0.118546`, median `0.127016`, mae `0.118546`
- 60d: sample `20`, hit `1.0`, avg `0.230735`, median `0.239103`, mae `0.230735`

### breadth_confirmed_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.002236`, median `0.007101`, mae `0.017418`
- 5d: sample `20`, hit `0.45`, avg `0.003548`, median `-0.002406`, mae `0.021639`
- 10d: sample `20`, hit `0.65`, avg `0.011733`, median `0.013069`, mae `0.029304`
- 20d: sample `20`, hit `0.85`, avg `0.050937`, median `0.058396`, mae `0.05274`
- 60d: sample `20`, hit `1.0`, avg `0.118917`, median `0.121826`, mae `0.118917`

### breadth_conflicted_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_confirmed_reversal_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `0.001463`, median `0.003757`, mae `0.015274`
- 5d: sample `40`, hit `0.45`, avg `0.000388`, median `-0.003796`, mae `0.018103`
- 10d: sample `40`, hit `0.65`, avg `0.006784`, median `0.006124`, mae `0.02404`
- 20d: sample `40`, hit `0.9`, avg `0.046804`, median `0.048825`, mae `0.048391`
- 60d: sample `40`, hit `0.95`, avg `0.100266`, median `0.112881`, mae `0.101826`

### breadth_conflicted_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.002236`, median `0.007101`, mae `0.017418`
- 5d: sample `20`, hit `0.45`, avg `0.003548`, median `-0.002406`, mae `0.021639`
- 10d: sample `20`, hit `0.65`, avg `0.011733`, median `0.013069`, mae `0.029304`
- 20d: sample `20`, hit `0.85`, avg `0.050937`, median `0.058396`, mae `0.05274`
- 60d: sample `20`, hit `1.0`, avg `0.118917`, median `0.121826`, mae `0.118917`

### bounce_without_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### trend_reversal_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `0.001463`, median `0.003757`, mae `0.015274`
- 5d: sample `40`, hit `0.45`, avg `0.000388`, median `-0.003796`, mae `0.018103`
- 10d: sample `40`, hit `0.65`, avg `0.006784`, median `0.006124`, mae `0.02404`
- 20d: sample `40`, hit `0.9`, avg `0.046804`, median `0.048825`, mae `0.048391`
- 60d: sample `40`, hit `0.95`, avg `0.100266`, median `0.112881`, mae `0.101826`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.006877`, median `0.019613`, mae `0.029451`
- 5d: sample `20`, hit `0.65`, avg `0.022226`, median `0.0446`, mae `0.035965`
- 10d: sample `20`, hit `0.8`, avg `0.056397`, median `0.076849`, mae `0.06532`
- 20d: sample `20`, hit `1.0`, avg `0.118546`, median `0.127016`, mae `0.118546`
- 60d: sample `20`, hit `1.0`, avg `0.230735`, median `0.239103`, mae `0.230735`

## Internal Resonance Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare aligned internals against surface-only cases before raising confidence.`

### aligned_internal_resonance
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.002236`, median `0.007101`, mae `0.017418`
- 5d: sample `20`, hit `0.45`, avg `0.003548`, median `-0.002406`, mae `0.021639`
- 10d: sample `20`, hit `0.65`, avg `0.011733`, median `0.013069`, mae `0.029304`
- 20d: sample `20`, hit `0.85`, avg `0.050937`, median `0.058396`, mae `0.05274`
- 60d: sample `20`, hit `1.0`, avg `0.118917`, median `0.121826`, mae `0.118917`

### mixed_internal_resonance
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.000691`, median `0.001405`, mae `0.01313`
- 5d: sample `20`, hit `0.45`, avg `-0.002772`, median `-0.003796`, mae `0.014567`
- 10d: sample `20`, hit `0.65`, avg `0.001836`, median `0.005356`, mae `0.018776`
- 20d: sample `20`, hit `0.95`, avg `0.042672`, median `0.046563`, mae `0.044041`
- 60d: sample `20`, hit `0.9`, avg `0.081615`, median `0.084597`, mae `0.084735`

### surface_only_strength
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_internal_resonance
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.002236`, median `0.007101`, mae `0.017418`
- 5d: sample `20`, hit `0.45`, avg `0.003548`, median `-0.002406`, mae `0.021639`
- 10d: sample `20`, hit `0.65`, avg `0.011733`, median `0.013069`, mae `0.029304`
- 20d: sample `20`, hit `0.85`, avg `0.050937`, median `0.058396`, mae `0.05274`
- 60d: sample `20`, hit `1.0`, avg `0.118917`, median `0.121826`, mae `0.118917`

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
