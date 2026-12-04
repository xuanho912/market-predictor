# High Confidence Edge Report

Generated at: `2026-12-04T02:10:49.284619+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `244`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `244`, gate `stronger_evidence`
- 5d: completed `244`, gate `stronger_evidence`
- 10d: completed `244`, gate `stronger_evidence`
- 20d: completed `244`, gate `stronger_evidence`
- 60d: completed `244`, gate `stronger_evidence`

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
- 3d: sample `40`, hit `0.625`, avg `0.003364`, median `0.004815`, mae `0.01406`
- 5d: sample `40`, hit `0.5`, avg `0.003649`, median `0.002462`, mae `0.018125`
- 10d: sample `40`, hit `0.675`, avg `0.00874`, median `0.008908`, mae `0.024266`
- 20d: sample `40`, hit `0.85`, avg `0.040411`, median `0.043456`, mae `0.043752`
- 60d: sample `40`, hit `0.975`, avg `0.104953`, median `0.113428`, mae `0.105994`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.625`, avg `0.007888`, median `0.011534`, mae `0.021092`
- 5d: sample `40`, hit `0.675`, avg `0.016212`, median `0.018358`, mae `0.028535`
- 10d: sample `40`, hit `0.775`, avg `0.035712`, median `0.035876`, mae `0.047967`
- 20d: sample `40`, hit `0.875`, avg `0.065165`, median `0.072294`, mae `0.07433`
- 60d: sample `40`, hit `0.95`, avg `0.148438`, median `0.144859`, mae `0.151341`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.002103`, median `-0.001658`, mae `0.014837`
- 5d: sample `8`, hit `0.5`, avg `-0.000544`, median `0.007948`, mae `0.018436`
- 10d: sample `8`, hit `0.375`, avg `-0.005622`, median `-0.0004`, mae `0.019791`
- 20d: sample `8`, hit `0.875`, avg `0.04999`, median `0.058396`, mae `0.051167`
- 60d: sample `8`, hit `1.0`, avg `0.118284`, median `0.121826`, mae `0.118284`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.002103`, median `-0.001658`, mae `0.014837`
- 5d: sample `8`, hit `0.5`, avg `-0.000544`, median `0.007948`, mae `0.018436`
- 10d: sample `8`, hit `0.375`, avg `-0.005622`, median `-0.0004`, mae `0.019791`
- 20d: sample `8`, hit `0.875`, avg `0.04999`, median `0.058396`, mae `0.051167`
- 60d: sample `8`, hit `1.0`, avg `0.118284`, median `0.121826`, mae `0.118284`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.625, 'avg_return': 0.003364, 'median_return': 0.004815, 'mean_absolute_return': 0.01406, 'max_adverse_excursion': -0.037834, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': 0.003649, 'median_return': 0.002462, 'mean_absolute_return': 0.018125, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.053457}, '10d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.00874, 'median_return': 0.008908, 'mean_absolute_return': 0.024266, 'max_adverse_excursion': -0.055394, 'max_favorable_excursion': 0.076268}, '20d': {'sample_size': 40, 'hit_rate': 0.85, 'avg_return': 0.040411, 'median_return': 0.043456, 'mean_absolute_return': 0.043752, 'max_adverse_excursion': -0.019951, 'max_favorable_excursion': 0.097919}, '60d': {'sample_size': 40, 'hit_rate': 0.975, 'avg_return': 0.104953, 'median_return': 0.113428, 'mean_absolute_return': 0.105994, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.156899}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.002103, 'median_return': -0.001658, 'mean_absolute_return': 0.014837, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.0207}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.000544, 'median_return': 0.007948, 'mean_absolute_return': 0.018436, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.027457}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.005622, 'median_return': -0.0004, 'mean_absolute_return': 0.019791, 'max_adverse_excursion': -0.055394, 'max_favorable_excursion': 0.032575}, '20d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.04999, 'median_return': 0.058396, 'mean_absolute_return': 0.051167, 'max_adverse_excursion': -0.00471, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.118284, 'median_return': 0.121826, 'mean_absolute_return': 0.118284, 'max_adverse_excursion': 0.084301, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.006485, 'median_return': 0.007316, 'mean_absolute_return': 0.01788, 'max_adverse_excursion': -0.050253, 'max_favorable_excursion': 0.044434}, '5d': {'sample_size': 72, 'hit_rate': 0.5972, 'avg_return': 0.011094, 'median_return': 0.013411, 'mean_absolute_return': 0.023874, 'max_adverse_excursion': -0.046715, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 72, 'hit_rate': 0.7639, 'avg_return': 0.02532, 'median_return': 0.021584, 'mean_absolute_return': 0.03793, 'max_adverse_excursion': -0.058014, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.8611, 'avg_return': 0.053099, 'median_return': 0.053054, 'mean_absolute_return': 0.059916, 'max_adverse_excursion': -0.065027, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 72, 'hit_rate': 0.9583, 'avg_return': 0.12763, 'median_return': 0.124452, 'mean_absolute_return': 0.129821, 'max_adverse_excursion': -0.053658, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.55}, '5d': {'sample_size': 80, 'hit_rate': 0.4875}, '10d': {'sample_size': 80, 'hit_rate': 0.575}, '20d': {'sample_size': 80, 'hit_rate': 0.6875}, '60d': {'sample_size': 80, 'hit_rate': 0.7125}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.025, 'both_hit': 25, 'both_miss': 15}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.125, 'both_hit': 24, 'both_miss': 16}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.65, 'primary_minus_secondary': -0.075, 'both_hit': 29, 'both_miss': 11}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.6875, 'secondary_hit_rate': 0.7125, 'primary_minus_secondary': -0.025, 'both_hit': 36, 'both_miss': 4}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.7125, 'secondary_hit_rate': 0.7125, 'primary_minus_secondary': 0.0, 'both_hit': 37, 'both_miss': 3}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.006787, 'median_return': 0.006042, 'mean_absolute_return': 0.018739, 'max_adverse_excursion': -0.035741, 'max_favorable_excursion': 0.041771}, '5d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.012836, 'median_return': 0.018358, 'mean_absolute_return': 0.025789, 'max_adverse_excursion': -0.046715, 'max_favorable_excursion': 0.062512}, '10d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.028416, 'median_return': 0.03223, 'mean_absolute_return': 0.044444, 'max_adverse_excursion': -0.058014, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 20, 'hit_rate': 0.9, 'avg_return': 0.046534, 'median_return': 0.049202, 'mean_absolute_return': 0.056741, 'max_adverse_excursion': -0.065027, 'max_favorable_excursion': 0.117235}, '60d': {'sample_size': 20, 'hit_rate': 0.9, 'avg_return': 0.103122, 'median_return': 0.114377, 'mean_absolute_return': 0.108928, 'max_adverse_excursion': -0.053658, 'max_favorable_excursion': 0.195631}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.6333, 'avg_return': 0.00524, 'median_return': 0.007316, 'mean_absolute_return': 0.017188, 'max_adverse_excursion': -0.050253, 'max_favorable_excursion': 0.044434}, '5d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.008962, 'median_return': 0.006609, 'mean_absolute_return': 0.02251, 'max_adverse_excursion': -0.033467, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 60, 'hit_rate': 0.7167, 'avg_return': 0.020163, 'median_return': 0.013069, 'mean_absolute_return': 0.03334, 'max_adverse_excursion': -0.055394, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 60, 'hit_rate': 0.85, 'avg_return': 0.054873, 'median_return': 0.056558, 'mean_absolute_return': 0.059807, 'max_adverse_excursion': -0.040083, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 60, 'hit_rate': 0.9833, 'avg_return': 0.134554, 'median_return': 0.124768, 'mean_absolute_return': 0.135247, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.6167`, avg `0.004505`, median `0.004815`, mae `0.01562`
- 5d: sample `60`, hit `0.55`, avg `0.006712`, median `0.008121`, mae `0.02068`
- 10d: sample `60`, hit `0.7`, avg `0.015299`, median `0.015974`, mae `0.030992`
- 20d: sample `60`, hit `0.8667`, avg `0.042452`, median `0.045022`, mae `0.048081`
- 60d: sample `60`, hit `0.95`, avg `0.104343`, median `0.113428`, mae `0.106972`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.00899`, median `0.013951`, mae `0.023445`
- 5d: sample `20`, hit `0.7`, avg `0.019587`, median `0.031883`, mae `0.031281`
- 10d: sample `20`, hit `0.8`, avg `0.043008`, median `0.038056`, mae `0.051489`
- 20d: sample `20`, hit `0.85`, avg `0.083797`, median `0.089282`, mae `0.091919`
- 60d: sample `20`, hit `1.0`, avg `0.193755`, median `0.21069`, mae `0.193755`

