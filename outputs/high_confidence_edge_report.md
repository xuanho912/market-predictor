# High Confidence Edge Report

Generated at: `2026-12-25T01:52:07.565901+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `304`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `historical_proxy_supports_higher_confidence_but_forward_validation_required`

## Forward Sample Gates

- 3d: completed `304`, gate `stronger_evidence`
- 5d: completed `304`, gate `stronger_evidence`
- 10d: completed `304`, gate `stronger_evidence`
- 20d: completed `304`, gate `stronger_evidence`
- 60d: completed `304`, gate `stronger_evidence`

## By Edge Status

### STRONG_EDGE
- sample_size: `40`
- 3d: sample `40`, hit `0.8`, avg `0.010606`, median `0.012355`, mae `0.015532`
- 5d: sample `40`, hit `0.775`, avg `0.01422`, median `0.013852`, mae `0.020688`
- 10d: sample `40`, hit `0.825`, avg `0.019455`, median `0.01704`, mae `0.022549`
- 20d: sample `40`, hit `0.9`, avg `0.040722`, median `0.039296`, mae `0.042663`
- 60d: sample `40`, hit `0.975`, avg `0.09052`, median `0.096597`, mae `0.091561`

### MODERATE_EDGE
- sample_size: `40`
- 3d: sample `40`, hit `0.725`, avg `0.011336`, median `0.01766`, mae `0.021541`
- 5d: sample `40`, hit `0.675`, avg `0.013644`, median `0.018242`, mae `0.028731`
- 10d: sample `40`, hit `0.675`, avg `0.021696`, median `0.02569`, mae `0.047541`
- 20d: sample `40`, hit `0.725`, avg `0.040359`, median `0.039427`, mae `0.064878`
- 60d: sample `40`, hit `0.7`, avg `0.066066`, median `0.114354`, mae `0.113745`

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
- 3d: sample `8`, hit `1.0`, avg `0.020794`, median `0.022579`, mae `0.020794`
- 5d: sample `8`, hit `0.875`, avg `0.023467`, median `0.03199`, mae `0.025479`
- 10d: sample `8`, hit `1.0`, avg `0.031896`, median `0.041976`, mae `0.031896`
- 20d: sample `8`, hit `1.0`, avg `0.059807`, median `0.075995`, mae `0.059807`
- 60d: sample `8`, hit `1.0`, avg `0.095475`, median `0.095628`, mae `0.095475`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `1.0`, avg `0.020794`, median `0.022579`, mae `0.020794`
- 5d: sample `8`, hit `0.875`, avg `0.023467`, median `0.03199`, mae `0.025479`
- 10d: sample `8`, hit `1.0`, avg `0.031896`, median `0.041976`, mae `0.031896`
- 20d: sample `8`, hit `1.0`, avg `0.059807`, median `0.075995`, mae `0.059807`
- 60d: sample `8`, hit `1.0`, avg `0.095475`, median `0.095628`, mae `0.095475`

### confidence validation
- `{'strong_edge': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.8, 'avg_return': 0.010606, 'median_return': 0.012355, 'mean_absolute_return': 0.015532, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.038672}, '5d': {'sample_size': 40, 'hit_rate': 0.775, 'avg_return': 0.01422, 'median_return': 0.013852, 'mean_absolute_return': 0.020688, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.055287}, '10d': {'sample_size': 40, 'hit_rate': 0.825, 'avg_return': 0.019455, 'median_return': 0.01704, 'mean_absolute_return': 0.022549, 'max_adverse_excursion': -0.030486, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.9, 'avg_return': 0.040722, 'median_return': 0.039296, 'mean_absolute_return': 0.042663, 'max_adverse_excursion': -0.015145, 'max_favorable_excursion': 0.097919}, '60d': {'sample_size': 40, 'hit_rate': 0.975, 'avg_return': 0.09052, 'median_return': 0.096597, 'mean_absolute_return': 0.091561, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.144029}}}, 'moderate_edge': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.011336, 'median_return': 0.01766, 'mean_absolute_return': 0.021541, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.013644, 'median_return': 0.018242, 'mean_absolute_return': 0.028731, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.021696, 'median_return': 0.02569, 'mean_absolute_return': 0.047541, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.040359, 'median_return': 0.039427, 'mean_absolute_return': 0.064878, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.066066, 'median_return': 0.114354, 'mean_absolute_return': 0.113745, 'max_adverse_excursion': -0.195048, 'max_favorable_excursion': 0.232234}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.020794, 'median_return': 0.022579, 'mean_absolute_return': 0.020794, 'max_adverse_excursion': 0.012355, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.023467, 'median_return': 0.03199, 'mean_absolute_return': 0.025479, 'max_adverse_excursion': -0.00805, 'max_favorable_excursion': 0.045153}, '10d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.031896, 'median_return': 0.041976, 'mean_absolute_return': 0.031896, 'max_adverse_excursion': 0.001517, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.059807, 'median_return': 0.075995, 'mean_absolute_return': 0.059807, 'max_adverse_excursion': 0.024743, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.095475, 'median_return': 0.095628, 'mean_absolute_return': 0.095475, 'max_adverse_excursion': 0.082251, 'max_favorable_excursion': 0.131774}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.7361, 'avg_return': 0.00988, 'median_return': 0.011957, 'mean_absolute_return': 0.018286, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 72, 'hit_rate': 0.7083, 'avg_return': 0.012872, 'median_return': 0.013411, 'mean_absolute_return': 0.024623, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 72, 'hit_rate': 0.7222, 'avg_return': 0.019318, 'median_return': 0.017201, 'mean_absolute_return': 0.035395, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 72, 'hit_rate': 0.7917, 'avg_return': 0.0384, 'median_return': 0.036255, 'mean_absolute_return': 0.0531, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.8194, 'avg_return': 0.076384, 'median_return': 0.10344, 'mean_absolute_return': 0.10345, 'max_adverse_excursion': -0.195048, 'max_favorable_excursion': 0.232234}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.7625}, '5d': {'sample_size': 80, 'hit_rate': 0.725}, '10d': {'sample_size': 80, 'hit_rate': 0.75}, '20d': {'sample_size': 80, 'hit_rate': 0.8125}, '60d': {'sample_size': 80, 'hit_rate': 0.8375}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.7625, 'secondary_hit_rate': 0.7625, 'primary_minus_secondary': 0.0, 'both_hit': 61, 'both_miss': 19}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.725, 'secondary_hit_rate': 0.725, 'primary_minus_secondary': 0.0, 'both_hit': 58, 'both_miss': 22}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.75, 'secondary_hit_rate': 0.75, 'primary_minus_secondary': 0.0, 'both_hit': 60, 'both_miss': 20}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.8125, 'secondary_hit_rate': 0.8125, 'primary_minus_secondary': 0.0, 'both_hit': 65, 'both_miss': 15}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.8375, 'secondary_hit_rate': 0.8375, 'primary_minus_secondary': 0.0, 'both_hit': 67, 'both_miss': 13}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.011336, 'median_return': 0.01766, 'mean_absolute_return': 0.021541, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.013644, 'median_return': 0.018242, 'mean_absolute_return': 0.028731, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.021696, 'median_return': 0.02569, 'mean_absolute_return': 0.047541, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.040359, 'median_return': 0.039427, 'mean_absolute_return': 0.064878, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.066066, 'median_return': 0.114354, 'mean_absolute_return': 0.113745, 'max_adverse_excursion': -0.195048, 'max_favorable_excursion': 0.232234}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.8, 'avg_return': 0.010606, 'median_return': 0.012355, 'mean_absolute_return': 0.015532, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.038672}, '5d': {'sample_size': 40, 'hit_rate': 0.775, 'avg_return': 0.01422, 'median_return': 0.013852, 'mean_absolute_return': 0.020688, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.055287}, '10d': {'sample_size': 40, 'hit_rate': 0.825, 'avg_return': 0.019455, 'median_return': 0.01704, 'mean_absolute_return': 0.022549, 'max_adverse_excursion': -0.030486, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.9, 'avg_return': 0.040722, 'median_return': 0.039296, 'mean_absolute_return': 0.042663, 'max_adverse_excursion': -0.015145, 'max_favorable_excursion': 0.097919}, '60d': {'sample_size': 40, 'hit_rate': 0.975, 'avg_return': 0.09052, 'median_return': 0.096597, 'mean_absolute_return': 0.091561, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.8`, avg `0.010606`, median `0.012355`, mae `0.015532`
- 5d: sample `40`, hit `0.775`, avg `0.01422`, median `0.013852`, mae `0.020688`
- 10d: sample `40`, hit `0.825`, avg `0.019455`, median `0.01704`, mae `0.022549`
- 20d: sample `40`, hit `0.9`, avg `0.040722`, median `0.039296`, mae `0.042663`
- 60d: sample `40`, hit `0.975`, avg `0.09052`, median `0.096597`, mae `0.091561`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.725`, avg `0.011336`, median `0.01766`, mae `0.021541`
- 5d: sample `40`, hit `0.675`, avg `0.013644`, median `0.018242`, mae `0.028731`
- 10d: sample `40`, hit `0.675`, avg `0.021696`, median `0.02569`, mae `0.047541`
- 20d: sample `40`, hit `0.725`, avg `0.040359`, median `0.039427`, mae `0.064878`
- 60d: sample `40`, hit `0.7`, avg `0.066066`, median `0.114354`, mae `0.113745`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.8`, avg `0.010606`, median `0.012355`, mae `0.015532`
- 5d: sample `40`, hit `0.775`, avg `0.01422`, median `0.013852`, mae `0.020688`
- 10d: sample `40`, hit `0.825`, avg `0.019455`, median `0.01704`, mae `0.022549`
- 20d: sample `40`, hit `0.9`, avg `0.040722`, median `0.039296`, mae `0.042663`
- 60d: sample `40`, hit `0.975`, avg `0.09052`, median `0.096597`, mae `0.091561`

