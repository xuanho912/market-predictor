# High Confidence Edge Report

Generated at: `2026-12-18T17:46:05.276525+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `288`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `288`, gate `stronger_evidence`
- 5d: completed `288`, gate `stronger_evidence`
- 10d: completed `288`, gate `stronger_evidence`
- 20d: completed `288`, gate `stronger_evidence`
- 60d: completed `288`, gate `stronger_evidence`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.325`, avg `-0.004197`, median `-0.004565`, mae `0.012204`
- 5d: sample `40`, hit `0.375`, avg `-0.006884`, median `-0.005548`, mae `0.017557`
- 10d: sample `40`, hit `0.475`, avg `-0.005857`, median `-0.004918`, mae `0.022352`
- 20d: sample `40`, hit `0.55`, avg `-0.004668`, median `0.007748`, mae `0.039726`
- 60d: sample `40`, hit `0.525`, avg `0.007157`, median `0.004409`, mae `0.070154`

### NO_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### RISK_WARNING
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.001358`, median `-0.001811`, mae `0.017994`
- 5d: sample `40`, hit `0.4`, avg `-0.005063`, median `-0.004438`, mae `0.024424`
- 10d: sample `40`, hit `0.45`, avg `0.001424`, median `-0.00174`, mae `0.029843`
- 20d: sample `40`, hit `0.575`, avg `0.013172`, median `0.022652`, mae `0.05315`
- 60d: sample `40`, hit `0.65`, avg `0.02471`, median `0.043431`, mae `0.090295`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.009856`, median `-0.010033`, mae `0.018205`
- 5d: sample `8`, hit `0.125`, avg `-0.010226`, median `-0.013034`, mae `0.020534`
- 10d: sample `8`, hit `0.25`, avg `6e-06`, median `-0.006017`, mae `0.020784`
- 20d: sample `8`, hit `0.75`, avg `0.030407`, median `0.037196`, mae `0.041776`
- 60d: sample `8`, hit `0.625`, avg `0.041916`, median `0.046132`, mae `0.070985`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.009856`, median `-0.010033`, mae `0.018205`
- 5d: sample `8`, hit `0.125`, avg `-0.010226`, median `-0.013034`, mae `0.020534`
- 10d: sample `8`, hit `0.25`, avg `6e-06`, median `-0.006017`, mae `0.020784`
- 20d: sample `8`, hit `0.75`, avg `0.030407`, median `0.037196`, mae `0.041776`
- 60d: sample `8`, hit `0.625`, avg `0.041916`, median `0.046132`, mae `0.070985`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.009856, 'median_return': -0.010033, 'mean_absolute_return': 0.018205, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.010226, 'median_return': -0.013034, 'mean_absolute_return': 0.020534, 'max_adverse_excursion': -0.031628, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': 6e-06, 'median_return': -0.006017, 'mean_absolute_return': 0.020784, 'max_adverse_excursion': -0.030486, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.030407, 'median_return': 0.037196, 'mean_absolute_return': 0.041776, 'max_adverse_excursion': -0.033249, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.041916, 'median_return': 0.046132, 'mean_absolute_return': 0.070985, 'max_adverse_excursion': -0.055789, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.3889, 'avg_return': -0.001991, 'median_return': -0.003594, 'mean_absolute_return': 0.014754, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 72, 'hit_rate': 0.4167, 'avg_return': -0.005501, 'median_return': -0.004858, 'mean_absolute_return': 0.021041, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.002464, 'median_return': -0.001703, 'mean_absolute_return': 0.026688, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 72, 'hit_rate': 0.5417, 'avg_return': 0.001346, 'median_return': 0.007748, 'mean_absolute_return': 0.046956, 'max_adverse_excursion': -0.127299, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.013046, 'median_return': 0.029973, 'mean_absolute_return': 0.081251, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.214651}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.55}, '5d': {'sample_size': 80, 'hit_rate': 0.5625}, '10d': {'sample_size': 80, 'hit_rate': 0.5125}, '20d': {'sample_size': 80, 'hit_rate': 0.3875}, '60d': {'sample_size': 80, 'hit_rate': 0.3875}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.1, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.125, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.225, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.225, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 80, 'non_close_call_sample_size': 0, 'close_call_metrics': {'sample_size': 80, 'by_horizon': {'3d': {'sample_size': 80, 'hit_rate': 0.375, 'avg_return': -0.002777, 'median_return': -0.003823, 'mean_absolute_return': 0.015099, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 80, 'hit_rate': 0.3875, 'avg_return': -0.005973, 'median_return': -0.004989, 'mean_absolute_return': 0.020991, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 80, 'hit_rate': 0.4625, 'avg_return': -0.002217, 'median_return': -0.003071, 'mean_absolute_return': 0.026098, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 80, 'hit_rate': 0.5625, 'avg_return': 0.004252, 'median_return': 0.011528, 'mean_absolute_return': 0.046438, 'max_adverse_excursion': -0.127299, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 80, 'hit_rate': 0.5875, 'avg_return': 0.015933, 'median_return': 0.029973, 'mean_absolute_return': 0.080224, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.214651}}}, 'non_close_call_metrics': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.35`, avg `-0.004159`, median `-0.003723`, mae `0.01051`
- 5d: sample `20`, hit `0.4`, avg `-0.00463`, median `-0.003585`, mae `0.019636`
- 10d: sample `20`, hit `0.45`, avg `-0.010506`, median `-0.00659`, mae `0.028748`
- 20d: sample `20`, hit `0.4`, avg `-0.021011`, median `-0.034016`, mae `0.051181`
- 60d: sample `20`, hit `0.45`, avg `-0.007164`, median `-0.041166`, mae `0.089035`