### breadth_confirmed_bounce_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.6167`, avg `0.004505`, median `0.004815`, mae `0.01562`
- 5d: sample `60`, hit `0.55`, avg `0.006712`, median `0.008121`, mae `0.02068`
- 10d: sample `60`, hit `0.7`, avg `0.015299`, median `0.015974`, mae `0.030992`
- 20d: sample `60`, hit `0.8667`, avg `0.042452`, median `0.045022`, mae `0.048081`
- 60d: sample `60`, hit `0.95`, avg `0.104343`, median `0.113428`, mae `0.106972`

### breadth_conflicted_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_confirmed_reversal_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.6`, avg `0.004884`, median `0.006042`, mae `0.017666`
- 5d: sample `40`, hit `0.55`, avg `0.009158`, median `0.009709`, mae `0.023056`
- 10d: sample `40`, hit `0.7`, avg `0.020961`, median `0.024105`, mae `0.037761`
- 20d: sample `40`, hit `0.85`, avg `0.047752`, median `0.058396`, mae `0.054754`
- 60d: sample `40`, hit `0.95`, avg `0.112513`, median `0.120937`, mae `0.115416`

### breadth_conflicted_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_breadth_support
- sample_size: `60`
- 3d: sample `60`, hit `0.6167`, avg `0.004505`, median `0.004815`, mae `0.01562`
- 5d: sample `60`, hit `0.55`, avg `0.006712`, median `0.008121`, mae `0.02068`
- 10d: sample `60`, hit `0.7`, avg `0.015299`, median `0.015974`, mae `0.030992`
- 20d: sample `60`, hit `0.8667`, avg `0.042452`, median `0.045022`, mae `0.048081`
- 60d: sample `60`, hit `0.95`, avg `0.104343`, median `0.113428`, mae `0.106972`