### breadth_conflicted_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.725`, avg `0.011336`, median `0.01766`, mae `0.021541`
- 5d: sample `40`, hit `0.675`, avg `0.013644`, median `0.018242`, mae `0.028731`
- 10d: sample `40`, hit `0.675`, avg `0.021696`, median `0.02569`, mae `0.047541`
- 20d: sample `40`, hit `0.725`, avg `0.040359`, median `0.039427`, mae `0.064878`
- 60d: sample `40`, hit `0.7`, avg `0.066066`, median `0.114354`, mae `0.113745`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.85`, avg `0.016921`, median `0.022448`, mae `0.023881`
- 5d: sample `20`, hit `0.75`, avg `0.020541`, median `0.025024`, mae `0.032616`
- 10d: sample `20`, hit `0.8`, avg `0.032809`, median `0.046055`, mae `0.050315`
- 20d: sample `20`, hit `0.9`, avg `0.068421`, median `0.058246`, mae `0.077428`
- 60d: sample `20`, hit `0.9`, avg `0.119242`, median `0.147287`, mae `0.126505`

### bounce_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.8`, avg `0.010606`, median `0.012355`, mae `0.015532`
- 5d: sample `40`, hit `0.775`, avg `0.01422`, median `0.013852`, mae `0.020688`
- 10d: sample `40`, hit `0.825`, avg `0.019455`, median `0.01704`, mae `0.022549`
- 20d: sample `40`, hit `0.9`, avg `0.040722`, median `0.039296`, mae `0.042663`
- 60d: sample `40`, hit `0.975`, avg `0.09052`, median `0.096597`, mae `0.091561`

