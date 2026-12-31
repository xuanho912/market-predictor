# High Confidence Edge Report

Generated at: `2026-12-31T01:27:37.346164+00:00`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.75`, avg `0.00704`, median `0.011414`, mae `0.016546`
- 5d: sample `40`, hit `0.625`, avg `0.007358`, median `0.008152`, mae `0.02045`
- 10d: sample `40`, hit `0.575`, avg `0.001795`, median `0.011031`, mae `0.031987`
- 20d: sample `40`, hit `0.65`, avg `0.017632`, median `0.03107`, mae `0.051064`
- 60d: sample `40`, hit `0.85`, avg `0.070823`, median `0.087104`, mae `0.07708`

### WEAK_EDGE
- sample_size: `40`
- 3d: sample `40`, hit `0.6`, avg `0.005411`, median `0.007362`, mae `0.021578`
- 5d: sample `40`, hit `0.55`, avg `0.005637`, median `0.006018`, mae `0.025642`
- 10d: sample `40`, hit `0.55`, avg `0.010031`, median `0.021169`, mae `0.053904`
- 20d: sample `40`, hit `0.575`, avg `0.028279`, median `0.05004`, mae `0.072419`
- 60d: sample `40`, hit `0.65`, avg `0.064294`, median `0.098961`, mae `0.111409`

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
- 3d: sample `8`, hit `0.625`, avg `0.009847`, median `0.0214`, mae `0.021051`
- 5d: sample `8`, hit `0.75`, avg `0.012025`, median `0.013852`, mae `0.024162`
- 10d: sample `8`, hit `0.5`, avg `0.01316`, median `0.024811`, mae `0.035114`
- 20d: sample `8`, hit `0.875`, avg `0.052906`, median `0.075995`, mae `0.070183`
- 60d: sample `8`, hit `1.0`, avg `0.105888`, median `0.099838`, mae `0.105888`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.625`, avg `0.009847`, median `0.0214`, mae `0.021051`
- 5d: sample `8`, hit `0.75`, avg `0.012025`, median `0.013852`, mae `0.024162`
- 10d: sample `8`, hit `0.5`, avg `0.01316`, median `0.024811`, mae `0.035114`
- 20d: sample `8`, hit `0.875`, avg `0.052906`, median `0.075995`, mae `0.070183`
- 60d: sample `8`, hit `1.0`, avg `0.105888`, median `0.099838`, mae `0.105888`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.75, 'avg_return': 0.00704, 'median_return': 0.011414, 'mean_absolute_return': 0.016546, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.037129}, '5d': {'sample_size': 40, 'hit_rate': 0.625, 'avg_return': 0.007358, 'median_return': 0.008152, 'mean_absolute_return': 0.02045, 'max_adverse_excursion': -0.037174, 'max_favorable_excursion': 0.049393}, '10d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.001795, 'median_return': 0.011031, 'mean_absolute_return': 0.031987, 'max_adverse_excursion': -0.104082, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.65, 'avg_return': 0.017632, 'median_return': 0.03107, 'mean_absolute_return': 0.051064, 'max_adverse_excursion': -0.122656, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 40, 'hit_rate': 0.85, 'avg_return': 0.070823, 'median_return': 0.087104, 'mean_absolute_return': 0.07708, 'max_adverse_excursion': -0.037053, 'max_favorable_excursion': 0.144029}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.009847, 'median_return': 0.0214, 'mean_absolute_return': 0.021051, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.012025, 'median_return': 0.013852, 'mean_absolute_return': 0.024162, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.045153}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.01316, 'median_return': 0.024811, 'mean_absolute_return': 0.035114, 'max_adverse_excursion': -0.050912, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.052906, 'median_return': 0.075995, 'mean_absolute_return': 0.070183, 'max_adverse_excursion': -0.069108, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.105888, 'median_return': 0.099838, 'mean_absolute_return': 0.105888, 'max_adverse_excursion': 0.065766, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.6806, 'avg_return': 0.005823, 'median_return': 0.008833, 'mean_absolute_return': 0.018841, 'max_adverse_excursion': -0.052474, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 72, 'hit_rate': 0.5694, 'avg_return': 0.005883, 'median_return': 0.00726, 'mean_absolute_return': 0.022922, 'max_adverse_excursion': -0.04784, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 72, 'hit_rate': 0.5694, 'avg_return': 0.005108, 'median_return': 0.011619, 'mean_absolute_return': 0.043816, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.019628, 'median_return': 0.029348, 'mean_absolute_return': 0.060804, 'max_adverse_excursion': -0.122656, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.7222, 'avg_return': 0.0633, 'median_return': 0.082988, 'mean_absolute_return': 0.092951, 'max_adverse_excursion': -0.129489, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.575}, '5d': {'sample_size': 80, 'hit_rate': 0.5375}, '10d': {'sample_size': 80, 'hit_rate': 0.5125}, '20d': {'sample_size': 80, 'hit_rate': 0.5375}, '60d': {'sample_size': 80, 'hit_rate': 0.6}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.675, 'primary_minus_secondary': -0.1, 'both_hit': 30, 'both_miss': 10}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.5875, 'primary_minus_secondary': -0.05, 'both_hit': 25, 'both_miss': 15}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.05, 'both_hit': 23, 'both_miss': 17}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.075, 'both_hit': 26, 'both_miss': 14}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.75, 'primary_minus_secondary': -0.15, 'both_hit': 34, 'both_miss': 6}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.9, 'avg_return': 0.020092, 'median_return': 0.025479, 'mean_absolute_return': 0.025881, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 20, 'hit_rate': 0.9, 'avg_return': 0.026089, 'median_return': 0.032333, 'mean_absolute_return': 0.032771, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 20, 'hit_rate': 0.85, 'avg_return': 0.041037, 'median_return': 0.067569, 'mean_absolute_return': 0.06899, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 20, 'hit_rate': 0.85, 'avg_return': 0.072904, 'median_return': 0.089282, 'mean_absolute_return': 0.091837, 'max_adverse_excursion': -0.099264, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 20, 'hit_rate': 0.9, 'avg_return': 0.136867, 'median_return': 0.164253, 'mean_absolute_return': 0.14413, 'max_adverse_excursion': -0.069897, 'max_favorable_excursion': 0.258847}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.6, 'avg_return': 0.001604, 'median_return': 0.006321, 'mean_absolute_return': 0.016789, 'max_adverse_excursion': -0.052474, 'max_favorable_excursion': 0.0414}, '5d': {'sample_size': 60, 'hit_rate': 0.4833, 'avg_return': -3.3e-05, 'median_return': -0.003796, 'mean_absolute_return': 0.019805, 'max_adverse_excursion': -0.04784, 'max_favorable_excursion': 0.049393}, '10d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.005795, 'median_return': -0.00304, 'mean_absolute_return': 0.034264, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.080442}, '20d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': 0.006306, 'median_return': 0.025541, 'mean_absolute_return': 0.05171, 'max_adverse_excursion': -0.122656, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 60, 'hit_rate': 0.7, 'avg_return': 0.044455, 'median_return': 0.065995, 'mean_absolute_return': 0.077616, 'max_adverse_excursion': -0.129489, 'max_favorable_excursion': 0.194911}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.75`, avg `0.00704`, median `0.011414`, mae `0.016546`
- 5d: sample `40`, hit `0.625`, avg `0.007358`, median `0.008152`, mae `0.02045`
- 10d: sample `40`, hit `0.575`, avg `0.001795`, median `0.011031`, mae `0.031987`
- 20d: sample `40`, hit `0.65`, avg `0.017632`, median `0.03107`, mae `0.051064`
- 60d: sample `40`, hit `0.85`, avg `0.070823`, median `0.087104`, mae `0.07708`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.6`, avg `0.005411`, median `0.007362`, mae `0.021578`
- 5d: sample `40`, hit `0.55`, avg `0.005637`, median `0.006018`, mae `0.025642`
- 10d: sample `40`, hit `0.55`, avg `0.010031`, median `0.021169`, mae `0.053904`
- 20d: sample `40`, hit `0.575`, avg `0.028279`, median `0.05004`, mae `0.072419`
- 60d: sample `40`, hit `0.65`, avg `0.064294`, median `0.098961`, mae `0.111409`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.75`, avg `0.00704`, median `0.011414`, mae `0.016546`
- 5d: sample `40`, hit `0.625`, avg `0.007358`, median `0.008152`, mae `0.02045`
- 10d: sample `40`, hit `0.575`, avg `0.001795`, median `0.011031`, mae `0.031987`
- 20d: sample `40`, hit `0.65`, avg `0.017632`, median `0.03107`, mae `0.051064`
- 60d: sample `40`, hit `0.85`, avg `0.070823`, median `0.087104`, mae `0.07708`

### breadth_conflicted_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_confirmed_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.8`, avg `0.005775`, median `0.010897`, mae `0.013014`
- 5d: sample `20`, hit `0.6`, avg `0.00468`, median `0.00774`, mae `0.015424`
- 10d: sample `20`, hit `0.55`, avg `-0.004883`, median `0.003815`, mae `0.02723`
- 20d: sample `20`, hit `0.65`, avg `0.012722`, median `0.029348`, mae `0.041169`
- 60d: sample `20`, hit `0.75`, avg `0.050668`, median `0.081673`, mae `0.062166`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.020092`, median `0.025479`, mae `0.025881`
- 5d: sample `20`, hit `0.9`, avg `0.026089`, median `0.032333`, mae `0.032771`
- 10d: sample `20`, hit `0.85`, avg `0.041037`, median `0.067569`, mae `0.06899`
- 20d: sample `20`, hit `0.85`, avg `0.072904`, median `0.089282`, mae `0.091837`
- 60d: sample `20`, hit `0.9`, avg `0.136867`, median `0.164253`, mae `0.14413`

### bounce_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.75`, avg `0.00704`, median `0.011414`, mae `0.016546`
- 5d: sample `40`, hit `0.625`, avg `0.007358`, median `0.008152`, mae `0.02045`
- 10d: sample `40`, hit `0.575`, avg `0.001795`, median `0.011031`, mae `0.031987`
- 20d: sample `40`, hit `0.65`, avg `0.017632`, median `0.03107`, mae `0.051064`
- 60d: sample `40`, hit `0.85`, avg `0.070823`, median `0.087104`, mae `0.07708`

