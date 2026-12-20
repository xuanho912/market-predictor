# High Confidence Edge Report

Generated at: `2026-12-20T17:22:56.552670+00:00`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.275`, avg `-0.005772`, median `-0.008674`, mae `0.01447`
- 5d: sample `40`, hit `0.325`, avg `-0.009305`, median `-0.012956`, mae `0.018226`
- 10d: sample `40`, hit `0.45`, avg `-0.000246`, median `-0.004918`, mae `0.018121`
- 20d: sample `40`, hit `0.65`, avg `0.011459`, median `0.01927`, mae `0.028976`
- 60d: sample `40`, hit `0.55`, avg `0.014771`, median `0.023755`, mae `0.062741`

### WEAK_EDGE
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `0.001445`, median `0.002018`, mae `0.016068`
- 5d: sample `40`, hit `0.5`, avg `-0.001194`, median `0.002323`, mae `0.02372`
- 10d: sample `40`, hit `0.5`, avg `-0.002592`, median `0.001251`, mae `0.033865`
- 20d: sample `40`, hit `0.475`, avg `-0.001919`, median `-0.000786`, mae `0.061696`
- 60d: sample `40`, hit `0.575`, avg `0.01165`, median `0.036637`, mae `0.097953`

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
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.275, 'avg_return': -0.005772, 'median_return': -0.008674, 'mean_absolute_return': 0.01447, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.325, 'avg_return': -0.009305, 'median_return': -0.012956, 'mean_absolute_return': 0.018226, 'max_adverse_excursion': -0.042713, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.000246, 'median_return': -0.004918, 'mean_absolute_return': 0.018121, 'max_adverse_excursion': -0.049389, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.65, 'avg_return': 0.011459, 'median_return': 0.01927, 'mean_absolute_return': 0.028976, 'max_adverse_excursion': -0.092026, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.014771, 'median_return': 0.023755, 'mean_absolute_return': 0.062741, 'max_adverse_excursion': -0.158935, 'max_favorable_excursion': 0.144029}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.009856, 'median_return': -0.010033, 'mean_absolute_return': 0.018205, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.010226, 'median_return': -0.013034, 'mean_absolute_return': 0.020534, 'max_adverse_excursion': -0.031628, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': 6e-06, 'median_return': -0.006017, 'mean_absolute_return': 0.020784, 'max_adverse_excursion': -0.030486, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.030407, 'median_return': 0.037196, 'mean_absolute_return': 0.041776, 'max_adverse_excursion': -0.033249, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.041916, 'median_return': 0.046132, 'mean_absolute_return': 0.070985, 'max_adverse_excursion': -0.055789, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4167, 'avg_return': -0.001309, 'median_return': -0.003428, 'mean_absolute_return': 0.014943, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': -0.004697, 'median_return': -0.003948, 'mean_absolute_return': 0.021022, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': -0.001577, 'median_return': 0.000197, 'mean_absolute_return': 0.026572, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 72, 'hit_rate': 0.5417, 'avg_return': 0.001921, 'median_return': 0.007017, 'mean_absolute_return': 0.045732, 'max_adverse_excursion': -0.127299, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5556, 'avg_return': 0.010021, 'median_return': 0.028986, 'mean_absolute_return': 0.081387, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.214651}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4}, '5d': {'sample_size': 80, 'hit_rate': 0.4125}, '10d': {'sample_size': 80, 'hit_rate': 0.475}, '20d': {'sample_size': 80, 'hit_rate': 0.5625}, '60d': {'sample_size': 80, 'hit_rate': 0.5625}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_minus_secondary': -0.2, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.5875, 'primary_minus_secondary': -0.175, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': -0.05, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.125, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.125, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': 0.001445, 'median_return': 0.002018, 'mean_absolute_return': 0.016068, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': -0.001194, 'median_return': 0.002323, 'mean_absolute_return': 0.02372, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': -0.002592, 'median_return': 0.001251, 'mean_absolute_return': 0.033865, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': -0.001919, 'median_return': -0.000786, 'mean_absolute_return': 0.061696, 'max_adverse_excursion': -0.127299, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.01165, 'median_return': 0.036637, 'mean_absolute_return': 0.097953, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.214651}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.275, 'avg_return': -0.005772, 'median_return': -0.008674, 'mean_absolute_return': 0.01447, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.325, 'avg_return': -0.009305, 'median_return': -0.012956, 'mean_absolute_return': 0.018226, 'max_adverse_excursion': -0.042713, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.000246, 'median_return': -0.004918, 'mean_absolute_return': 0.018121, 'max_adverse_excursion': -0.049389, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.65, 'avg_return': 0.011459, 'median_return': 0.01927, 'mean_absolute_return': 0.028976, 'max_adverse_excursion': -0.092026, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.014771, 'median_return': 0.023755, 'mean_absolute_return': 0.062741, 'max_adverse_excursion': -0.158935, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.275`, avg `-0.005772`, median `-0.008674`, mae `0.01447`
- 5d: sample `40`, hit `0.325`, avg `-0.009305`, median `-0.012956`, mae `0.018226`
- 10d: sample `40`, hit `0.45`, avg `-0.000246`, median `-0.004918`, mae `0.018121`
- 20d: sample `40`, hit `0.65`, avg `0.011459`, median `0.01927`, mae `0.028976`
- 60d: sample `40`, hit `0.55`, avg `0.014771`, median `0.023755`, mae `0.062741`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.006921`, median `0.010982`, mae `0.021753`
- 5d: sample `20`, hit `0.6`, avg `0.002937`, median `0.008036`, mae `0.027108`
- 10d: sample `20`, hit `0.6`, avg `0.005779`, median `0.012111`, mae `0.03867`
- 20d: sample `20`, hit `0.55`, avg `0.017349`, median `0.028955`, mae `0.072036`
- 60d: sample `20`, hit `0.7`, avg `0.026403`, median `0.050752`, mae `0.110931`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.275`, avg `-0.005772`, median `-0.008674`, mae `0.01447`
- 5d: sample `40`, hit `0.325`, avg `-0.009305`, median `-0.012956`, mae `0.018226`
- 10d: sample `40`, hit `0.45`, avg `-0.000246`, median `-0.004918`, mae `0.018121`
- 20d: sample `40`, hit `0.65`, avg `0.011459`, median `0.01927`, mae `0.028976`
- 60d: sample `40`, hit `0.55`, avg `0.014771`, median `0.023755`, mae `0.062741`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.006921`, median `0.010982`, mae `0.021753`
- 5d: sample `20`, hit `0.6`, avg `0.002937`, median `0.008036`, mae `0.027108`
- 10d: sample `20`, hit `0.6`, avg `0.005779`, median `0.012111`, mae `0.03867`
- 20d: sample `20`, hit `0.55`, avg `0.017349`, median `0.028955`, mae `0.072036`
- 60d: sample `20`, hit `0.7`, avg `0.026403`, median `0.050752`, mae `0.110931`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.275`, avg `-0.005772`, median `-0.008674`, mae `0.01447`
- 5d: sample `40`, hit `0.325`, avg `-0.009305`, median `-0.012956`, mae `0.018226`
- 10d: sample `40`, hit `0.45`, avg `-0.000246`, median `-0.004918`, mae `0.018121`
- 20d: sample `40`, hit `0.65`, avg `0.011459`, median `0.01927`, mae `0.028976`
- 60d: sample `40`, hit `0.55`, avg `0.014771`, median `0.023755`, mae `0.062741`

