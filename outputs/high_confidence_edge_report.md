# High Confidence Edge Report

Generated at: `2026-12-08T11:55:06.287278+00:00`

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
- 3d: sample `80`, hit `0.55`, avg `0.001864`, median `0.003757`, mae `0.020695`
- 5d: sample `80`, hit `0.5375`, avg `0.001788`, median `0.002223`, mae `0.023917`
- 10d: sample `80`, hit `0.425`, avg `0.001271`, median `-0.00713`, mae `0.030331`
- 20d: sample `80`, hit `0.6125`, avg `0.015063`, median `0.01927`, mae `0.04553`
- 60d: sample `80`, hit `0.6625`, avg `0.030056`, median `0.055105`, mae `0.094268`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `-3.3e-05`, median `0.01272`, mae `0.017761`
- 5d: sample `8`, hit `0.375`, avg `-0.008789`, median `-0.022295`, mae `0.024781`
- 10d: sample `8`, hit `0.25`, avg `-0.002728`, median `-0.006017`, mae `0.015695`
- 20d: sample `8`, hit `0.5`, avg `0.020949`, median `0.043456`, mae `0.04613`
- 60d: sample `8`, hit `0.75`, avg `0.059968`, median `0.099838`, mae `0.081687`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `-3.3e-05`, median `0.01272`, mae `0.017761`
- 5d: sample `8`, hit `0.375`, avg `-0.008789`, median `-0.022295`, mae `0.024781`
- 10d: sample `8`, hit `0.25`, avg `-0.002728`, median `-0.006017`, mae `0.015695`
- 20d: sample `8`, hit `0.5`, avg `0.020949`, median `0.043456`, mae `0.04613`
- 60d: sample `8`, hit `0.75`, avg `0.059968`, median `0.099838`, mae `0.081687`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -3.3e-05, 'median_return': 0.01272, 'mean_absolute_return': 0.017761, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.020753}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.008789, 'median_return': -0.022295, 'mean_absolute_return': 0.024781, 'max_adverse_excursion': -0.040544, 'max_favorable_excursion': 0.047751}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.002728, 'median_return': -0.006017, 'mean_absolute_return': 0.015695, 'max_adverse_excursion': -0.030486, 'max_favorable_excursion': 0.035895}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.020949, 'median_return': 0.043456, 'mean_absolute_return': 0.04613, 'max_adverse_excursion': -0.065343, 'max_favorable_excursion': 0.092742}, '60d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.059968, 'median_return': 0.099838, 'mean_absolute_return': 0.081687, 'max_adverse_excursion': -0.055789, 'max_favorable_excursion': 0.156899}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5556, 'avg_return': 0.002074, 'median_return': 0.003757, 'mean_absolute_return': 0.021021, 'max_adverse_excursion': -0.057907, 'max_favorable_excursion': 0.071126}, '5d': {'sample_size': 72, 'hit_rate': 0.5556, 'avg_return': 0.002963, 'median_return': 0.00224, 'mean_absolute_return': 0.02382, 'max_adverse_excursion': -0.062419, 'max_favorable_excursion': 0.087795}, '10d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': 0.001716, 'median_return': -0.00713, 'mean_absolute_return': 0.031957, 'max_adverse_excursion': -0.06798, 'max_favorable_excursion': 0.13116}, '20d': {'sample_size': 72, 'hit_rate': 0.625, 'avg_return': 0.014409, 'median_return': 0.01927, 'mean_absolute_return': 0.045463, 'max_adverse_excursion': -0.090818, 'max_favorable_excursion': 0.152433}, '60d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.026733, 'median_return': 0.055105, 'mean_absolute_return': 0.095666, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.45}, '5d': {'sample_size': 80, 'hit_rate': 0.4125}, '10d': {'sample_size': 80, 'hit_rate': 0.5}, '20d': {'sample_size': 80, 'hit_rate': 0.3875}, '60d': {'sample_size': 80, 'hit_rate': 0.4375}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.1, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.5875, 'primary_minus_secondary': -0.175, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_minus_secondary': 0.0, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.225, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.125, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': -0.000738, 'median_return': 0.001224, 'mean_absolute_return': 0.018548, 'max_adverse_excursion': -0.057907, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': -0.002942, 'median_return': 0.000526, 'mean_absolute_return': 0.020544, 'max_adverse_excursion': -0.062419, 'max_favorable_excursion': 0.062512}, '10d': {'sample_size': 60, 'hit_rate': 0.4167, 'avg_return': -0.001771, 'median_return': -0.006933, 'mean_absolute_return': 0.025, 'max_adverse_excursion': -0.06798, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.6167, 'avg_return': 0.017744, 'median_return': 0.029348, 'mean_absolute_return': 0.044486, 'max_adverse_excursion': -0.08673, 'max_favorable_excursion': 0.117235}, '60d': {'sample_size': 60, 'hit_rate': 0.7167, 'avg_return': 0.040181, 'median_return': 0.056874, 'mean_absolute_return': 0.084234, 'max_adverse_excursion': -0.183152, 'max_favorable_excursion': 0.195631}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.009668, 'median_return': 0.013965, 'mean_absolute_return': 0.027137, 'max_adverse_excursion': -0.041614, 'max_favorable_excursion': 0.071126}, '5d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.015977, 'median_return': 0.01549, 'mean_absolute_return': 0.034034, 'max_adverse_excursion': -0.042361, 'max_favorable_excursion': 0.087795}, '10d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': 0.010398, 'median_return': -0.014739, 'mean_absolute_return': 0.046325, 'max_adverse_excursion': -0.060137, 'max_favorable_excursion': 0.13116}, '20d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.007018, 'median_return': 0.017719, 'mean_absolute_return': 0.048662, 'max_adverse_excursion': -0.090818, 'max_favorable_excursion': 0.152433}, '60d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.000318, 'median_return': 0.055105, 'mean_absolute_return': 0.124371, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.5167`, avg `-0.000738`, median `0.001224`, mae `0.018548`
- 5d: sample `60`, hit `0.5`, avg `-0.002942`, median `0.000526`, mae `0.020544`
- 10d: sample `60`, hit `0.4167`, avg `-0.001771`, median `-0.006933`, mae `0.025`
- 20d: sample `60`, hit `0.6167`, avg `0.017744`, median `0.029348`, mae `0.044486`
- 60d: sample `60`, hit `0.7167`, avg `0.040181`, median `0.056874`, mae `0.084234`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.009668`, median `0.013965`, mae `0.027137`
- 5d: sample `20`, hit `0.65`, avg `0.015977`, median `0.01549`, mae `0.034034`
- 10d: sample `20`, hit `0.45`, avg `0.010398`, median `-0.014739`, mae `0.046325`
- 20d: sample `20`, hit `0.6`, avg `0.007018`, median `0.017719`, mae `0.048662`
- 60d: sample `20`, hit `0.5`, avg `-0.000318`, median `0.055105`, mae `0.124371`

