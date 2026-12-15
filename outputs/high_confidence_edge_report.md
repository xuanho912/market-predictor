# High Confidence Edge Report

Generated at: `2026-12-15T16:19:21.705607+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `276`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `276`, gate `stronger_evidence`
- 5d: completed `276`, gate `stronger_evidence`
- 10d: completed `276`, gate `stronger_evidence`
- 20d: completed `276`, gate `stronger_evidence`
- 60d: completed `276`, gate `stronger_evidence`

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
- 3d: sample `80`, hit `0.6`, avg `0.003639`, median `0.006074`, mae `0.018817`
- 5d: sample `80`, hit `0.55`, avg `0.006902`, median `0.004415`, mae `0.02468`
- 10d: sample `80`, hit `0.6`, avg `0.008254`, median `0.006881`, mae `0.033535`
- 20d: sample `80`, hit `0.675`, avg `0.018242`, median `0.016584`, mae `0.046383`
- 60d: sample `80`, hit `0.8875`, avg `0.069868`, median `0.068556`, mae `0.082548`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.625`, avg `0.000372`, median `0.01395`, mae `0.022926`
- 5d: sample `8`, hit `0.5`, avg `0.005729`, median `0.003018`, mae `0.017862`
- 10d: sample `8`, hit `0.5`, avg `0.015018`, median `0.011842`, mae `0.031303`
- 20d: sample `8`, hit `0.875`, avg `0.038824`, median `0.031569`, mae `0.046449`
- 60d: sample `8`, hit `1.0`, avg `0.093992`, median `0.093834`, mae `0.093992`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `-8.3e-05`, median `0.004243`, mae `0.016655`
- 5d: sample `8`, hit `0.375`, avg `0.00194`, median `-0.003328`, mae `0.009312`
- 10d: sample `8`, hit `0.25`, avg `-0.001561`, median `-0.00174`, mae `0.013466`
- 20d: sample `8`, hit `0.75`, avg `0.010663`, median `0.024811`, mae `0.019947`
- 60d: sample `8`, hit `1.0`, avg `0.068099`, median `0.072891`, mae `0.068099`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -8.3e-05, 'median_return': 0.004243, 'mean_absolute_return': 0.016655, 'max_adverse_excursion': -0.03272, 'max_favorable_excursion': 0.031732}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.00194, 'median_return': -0.003328, 'mean_absolute_return': 0.009312, 'max_adverse_excursion': -0.00855, 'max_favorable_excursion': 0.01819}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.001561, 'median_return': -0.00174, 'mean_absolute_return': 0.013466, 'max_adverse_excursion': -0.021975, 'max_favorable_excursion': 0.038296}, '20d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.010663, 'median_return': 0.024811, 'mean_absolute_return': 0.019947, 'max_adverse_excursion': -0.027614, 'max_favorable_excursion': 0.035918}, '60d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.068099, 'median_return': 0.072891, 'mean_absolute_return': 0.068099, 'max_adverse_excursion': 0.054522, 'max_favorable_excursion': 0.08517}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.6111, 'avg_return': 0.004053, 'median_return': 0.006898, 'mean_absolute_return': 0.019057, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.5694, 'avg_return': 0.007453, 'median_return': 0.004465, 'mean_absolute_return': 0.026388, 'max_adverse_excursion': -0.05312, 'max_favorable_excursion': 0.070736}, '10d': {'sample_size': 72, 'hit_rate': 0.6389, 'avg_return': 0.009344, 'median_return': 0.011001, 'mean_absolute_return': 0.035765, 'max_adverse_excursion': -0.125677, 'max_favorable_excursion': 0.08177}, '20d': {'sample_size': 72, 'hit_rate': 0.6667, 'avg_return': 0.019085, 'median_return': 0.016584, 'mean_absolute_return': 0.04932, 'max_adverse_excursion': -0.213836, 'max_favorable_excursion': 0.136825}, '60d': {'sample_size': 72, 'hit_rate': 0.875, 'avg_return': 0.070064, 'median_return': 0.068556, 'mean_absolute_return': 0.084154, 'max_adverse_excursion': -0.147091, 'max_favorable_excursion': 0.22272}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4}, '5d': {'sample_size': 80, 'hit_rate': 0.45}, '10d': {'sample_size': 80, 'hit_rate': 0.4}, '20d': {'sample_size': 80, 'hit_rate': 0.325}, '60d': {'sample_size': 80, 'hit_rate': 0.1125}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_minus_secondary': -0.2, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.1, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_minus_secondary': -0.2, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.325, 'secondary_hit_rate': 0.675, 'primary_minus_secondary': -0.35, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.1125, 'secondary_hit_rate': 0.8875, 'primary_minus_secondary': -0.775, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.005091, 'median_return': 0.006074, 'mean_absolute_return': 0.017042, 'max_adverse_excursion': -0.038862, 'max_favorable_excursion': 0.048093}, '5d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.009555, 'median_return': 0.012641, 'mean_absolute_return': 0.025349, 'max_adverse_excursion': -0.045822, 'max_favorable_excursion': 0.058275}, '10d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.015373, 'median_return': 0.0211, 'mean_absolute_return': 0.045093, 'max_adverse_excursion': -0.123398, 'max_favorable_excursion': 0.08177}, '20d': {'sample_size': 20, 'hit_rate': 0.8, 'avg_return': 0.044179, 'median_return': 0.031569, 'mean_absolute_return': 0.050177, 'max_adverse_excursion': -0.030498, 'max_favorable_excursion': 0.126033}, '60d': {'sample_size': 20, 'hit_rate': 0.95, 'avg_return': 0.087802, 'median_return': 0.068384, 'mean_absolute_return': 0.089492, 'max_adverse_excursion': -0.0169, 'max_favorable_excursion': 0.22272}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5833, 'avg_return': 0.003155, 'median_return': 0.006898, 'mean_absolute_return': 0.019409, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': 0.006017, 'median_return': 0.004366, 'mean_absolute_return': 0.024457, 'max_adverse_excursion': -0.05312, 'max_favorable_excursion': 0.070736}, '10d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.005881, 'median_return': 0.006053, 'mean_absolute_return': 0.029683, 'max_adverse_excursion': -0.125677, 'max_favorable_excursion': 0.066653}, '20d': {'sample_size': 60, 'hit_rate': 0.6333, 'avg_return': 0.009597, 'median_return': 0.008871, 'mean_absolute_return': 0.045118, 'max_adverse_excursion': -0.213836, 'max_favorable_excursion': 0.136825}, '60d': {'sample_size': 60, 'hit_rate': 0.8667, 'avg_return': 0.063889, 'median_return': 0.072365, 'mean_absolute_return': 0.080233, 'max_adverse_excursion': -0.147091, 'max_favorable_excursion': 0.18038}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.5833`, avg `0.003155`, median `0.006898`, mae `0.019409`
- 5d: sample `60`, hit `0.5333`, avg `0.006017`, median `0.004366`, mae `0.024457`
- 10d: sample `60`, hit `0.5667`, avg `0.005881`, median `0.006053`, mae `0.029683`
- 20d: sample `60`, hit `0.6333`, avg `0.009597`, median `0.008871`, mae `0.045118`
- 60d: sample `60`, hit `0.8667`, avg `0.063889`, median `0.072365`, mae `0.080233`

### breadth_confirmed_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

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
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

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
- 3d: sample `60`, hit `0.5833`, avg `0.003155`, median `0.006898`, mae `0.019409`
- 5d: sample `60`, hit `0.5333`, avg `0.006017`, median `0.004366`, mae `0.024457`
- 10d: sample `60`, hit `0.5667`, avg `0.005881`, median `0.006053`, mae `0.029683`
- 20d: sample `60`, hit `0.6333`, avg `0.009597`, median `0.008871`, mae `0.045118`
- 60d: sample `60`, hit `0.8667`, avg `0.063889`, median `0.072365`, mae `0.080233`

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
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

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