### bounce_without_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `0.001445`, median `0.002018`, mae `0.016068`
- 5d: sample `40`, hit `0.5`, avg `-0.001194`, median `0.002323`, mae `0.02372`
- 10d: sample `40`, hit `0.5`, avg `-0.002592`, median `0.001251`, mae `0.033865`
- 20d: sample `40`, hit `0.475`, avg `-0.001919`, median `-0.000786`, mae `0.061696`
- 60d: sample `40`, hit `0.575`, avg `0.01165`, median `0.036637`, mae `0.097953`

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
- 3d: sample `60`, hit `0.4167`, avg `-0.001541`, median `-0.003594`, mae `0.016897`
- 5d: sample `60`, hit `0.4167`, avg `-0.005224`, median `-0.004989`, mae `0.021187`
- 10d: sample `60`, hit `0.5`, avg `0.001762`, median `0.000197`, mae `0.024971`
- 20d: sample `60`, hit `0.6167`, avg `0.013422`, median `0.01927`, mae `0.04333`
- 60d: sample `60`, hit `0.6`, avg `0.018648`, median `0.029831`, mae `0.078804`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `60`
- 3d: sample `60`, hit `0.4167`, avg `-0.001541`, median `-0.003594`, mae `0.016897`
- 5d: sample `60`, hit `0.4167`, avg `-0.005224`, median `-0.004989`, mae `0.021187`
- 10d: sample `60`, hit `0.5`, avg `0.001762`, median `0.000197`, mae `0.024971`
- 20d: sample `60`, hit `0.6167`, avg `0.013422`, median `0.01927`, mae `0.04333`
- 60d: sample `60`, hit `0.6`, avg `0.018648`, median `0.029831`, mae `0.078804`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.4`, avg `-0.002164`, median `-0.003723`, mae `0.015269`
- 5d: sample `80`, hit `0.4125`, avg `-0.005249`, median `-0.004858`, mae `0.020973`
- 10d: sample `80`, hit `0.475`, avg `-0.001419`, median `-0.003071`, mae `0.025993`
- 20d: sample `80`, hit `0.5625`, avg `0.00477`, median `0.008871`, mae `0.045336`
- 60d: sample `80`, hit `0.5625`, avg `0.013211`, median `0.029164`, mae `0.080347`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.4`, avg `-0.002164`, median `-0.003723`, mae `0.015269`
- 5d: sample `80`, hit `0.4125`, avg `-0.005249`, median `-0.004858`, mae `0.020973`
- 10d: sample `80`, hit `0.475`, avg `-0.001419`, median `-0.003071`, mae `0.025993`
- 20d: sample `80`, hit `0.5625`, avg `0.00477`, median `0.008871`, mae `0.045336`
- 60d: sample `80`, hit `0.5625`, avg `0.013211`, median `0.029164`, mae `0.080347`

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