### breadth_conflicted_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.3833`, avg `-0.002317`, median `-0.004769`, mae `0.016629`
- 5d: sample `60`, hit `0.3833`, avg `-0.006421`, median `-0.006464`, mae `0.021442`
- 10d: sample `60`, hit `0.4667`, avg `0.000546`, median `-0.00174`, mae `0.025214`
- 20d: sample `60`, hit `0.6167`, avg `0.012672`, median `0.022652`, mae `0.044857`
- 60d: sample `60`, hit `0.6333`, avg `0.023633`, median `0.036637`, mae `0.077288`

### breadth_confirmed_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.35`, avg `-0.004159`, median `-0.003723`, mae `0.01051`
- 5d: sample `20`, hit `0.4`, avg `-0.00463`, median `-0.003585`, mae `0.019636`
- 10d: sample `20`, hit `0.45`, avg `-0.010506`, median `-0.00659`, mae `0.028748`
- 20d: sample `20`, hit `0.4`, avg `-0.021011`, median `-0.034016`, mae `0.051181`
- 60d: sample `20`, hit `0.45`, avg `-0.007164`, median `-0.041166`, mae `0.089035`

### breadth_conflicted_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.35`, avg `-0.004159`, median `-0.003723`, mae `0.01051`
- 5d: sample `20`, hit `0.4`, avg `-0.00463`, median `-0.003585`, mae `0.019636`
- 10d: sample `20`, hit `0.45`, avg `-0.010506`, median `-0.00659`, mae `0.028748`
- 20d: sample `20`, hit `0.4`, avg `-0.021011`, median `-0.034016`, mae `0.051181`
- 60d: sample `20`, hit `0.45`, avg `-0.007164`, median `-0.041166`, mae `0.089035`

### bounce_without_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `60`
- 3d: sample `60`, hit `0.3833`, avg `-0.002317`, median `-0.004769`, mae `0.016629`
- 5d: sample `60`, hit `0.3833`, avg `-0.006421`, median `-0.006464`, mae `0.021442`
- 10d: sample `60`, hit `0.4667`, avg `0.000546`, median `-0.00174`, mae `0.025214`
- 20d: sample `60`, hit `0.6167`, avg `0.012672`, median `0.022652`, mae `0.044857`
- 60d: sample `60`, hit `0.6333`, avg `0.023633`, median `0.036637`, mae `0.077288`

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
- 3d: sample `60`, hit `0.3833`, avg `-0.002317`, median `-0.004769`, mae `0.016629`
- 5d: sample `60`, hit `0.3833`, avg `-0.006421`, median `-0.006464`, mae `0.021442`
- 10d: sample `60`, hit `0.4667`, avg `0.000546`, median `-0.00174`, mae `0.025214`
- 20d: sample `60`, hit `0.6167`, avg `0.012672`, median `0.022652`, mae `0.044857`
- 60d: sample `60`, hit `0.6333`, avg `0.023633`, median `0.036637`, mae `0.077288`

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
- sample_size: `80`
- 3d: sample `80`, hit `0.375`, avg `-0.002777`, median `-0.003823`, mae `0.015099`
- 5d: sample `80`, hit `0.3875`, avg `-0.005973`, median `-0.004989`, mae `0.020991`
- 10d: sample `80`, hit `0.4625`, avg `-0.002217`, median `-0.003071`, mae `0.026098`
- 20d: sample `80`, hit `0.5625`, avg `0.004252`, median `0.011528`, mae `0.046438`
- 60d: sample `80`, hit `0.5875`, avg `0.015933`, median `0.029973`, mae `0.080224`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `20`
- 3d: sample `20`, hit `0.35`, avg `-0.004159`, median `-0.003723`, mae `0.01051`
- 5d: sample `20`, hit `0.4`, avg `-0.00463`, median `-0.003585`, mae `0.019636`
- 10d: sample `20`, hit `0.45`, avg `-0.010506`, median `-0.00659`, mae `0.028748`
- 20d: sample `20`, hit `0.4`, avg `-0.021011`, median `-0.034016`, mae `0.051181`
- 60d: sample `20`, hit `0.45`, avg `-0.007164`, median `-0.041166`, mae `0.089035`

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