### bounce_without_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### trend_reversal_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.6`, avg `0.004884`, median `0.006042`, mae `0.017666`
- 5d: sample `40`, hit `0.55`, avg `0.009158`, median `0.009709`, mae `0.023056`
- 10d: sample `40`, hit `0.7`, avg `0.020961`, median `0.024105`, mae `0.037761`
- 20d: sample `40`, hit `0.85`, avg `0.047752`, median `0.058396`, mae `0.054754`
- 60d: sample `40`, hit `0.95`, avg `0.112513`, median `0.120937`, mae `0.115416`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.00899`, median `0.013951`, mae `0.023445`
- 5d: sample `20`, hit `0.7`, avg `0.019587`, median `0.031883`, mae `0.031281`
- 10d: sample `20`, hit `0.8`, avg `0.043008`, median `0.038056`, mae `0.051489`
- 20d: sample `20`, hit `0.85`, avg `0.083797`, median `0.089282`, mae `0.091919`
- 60d: sample `20`, hit `1.0`, avg `0.193755`, median `0.21069`, mae `0.193755`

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
- sample_size: `60`
- 3d: sample `60`, hit `0.6167`, avg `0.004505`, median `0.004815`, mae `0.01562`
- 5d: sample `60`, hit `0.55`, avg `0.006712`, median `0.008121`, mae `0.02068`
- 10d: sample `60`, hit `0.7`, avg `0.015299`, median `0.015974`, mae `0.030992`
- 20d: sample `60`, hit `0.8667`, avg `0.042452`, median `0.045022`, mae `0.048081`
- 60d: sample `60`, hit `0.95`, avg `0.104343`, median `0.113428`, mae `0.106972`

### surface_only_strength
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.00899`, median `0.013951`, mae `0.023445`
- 5d: sample `20`, hit `0.7`, avg `0.019587`, median `0.031883`, mae `0.031281`
- 10d: sample `20`, hit `0.8`, avg `0.043008`, median `0.038056`, mae `0.051489`
- 20d: sample `20`, hit `0.85`, avg `0.083797`, median `0.089282`, mae `0.091919`
- 60d: sample `20`, hit `1.0`, avg `0.193755`, median `0.21069`, mae `0.193755`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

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
