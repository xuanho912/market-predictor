# High Confidence Edge Report

Generated at: `2026-12-15T15:41:34.099087+00:00`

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
- 3d: sample `80`, hit `0.6125`, avg `0.004212`, median `0.006074`, mae `0.018929`
- 5d: sample `80`, hit `0.525`, avg `0.007052`, median `0.004415`, mae `0.025249`
- 10d: sample `80`, hit `0.6125`, avg `0.012371`, median `0.009326`, mae `0.031688`
- 20d: sample `80`, hit `0.7125`, avg `0.025118`, median `0.024811`, mae `0.04142`
- 60d: sample `80`, hit `0.925`, avg `0.07648`, median `0.072889`, mae `0.082521`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.001632`, median `0.013761`, mae `0.017226`
- 5d: sample `8`, hit `0.5`, avg `0.002447`, median `0.012471`, mae `0.021141`
- 10d: sample `8`, hit `0.625`, avg `0.016304`, median `0.0211`, mae `0.029735`
- 20d: sample `8`, hit `0.875`, avg `0.038295`, median `0.031569`, mae `0.04592`
- 60d: sample `8`, hit `1.0`, avg `0.089993`, median `0.087522`, mae `0.089993`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.003117`, median `-0.000756`, mae `0.014813`
- 5d: sample `8`, hit `0.25`, avg `-0.004119`, median `-0.004216`, mae `0.010823`
- 10d: sample `8`, hit `0.25`, avg `-0.000633`, median `-0.00174`, mae `0.012539`
- 20d: sample `8`, hit `0.625`, avg `0.005435`, median `0.004818`, mae `0.016196`
- 60d: sample `8`, hit `1.0`, avg `0.066593`, median `0.072891`, mae `0.066593`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.003117, 'median_return': -0.000756, 'mean_absolute_return': 0.014813, 'max_adverse_excursion': -0.03272, 'max_favorable_excursion': 0.031732}, '5d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.004119, 'median_return': -0.004216, 'mean_absolute_return': 0.010823, 'max_adverse_excursion': -0.03028, 'max_favorable_excursion': 0.01371}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.000633, 'median_return': -0.00174, 'mean_absolute_return': 0.012539, 'max_adverse_excursion': -0.021975, 'max_favorable_excursion': 0.038296}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.005435, 'median_return': 0.004818, 'mean_absolute_return': 0.016196, 'max_adverse_excursion': -0.027614, 'max_favorable_excursion': 0.028264}, '60d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.066593, 'median_return': 0.072891, 'mean_absolute_return': 0.066593, 'max_adverse_excursion': 0.054522, 'max_favorable_excursion': 0.074922}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.6389, 'avg_return': 0.005027, 'median_return': 0.007137, 'mean_absolute_return': 0.019387, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.5556, 'avg_return': 0.008293, 'median_return': 0.005046, 'mean_absolute_return': 0.026851, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.013816, 'median_return': 0.011727, 'mean_absolute_return': 0.033816, 'max_adverse_excursion': -0.123398, 'max_favorable_excursion': 0.107737}, '20d': {'sample_size': 72, 'hit_rate': 0.7222, 'avg_return': 0.027306, 'median_return': 0.025074, 'mean_absolute_return': 0.044223, 'max_adverse_excursion': -0.098675, 'max_favorable_excursion': 0.136825}, '60d': {'sample_size': 72, 'hit_rate': 0.9167, 'avg_return': 0.077579, 'median_return': 0.072889, 'mean_absolute_return': 0.084291, 'max_adverse_excursion': -0.087865, 'max_favorable_excursion': 0.22272}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.3875}, '5d': {'sample_size': 80, 'hit_rate': 0.475}, '10d': {'sample_size': 80, 'hit_rate': 0.375}, '20d': {'sample_size': 80, 'hit_rate': 0.2875}, '60d': {'sample_size': 80, 'hit_rate': 0.075}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.225, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': -0.05, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.375, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.2375, 'both_hit': 0, 'both_miss': 1}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.2875, 'secondary_hit_rate': 0.7125, 'primary_minus_secondary': -0.425, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.075, 'secondary_hit_rate': 0.925, 'primary_minus_secondary': -0.85, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.003402, 'median_return': 0.005726, 'mean_absolute_return': 0.01598, 'max_adverse_excursion': -0.038862, 'max_favorable_excursion': 0.048093}, '5d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.006076, 'median_return': 0.012471, 'mean_absolute_return': 0.025709, 'max_adverse_excursion': -0.045822, 'max_favorable_excursion': 0.058275}, '10d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.014354, 'median_return': 0.0211, 'mean_absolute_return': 0.045798, 'max_adverse_excursion': -0.123398, 'max_favorable_excursion': 0.08177}, '20d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.043197, 'median_return': 0.031569, 'mean_absolute_return': 0.0496, 'max_adverse_excursion': -0.030498, 'max_favorable_excursion': 0.126033}, '60d': {'sample_size': 20, 'hit_rate': 0.95, 'avg_return': 0.090228, 'median_return': 0.068384, 'mean_absolute_return': 0.091918, 'max_adverse_excursion': -0.0169, 'max_favorable_excursion': 0.22272}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.6167, 'avg_return': 0.004482, 'median_return': 0.007137, 'mean_absolute_return': 0.019912, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': 0.007378, 'median_return': 0.004415, 'mean_absolute_return': 0.025095, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 60, 'hit_rate': 0.6, 'avg_return': 0.01171, 'median_return': 0.006881, 'mean_absolute_return': 0.026985, 'max_adverse_excursion': -0.053431, 'max_favorable_excursion': 0.107737}, '20d': {'sample_size': 60, 'hit_rate': 0.7, 'avg_return': 0.019092, 'median_return': 0.024811, 'mean_absolute_return': 0.038694, 'max_adverse_excursion': -0.098675, 'max_favorable_excursion': 0.136825}, '60d': {'sample_size': 60, 'hit_rate': 0.9167, 'avg_return': 0.071898, 'median_return': 0.072891, 'mean_absolute_return': 0.079389, 'max_adverse_excursion': -0.087865, 'max_favorable_excursion': 0.18038}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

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
- 3d: sample `60`, hit `0.6167`, avg `0.004482`, median `0.007137`, mae `0.019912`
- 5d: sample `60`, hit `0.5167`, avg `0.007378`, median `0.004415`, mae `0.025095`
- 10d: sample `60`, hit `0.6`, avg `0.01171`, median `0.006881`, mae `0.026985`
- 20d: sample `60`, hit `0.7`, avg `0.019092`, median `0.024811`, mae `0.038694`
- 60d: sample `60`, hit `0.9167`, avg `0.071898`, median `0.072891`, mae `0.079389`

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
- 3d: sample `60`, hit `0.6167`, avg `0.004482`, median `0.007137`, mae `0.019912`
- 5d: sample `60`, hit `0.5167`, avg `0.007378`, median `0.004415`, mae `0.025095`
- 10d: sample `60`, hit `0.6`, avg `0.01171`, median `0.006881`, mae `0.026985`
- 20d: sample `60`, hit `0.7`, avg `0.019092`, median `0.024811`, mae `0.038694`
- 60d: sample `60`, hit `0.9167`, avg `0.071898`, median `0.072891`, mae `0.079389`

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
