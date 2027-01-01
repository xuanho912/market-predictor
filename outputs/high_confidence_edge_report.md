# High Confidence Edge Report

Generated at: `2027-01-01T02:35:54.571428+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `320`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `320`, gate `stronger_evidence`
- 5d: completed `320`, gate `stronger_evidence`
- 10d: completed `320`, gate `stronger_evidence`
- 20d: completed `320`, gate `stronger_evidence`
- 60d: completed `320`, gate `stronger_evidence`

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
- 3d: sample `40`, hit `0.675`, avg `0.005649`, median `0.012217`, mae `0.014681`
- 5d: sample `40`, hit `0.625`, avg `0.007386`, median `0.009709`, mae `0.018473`
- 10d: sample `40`, hit `0.8`, avg `0.016378`, median `0.013069`, mae `0.022947`
- 20d: sample `40`, hit `0.85`, avg `0.044153`, median `0.048877`, mae `0.047494`
- 60d: sample `40`, hit `0.975`, avg `0.105654`, median `0.113428`, mae `0.106695`

### WEAK_EDGE
- sample_size: `40`
- 3d: sample `40`, hit `0.7`, avg `0.011876`, median `0.018644`, mae `0.021723`
- 5d: sample `40`, hit `0.6`, avg `0.015829`, median `0.014781`, mae `0.029285`
- 10d: sample `40`, hit `0.6`, avg `0.025155`, median `0.03261`, mae `0.057198`
- 20d: sample `40`, hit `0.65`, avg `0.046966`, median `0.058246`, mae `0.075322`
- 60d: sample `40`, hit `0.65`, avg `0.09024`, median `0.129489`, mae `0.1303`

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
- 3d: sample `8`, hit `0.625`, avg `0.006637`, median `0.017967`, mae `0.017842`
- 5d: sample `8`, hit `0.625`, avg `0.008477`, median `0.021578`, mae `0.023132`
- 10d: sample `8`, hit `0.625`, avg `0.013648`, median `0.013069`, mae `0.022874`
- 20d: sample `8`, hit `0.75`, avg `0.042727`, median `0.058396`, mae `0.045225`
- 60d: sample `8`, hit `1.0`, avg `0.119306`, median `0.121826`, mae `0.119306`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.625`, avg `0.006637`, median `0.017967`, mae `0.017842`
- 5d: sample `8`, hit `0.625`, avg `0.008477`, median `0.021578`, mae `0.023132`
- 10d: sample `8`, hit `0.625`, avg `0.013648`, median `0.013069`, mae `0.022874`
- 20d: sample `8`, hit `0.75`, avg `0.042727`, median `0.058396`, mae `0.045225`
- 60d: sample `8`, hit `1.0`, avg `0.119306`, median `0.121826`, mae `0.119306`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.005649, 'median_return': 0.012217, 'mean_absolute_return': 0.014681, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.625, 'avg_return': 0.007386, 'median_return': 0.009709, 'mean_absolute_return': 0.018473, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.045153}, '10d': {'sample_size': 40, 'hit_rate': 0.8, 'avg_return': 0.016378, 'median_return': 0.013069, 'mean_absolute_return': 0.022947, 'max_adverse_excursion': -0.038784, 'max_favorable_excursion': 0.076268}, '20d': {'sample_size': 40, 'hit_rate': 0.85, 'avg_return': 0.044153, 'median_return': 0.048877, 'mean_absolute_return': 0.047494, 'max_adverse_excursion': -0.019951, 'max_favorable_excursion': 0.094166}, '60d': {'sample_size': 40, 'hit_rate': 0.975, 'avg_return': 0.105654, 'median_return': 0.113428, 'mean_absolute_return': 0.106695, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.156899}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.006637, 'median_return': 0.017967, 'mean_absolute_return': 0.017842, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.008477, 'median_return': 0.021578, 'mean_absolute_return': 0.023132, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.013648, 'median_return': 0.013069, 'mean_absolute_return': 0.022874, 'max_adverse_excursion': -0.030486, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.042727, 'median_return': 0.058396, 'mean_absolute_return': 0.045225, 'max_adverse_excursion': -0.005283, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.119306, 'median_return': 0.121826, 'mean_absolute_return': 0.119306, 'max_adverse_excursion': 0.099512, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.6944, 'avg_return': 0.008999, 'median_return': 0.012272, 'mean_absolute_return': 0.018242, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 72, 'hit_rate': 0.6111, 'avg_return': 0.011955, 'median_return': 0.010241, 'mean_absolute_return': 0.023962, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 72, 'hit_rate': 0.7083, 'avg_return': 0.021557, 'median_return': 0.017201, 'mean_absolute_return': 0.041983, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.75, 'avg_return': 0.045874, 'median_return': 0.051905, 'mean_absolute_return': 0.063206, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.7917, 'avg_return': 0.095574, 'median_return': 0.114629, 'mean_absolute_return': 0.118408, 'max_adverse_excursion': -0.101583, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4875}, '5d': {'sample_size': 80, 'hit_rate': 0.5125}, '10d': {'sample_size': 80, 'hit_rate': 0.6}, '20d': {'sample_size': 80, 'hit_rate': 0.6}, '60d': {'sample_size': 80, 'hit_rate': 0.6625}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.4, 'primary_minus_secondary': 0.2, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.4, 'primary_minus_secondary': 0.2, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.3375, 'primary_minus_secondary': 0.325, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.7667, 'avg_return': 0.011681, 'median_return': 0.014926, 'mean_absolute_return': 0.019358, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 60, 'hit_rate': 0.7333, 'avg_return': 0.01764, 'median_return': 0.016468, 'mean_absolute_return': 0.026434, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 60, 'hit_rate': 0.8333, 'avg_return': 0.031603, 'median_return': 0.024811, 'mean_absolute_return': 0.041267, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 60, 'hit_rate': 0.8667, 'avg_return': 0.063013, 'median_return': 0.060823, 'mean_absolute_return': 0.068243, 'max_adverse_excursion': -0.078831, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.95, 'avg_return': 0.127693, 'median_return': 0.120937, 'mean_absolute_return': 0.130808, 'max_adverse_excursion': -0.069897, 'max_favorable_excursion': 0.258847}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': 8e-06, 'median_return': -0.0002, 'mean_absolute_return': 0.014733, 'max_adverse_excursion': -0.034906, 'max_favorable_excursion': 0.041771}, '5d': {'sample_size': 20, 'hit_rate': 0.25, 'avg_return': -0.006491, 'median_return': -0.008093, 'mean_absolute_return': 0.016215, 'max_adverse_excursion': -0.039432, 'max_favorable_excursion': 0.038052}, '10d': {'sample_size': 20, 'hit_rate': 0.3, 'avg_return': -0.011743, 'median_return': -0.020994, 'mean_absolute_return': 0.036488, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.080442}, '20d': {'sample_size': 20, 'hit_rate': 0.4, 'avg_return': -0.006802, 'median_return': -0.007779, 'mean_absolute_return': 0.040903, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.088538}, '60d': {'sample_size': 20, 'hit_rate': 0.4, 'avg_return': 0.00871, 'median_return': -0.041363, 'mean_absolute_return': 0.081566, 'max_adverse_excursion': -0.101583, 'max_favorable_excursion': 0.194911}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.675`, avg `0.005649`, median `0.012217`, mae `0.014681`
- 5d: sample `40`, hit `0.625`, avg `0.007386`, median `0.009709`, mae `0.018473`
- 10d: sample `40`, hit `0.8`, avg `0.016378`, median `0.013069`, mae `0.022947`
- 20d: sample `40`, hit `0.85`, avg `0.044153`, median `0.048877`, mae `0.047494`
- 60d: sample `40`, hit `0.975`, avg `0.105654`, median `0.113428`, mae `0.106695`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.7`, avg `0.011876`, median `0.018644`, mae `0.021723`
- 5d: sample `40`, hit `0.6`, avg `0.015829`, median `0.014781`, mae `0.029285`
- 10d: sample `40`, hit `0.6`, avg `0.025155`, median `0.03261`, mae `0.057198`
- 20d: sample `40`, hit `0.65`, avg `0.046966`, median `0.058246`, mae `0.075322`
- 60d: sample `40`, hit `0.65`, avg `0.09024`, median `0.129489`, mae `0.1303`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.675`, avg `0.005649`, median `0.012217`, mae `0.014681`
- 5d: sample `40`, hit `0.625`, avg `0.007386`, median `0.009709`, mae `0.018473`
- 10d: sample `40`, hit `0.8`, avg `0.016378`, median `0.013069`, mae `0.022947`
- 20d: sample `40`, hit `0.85`, avg `0.044153`, median `0.048877`, mae `0.047494`
- 60d: sample `40`, hit `0.975`, avg `0.105654`, median `0.113428`, mae `0.106695`

