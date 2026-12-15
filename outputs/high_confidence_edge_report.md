# High Confidence Edge Report

Generated at: `2026-12-15T10:07:03.055228+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `272`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `272`, gate `stronger_evidence`
- 5d: completed `272`, gate `stronger_evidence`
- 10d: completed `272`, gate `stronger_evidence`
- 20d: completed `272`, gate `stronger_evidence`
- 60d: completed `272`, gate `stronger_evidence`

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
- 3d: sample `80`, hit `0.55`, avg `0.001658`, median `0.004243`, mae `0.019309`
- 5d: sample `80`, hit `0.5375`, avg `0.006071`, median `0.003435`, mae `0.023604`
- 10d: sample `80`, hit `0.625`, avg `0.010273`, median `0.006881`, mae `0.030742`
- 20d: sample `80`, hit `0.6875`, avg `0.022718`, median `0.015594`, mae `0.038929`
- 60d: sample `80`, hit `0.9625`, avg `0.077558`, median `0.073126`, mae `0.081529`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.000564`, median `0.006074`, mae `0.016372`
- 5d: sample `8`, hit `0.5`, avg `0.000895`, median `0.003018`, mae `0.023538`
- 10d: sample `8`, hit `0.625`, avg `0.020074`, median `0.011842`, mae `0.029002`
- 20d: sample `8`, hit `0.875`, avg `0.04104`, median `0.01614`, mae `0.042052`
- 60d: sample `8`, hit `1.0`, avg `0.092126`, median `0.068384`, mae `0.092126`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.003033`, median `-0.000756`, mae `0.01473`
- 5d: sample `8`, hit `0.25`, avg `-0.007713`, median `-0.006048`, mae `0.014418`
- 10d: sample `8`, hit `0.375`, avg `0.001184`, median `-0.001663`, mae `0.011797`
- 20d: sample `8`, hit `0.625`, avg `0.00571`, median `0.007017`, mae `0.01647`
- 60d: sample `8`, hit `1.0`, avg `0.068166`, median `0.072891`, mae `0.068166`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.003033, 'median_return': -0.000756, 'mean_absolute_return': 0.01473, 'max_adverse_excursion': -0.03272, 'max_favorable_excursion': 0.031732}, '5d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.007713, 'median_return': -0.006048, 'mean_absolute_return': 0.014418, 'max_adverse_excursion': -0.032974, 'max_favorable_excursion': 0.01371}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.001184, 'median_return': -0.001663, 'mean_absolute_return': 0.011797, 'max_adverse_excursion': -0.021975, 'max_favorable_excursion': 0.038296}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.00571, 'median_return': 0.007017, 'mean_absolute_return': 0.01647, 'max_adverse_excursion': -0.027614, 'max_favorable_excursion': 0.028264}, '60d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.068166, 'median_return': 0.072891, 'mean_absolute_return': 0.068166, 'max_adverse_excursion': 0.054522, 'max_favorable_excursion': 0.074922}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5694, 'avg_return': 0.002179, 'median_return': 0.005726, 'mean_absolute_return': 0.019818, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.5694, 'avg_return': 0.007603, 'median_return': 0.005046, 'mean_absolute_return': 0.024624, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.070736}, '10d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.011283, 'median_return': 0.011001, 'mean_absolute_return': 0.032847, 'max_adverse_excursion': -0.123398, 'max_favorable_excursion': 0.08177}, '20d': {'sample_size': 72, 'hit_rate': 0.6944, 'avg_return': 0.024608, 'median_return': 0.015767, 'mean_absolute_return': 0.041425, 'max_adverse_excursion': -0.098675, 'max_favorable_excursion': 0.126033}, '60d': {'sample_size': 72, 'hit_rate': 0.9583, 'avg_return': 0.078601, 'median_return': 0.082244, 'mean_absolute_return': 0.083014, 'max_adverse_excursion': -0.087865, 'max_favorable_excursion': 0.22272}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.45}, '5d': {'sample_size': 80, 'hit_rate': 0.4625}, '10d': {'sample_size': 80, 'hit_rate': 0.375}, '20d': {'sample_size': 80, 'hit_rate': 0.3125}, '60d': {'sample_size': 80, 'hit_rate': 0.0375}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.1, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.075, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.375, 'secondary_hit_rate': 0.625, 'primary_minus_secondary': -0.25, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.3125, 'secondary_hit_rate': 0.6875, 'primary_minus_secondary': -0.375, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.0375, 'secondary_hit_rate': 0.9625, 'primary_minus_secondary': -0.925, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.000426, 'median_return': 0.005555, 'mean_absolute_return': 0.018652, 'max_adverse_excursion': -0.038862, 'max_favorable_excursion': 0.048093}, '5d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.004753, 'median_return': 0.004484, 'mean_absolute_return': 0.023508, 'max_adverse_excursion': -0.045822, 'max_favorable_excursion': 0.047281}, '10d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.011611, 'median_return': 0.011842, 'mean_absolute_return': 0.040319, 'max_adverse_excursion': -0.123398, 'max_favorable_excursion': 0.08177}, '20d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.037135, 'median_return': 0.015767, 'mean_absolute_return': 0.045344, 'max_adverse_excursion': -0.030498, 'max_favorable_excursion': 0.126033}, '60d': {'sample_size': 20, 'hit_rate': 1.0, 'avg_return': 0.076471, 'median_return': 0.063805, 'mean_absolute_return': 0.076471, 'max_adverse_excursion': 0.005381, 'max_favorable_excursion': 0.22272}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.002068, 'median_return': 0.004243, 'mean_absolute_return': 0.019528, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': 0.00651, 'median_return': 0.003435, 'mean_absolute_return': 0.023636, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.070736}, '10d': {'sample_size': 60, 'hit_rate': 0.6, 'avg_return': 0.009827, 'median_return': 0.006183, 'mean_absolute_return': 0.027549, 'max_adverse_excursion': -0.066214, 'max_favorable_excursion': 0.069699}, '20d': {'sample_size': 60, 'hit_rate': 0.6833, 'avg_return': 0.017913, 'median_return': 0.01402, 'mean_absolute_return': 0.036791, 'max_adverse_excursion': -0.098675, 'max_favorable_excursion': 0.08888}, '60d': {'sample_size': 60, 'hit_rate': 0.95, 'avg_return': 0.07792, 'median_return': 0.07573, 'mean_absolute_return': 0.083215, 'max_adverse_excursion': -0.087865, 'max_favorable_excursion': 0.168962}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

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
- 3d: sample `60`, hit `0.5667`, avg `0.002068`, median `0.004243`, mae `0.019528`
- 5d: sample `60`, hit `0.5333`, avg `0.00651`, median `0.003435`, mae `0.023636`
- 10d: sample `60`, hit `0.6`, avg `0.009827`, median `0.006183`, mae `0.027549`
- 20d: sample `60`, hit `0.6833`, avg `0.017913`, median `0.01402`, mae `0.036791`
- 60d: sample `60`, hit `0.95`, avg `0.07792`, median `0.07573`, mae `0.083215`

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
- 3d: sample `60`, hit `0.5667`, avg `0.002068`, median `0.004243`, mae `0.019528`
- 5d: sample `60`, hit `0.5333`, avg `0.00651`, median `0.003435`, mae `0.023636`
- 10d: sample `60`, hit `0.6`, avg `0.009827`, median `0.006183`, mae `0.027549`
- 20d: sample `60`, hit `0.6833`, avg `0.017913`, median `0.01402`, mae `0.036791`
- 60d: sample `60`, hit `0.95`, avg `0.07792`, median `0.07573`, mae `0.083215`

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
- sample_size: `80`
- 3d: sample `80`, hit `0.55`, avg `0.001658`, median `0.004243`, mae `0.019309`
- 5d: sample `80`, hit `0.5375`, avg `0.006071`, median `0.003435`, mae `0.023604`
- 10d: sample `80`, hit `0.625`, avg `0.010273`, median `0.006881`, mae `0.030742`
- 20d: sample `80`, hit `0.6875`, avg `0.022718`, median `0.015594`, mae `0.038929`
- 60d: sample `80`, hit `0.9625`, avg `0.077558`, median `0.073126`, mae `0.081529`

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
- sample_size: `80`
- 3d: sample `80`, hit `0.55`, avg `0.001658`, median `0.004243`, mae `0.019309`
- 5d: sample `80`, hit `0.5375`, avg `0.006071`, median `0.003435`, mae `0.023604`
- 10d: sample `80`, hit `0.625`, avg `0.010273`, median `0.006881`, mae `0.030742`
- 20d: sample `80`, hit `0.6875`, avg `0.022718`, median `0.015594`, mae `0.038929`
- 60d: sample `80`, hit `0.9625`, avg `0.077558`, median `0.073126`, mae `0.081529`

- This report is not proof of alpha; it is a proxy check until forward-only samples mature.
- If strong/high-confirmation buckets do not beat weak/no-edge buckets, model confidence must remain capped.
- Forward completed samples are required before STRONG_EDGE or high-confidence buckets can be treated as validated.
- Breadth buckets remain not_enough_forward_samples until enough forward-only observations complete.
- Flow buckets are proxy-only until true fund-flow / positioning feeds are connected and forward validation matures.