### bounce_without_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.725`, avg `0.011336`, median `0.01766`, mae `0.021541`
- 5d: sample `40`, hit `0.675`, avg `0.013644`, median `0.018242`, mae `0.028731`
- 10d: sample `40`, hit `0.675`, avg `0.021696`, median `0.02569`, mae `0.047541`
- 20d: sample `40`, hit `0.725`, avg `0.040359`, median `0.039427`, mae `0.064878`
- 60d: sample `40`, hit `0.7`, avg `0.066066`, median `0.114354`, mae `0.113745`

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
- 3d: sample `40`, hit `0.8`, avg `0.010606`, median `0.012355`, mae `0.015532`
- 5d: sample `40`, hit `0.775`, avg `0.01422`, median `0.013852`, mae `0.020688`
- 10d: sample `40`, hit `0.825`, avg `0.019455`, median `0.01704`, mae `0.022549`
- 20d: sample `40`, hit `0.9`, avg `0.040722`, median `0.039296`, mae `0.042663`
- 60d: sample `40`, hit `0.975`, avg `0.09052`, median `0.096597`, mae `0.091561`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.7625`, avg `0.010971`, median `0.012542`, mae `0.018537`
- 5d: sample `80`, hit `0.725`, avg `0.013932`, median `0.014781`, mae `0.024709`
- 10d: sample `80`, hit `0.75`, avg `0.020575`, median `0.018352`, mae `0.035045`
- 20d: sample `80`, hit `0.8125`, avg `0.040541`, median `0.039296`, mae `0.05377`
- 60d: sample `80`, hit `0.8375`, avg `0.078293`, median `0.099719`, mae `0.102653`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `80`
- 3d: sample `80`, hit `0.7625`, avg `0.010971`, median `0.012542`, mae `0.018537`
- 5d: sample `80`, hit `0.725`, avg `0.013932`, median `0.014781`, mae `0.024709`
- 10d: sample `80`, hit `0.75`, avg `0.020575`, median `0.018352`, mae `0.035045`
- 20d: sample `80`, hit `0.8125`, avg `0.040541`, median `0.039296`, mae `0.05377`
- 60d: sample `80`, hit `0.8375`, avg `0.078293`, median `0.099719`, mae `0.102653`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.7625`, avg `0.010971`, median `0.012542`, mae `0.018537`
- 5d: sample `80`, hit `0.725`, avg `0.013932`, median `0.014781`, mae `0.024709`
- 10d: sample `80`, hit `0.75`, avg `0.020575`, median `0.018352`, mae `0.035045`
- 20d: sample `80`, hit `0.8125`, avg `0.040541`, median `0.039296`, mae `0.05377`
- 60d: sample `80`, hit `0.8375`, avg `0.078293`, median `0.099719`, mae `0.102653`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.7625`, avg `0.010971`, median `0.012542`, mae `0.018537`
- 5d: sample `80`, hit `0.725`, avg `0.013932`, median `0.014781`, mae `0.024709`
- 10d: sample `80`, hit `0.75`, avg `0.020575`, median `0.018352`, mae `0.035045`
- 20d: sample `80`, hit `0.8125`, avg `0.040541`, median `0.039296`, mae `0.05377`
- 60d: sample `80`, hit `0.8375`, avg `0.078293`, median `0.099719`, mae `0.102653`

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