### bounce_without_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### trend_reversal_with_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.8`, avg `0.005775`, median `0.010897`, mae `0.013014`
- 5d: sample `20`, hit `0.6`, avg `0.00468`, median `0.00774`, mae `0.015424`
- 10d: sample `20`, hit `0.55`, avg `-0.004883`, median `0.003815`, mae `0.02723`
- 20d: sample `20`, hit `0.65`, avg `0.012722`, median `0.029348`, mae `0.041169`
- 60d: sample `20`, hit `0.75`, avg `0.050668`, median `0.081673`, mae `0.062166`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `40`
- 3d: sample `40`, hit `0.6`, avg `0.005411`, median `0.007362`, mae `0.021578`
- 5d: sample `40`, hit `0.55`, avg `0.005637`, median `0.006018`, mae `0.025642`
- 10d: sample `40`, hit `0.55`, avg `0.010031`, median `0.021169`, mae `0.053904`
- 20d: sample `40`, hit `0.575`, avg `0.028279`, median `0.05004`, mae `0.072419`
- 60d: sample `40`, hit `0.65`, avg `0.064294`, median `0.098961`, mae `0.111409`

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
- 3d: sample `40`, hit `0.75`, avg `0.00704`, median `0.011414`, mae `0.016546`
- 5d: sample `40`, hit `0.625`, avg `0.007358`, median `0.008152`, mae `0.02045`
- 10d: sample `40`, hit `0.575`, avg `0.001795`, median `0.011031`, mae `0.031987`
- 20d: sample `40`, hit `0.65`, avg `0.017632`, median `0.03107`, mae `0.051064`
- 60d: sample `40`, hit `0.85`, avg `0.070823`, median `0.087104`, mae `0.07708`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.675`, avg `0.006226`, median `0.009859`, mae `0.019062`
- 5d: sample `80`, hit `0.5875`, avg `0.006497`, median `0.00774`, mae `0.023046`
- 10d: sample `80`, hit `0.5625`, avg `0.005913`, median `0.011619`, mae `0.042946`
- 20d: sample `80`, hit `0.6125`, avg `0.022955`, median `0.034726`, mae `0.061742`
- 60d: sample `80`, hit `0.75`, avg `0.067558`, median `0.087104`, mae `0.094244`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `40`
- 3d: sample `40`, hit `0.75`, avg `0.00704`, median `0.011414`, mae `0.016546`
- 5d: sample `40`, hit `0.625`, avg `0.007358`, median `0.008152`, mae `0.02045`
- 10d: sample `40`, hit `0.575`, avg `0.001795`, median `0.011031`, mae `0.031987`
- 20d: sample `40`, hit `0.65`, avg `0.017632`, median `0.03107`, mae `0.051064`
- 60d: sample `40`, hit `0.85`, avg `0.070823`, median `0.087104`, mae `0.07708`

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