### breadth_conflicted_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_confirmed_reversal_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.675`, avg `0.005649`, median `0.012217`, mae `0.014681`
- 5d: sample `40`, hit `0.625`, avg `0.007386`, median `0.009709`, mae `0.018473`
- 10d: sample `40`, hit `0.8`, avg `0.016378`, median `0.013069`, mae `0.022947`
- 20d: sample `40`, hit `0.85`, avg `0.044153`, median `0.048877`, mae `0.047494`
- 60d: sample `40`, hit `0.975`, avg `0.105654`, median `0.113428`, mae `0.106695`

### breadth_conflicted_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.675`, avg `0.005649`, median `0.012217`, mae `0.014681`
- 5d: sample `40`, hit `0.625`, avg `0.007386`, median `0.009709`, mae `0.018473`
- 10d: sample `40`, hit `0.8`, avg `0.016378`, median `0.013069`, mae `0.022947`
- 20d: sample `40`, hit `0.85`, avg `0.044153`, median `0.048877`, mae `0.047494`
- 60d: sample `40`, hit `0.975`, avg `0.105654`, median `0.113428`, mae `0.106695`

### bounce_without_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### trend_reversal_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.675`, avg `0.005649`, median `0.012217`, mae `0.014681`
- 5d: sample `40`, hit `0.625`, avg `0.007386`, median `0.009709`, mae `0.018473`
- 10d: sample `40`, hit `0.8`, avg `0.016378`, median `0.013069`, mae `0.022947`
- 20d: sample `40`, hit `0.85`, avg `0.044153`, median `0.048877`, mae `0.047494`
- 60d: sample `40`, hit `0.975`, avg `0.105654`, median `0.113428`, mae `0.106695`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `40`
- 3d: sample `40`, hit `0.7`, avg `0.011876`, median `0.018644`, mae `0.021723`
- 5d: sample `40`, hit `0.6`, avg `0.015829`, median `0.014781`, mae `0.029285`
- 10d: sample `40`, hit `0.6`, avg `0.025155`, median `0.03261`, mae `0.057198`
- 20d: sample `40`, hit `0.65`, avg `0.046966`, median `0.058246`, mae `0.075322`
- 60d: sample `40`, hit `0.65`, avg `0.09024`, median `0.129489`, mae `0.1303`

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
- 3d: sample `80`, hit `0.6875`, avg `0.008763`, median `0.012272`, mae `0.018202`
- 5d: sample `80`, hit `0.6125`, avg `0.011607`, median `0.010241`, mae `0.023879`
- 10d: sample `80`, hit `0.7`, avg `0.020766`, median `0.017046`, mae `0.040072`
- 20d: sample `80`, hit `0.75`, avg `0.045559`, median `0.051905`, mae `0.061408`
- 60d: sample `80`, hit `0.8125`, avg `0.097947`, median `0.117605`, mae `0.118498`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `40`
- 3d: sample `40`, hit `0.675`, avg `0.005649`, median `0.012217`, mae `0.014681`
- 5d: sample `40`, hit `0.625`, avg `0.007386`, median `0.009709`, mae `0.018473`
- 10d: sample `40`, hit `0.8`, avg `0.016378`, median `0.013069`, mae `0.022947`
- 20d: sample `40`, hit `0.85`, avg `0.044153`, median `0.048877`, mae `0.047494`
- 60d: sample `40`, hit `0.975`, avg `0.105654`, median `0.113428`, mae `0.106695`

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