### breadth_confirmed_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.001868`, median `0.003757`, mae `0.019142`
- 5d: sample `20`, hit `0.4`, avg `-0.007318`, median `-0.00697`, mae `0.019407`
- 10d: sample `20`, hit `0.35`, avg `-0.004792`, median `-0.006017`, mae `0.02042`
- 20d: sample `20`, hit `0.5`, avg `0.018224`, median `0.016745`, mae `0.043853`
- 60d: sample `20`, hit `0.7`, avg `0.054698`, median `0.099512`, mae `0.083579`

### breadth_conflicted_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_confirmed_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.001868`, median `0.003757`, mae `0.019142`
- 5d: sample `20`, hit `0.4`, avg `-0.007318`, median `-0.00697`, mae `0.019407`
- 10d: sample `20`, hit `0.35`, avg `-0.004792`, median `-0.006017`, mae `0.02042`
- 20d: sample `20`, hit `0.5`, avg `0.018224`, median `0.016745`, mae `0.043853`
- 60d: sample `20`, hit `0.7`, avg `0.054698`, median `0.099512`, mae `0.083579`

### breadth_conflicted_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.001868`, median `0.003757`, mae `0.019142`
- 5d: sample `20`, hit `0.4`, avg `-0.007318`, median `-0.00697`, mae `0.019407`
- 10d: sample `20`, hit `0.35`, avg `-0.004792`, median `-0.006017`, mae `0.02042`
- 20d: sample `20`, hit `0.5`, avg `0.018224`, median `0.016745`, mae `0.043853`
- 60d: sample `20`, hit `0.7`, avg `0.054698`, median `0.099512`, mae `0.083579`

### bounce_without_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### trend_reversal_with_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.001868`, median `0.003757`, mae `0.019142`
- 5d: sample `20`, hit `0.4`, avg `-0.007318`, median `-0.00697`, mae `0.019407`
- 10d: sample `20`, hit `0.35`, avg `-0.004792`, median `-0.006017`, mae `0.02042`
- 20d: sample `20`, hit `0.5`, avg `0.018224`, median `0.016745`, mae `0.043853`
- 60d: sample `20`, hit `0.7`, avg `0.054698`, median `0.099512`, mae `0.083579`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.009668`, median `0.013965`, mae `0.027137`
- 5d: sample `20`, hit `0.65`, avg `0.015977`, median `0.01549`, mae `0.034034`
- 10d: sample `20`, hit `0.45`, avg `0.010398`, median `-0.014739`, mae `0.046325`
- 20d: sample `20`, hit `0.6`, avg `0.007018`, median `0.017719`, mae `0.048662`
- 60d: sample `20`, hit `0.5`, avg `-0.000318`, median `0.055105`, mae `0.124371`

## Internal Resonance Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare aligned internals against surface-only cases before raising confidence.`

### aligned_internal_resonance
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.001868`, median `0.003757`, mae `0.019142`
- 5d: sample `20`, hit `0.4`, avg `-0.007318`, median `-0.00697`, mae `0.019407`
- 10d: sample `20`, hit `0.35`, avg `-0.004792`, median `-0.006017`, mae `0.02042`
- 20d: sample `20`, hit `0.5`, avg `0.018224`, median `0.016745`, mae `0.043853`
- 60d: sample `20`, hit `0.7`, avg `0.054698`, median `0.099512`, mae `0.083579`

### mixed_internal_resonance
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.000685`, median `0.001405`, mae `0.01312`
- 5d: sample `20`, hit `0.55`, avg `-0.002343`, median `0.002462`, mae `0.017152`
- 10d: sample `20`, hit `0.45`, avg `-0.006747`, median `-0.006933`, mae `0.019779`
- 20d: sample `20`, hit `0.8`, avg `0.022954`, median `0.033704`, mae `0.036246`
- 60d: sample `20`, hit `0.85`, avg `0.050473`, median `0.063683`, mae `0.059526`

### surface_only_strength
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_internal_resonance
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.001868`, median `0.003757`, mae `0.019142`
- 5d: sample `20`, hit `0.4`, avg `-0.007318`, median `-0.00697`, mae `0.019407`
- 10d: sample `20`, hit `0.35`, avg `-0.004792`, median `-0.006017`, mae `0.02042`
- 20d: sample `20`, hit `0.5`, avg `0.018224`, median `0.016745`, mae `0.043853`
- 60d: sample `20`, hit `0.7`, avg `0.054698`, median `0.099512`, mae `0.083579`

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
