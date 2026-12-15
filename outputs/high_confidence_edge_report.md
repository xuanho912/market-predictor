# High Confidence Edge Report

Generated at: `2026-12-15T23:51:32.211643+00:00`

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
- 3d: sample `80`, hit `0.575`, avg `0.003843`, median `0.006074`, mae `0.018845`
- 5d: sample `80`, hit `0.575`, avg `0.008587`, median `0.005046`, mae `0.023959`
- 10d: sample `80`, hit `0.6125`, avg `0.009694`, median `0.009326`, mae `0.034835`
- 20d: sample `80`, hit `0.7`, avg `0.021659`, median `0.022824`, mae `0.04978`
- 60d: sample `80`, hit `0.925`, avg `0.078926`, median `0.073126`, mae `0.086929`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.75`, avg `0.006763`, median `0.01395`, mae `0.017923`
- 5d: sample `8`, hit `0.375`, avg `-0.002016`, median `-0.004838`, mae `0.024853`
- 10d: sample `8`, hit `0.375`, avg `-0.014043`, median `-0.007061`, mae `0.057404`
- 20d: sample `8`, hit `0.625`, avg `0.034146`, median `0.031569`, mae `0.046964`
- 60d: sample `8`, hit `1.0`, avg `0.097609`, median `0.093834`, mae `0.097609`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `-0.002614`, median `0.004243`, mae `0.019185`
- 5d: sample `8`, hit `0.375`, avg `-0.003673`, median `-0.003328`, mae `0.014925`
- 10d: sample `8`, hit `0.375`, avg `-4.5e-05`, median `-0.001663`, mae `0.012422`
- 20d: sample `8`, hit `0.75`, avg `0.011161`, median `0.024811`, mae `0.020445`
- 60d: sample `8`, hit `0.875`, avg `0.049578`, median `0.072891`, mae `0.071544`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.002614, 'median_return': 0.004243, 'mean_absolute_return': 0.019185, 'max_adverse_excursion': -0.03272, 'max_favorable_excursion': 0.031732}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.003673, 'median_return': -0.003328, 'mean_absolute_return': 0.014925, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.01819}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -4.5e-05, 'median_return': -0.001663, 'mean_absolute_return': 0.012422, 'max_adverse_excursion': -0.021975, 'max_favorable_excursion': 0.038296}, '20d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.011161, 'median_return': 0.024811, 'mean_absolute_return': 0.020445, 'max_adverse_excursion': -0.027614, 'max_favorable_excursion': 0.035918}, '60d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.049578, 'median_return': 0.072891, 'mean_absolute_return': 0.071544, 'max_adverse_excursion': -0.087865, 'max_favorable_excursion': 0.08517}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.004561, 'median_return': 0.006098, 'mean_absolute_return': 0.018807, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.5972, 'avg_return': 0.009949, 'median_return': 0.00633, 'mean_absolute_return': 0.024962, 'max_adverse_excursion': -0.045822, 'max_favorable_excursion': 0.070736}, '10d': {'sample_size': 72, 'hit_rate': 0.6389, 'avg_return': 0.010776, 'median_return': 0.011842, 'mean_absolute_return': 0.037325, 'max_adverse_excursion': -0.125677, 'max_favorable_excursion': 0.08177}, '20d': {'sample_size': 72, 'hit_rate': 0.6944, 'avg_return': 0.022826, 'median_return': 0.022824, 'mean_absolute_return': 0.053039, 'max_adverse_excursion': -0.213836, 'max_favorable_excursion': 0.136825}, '60d': {'sample_size': 72, 'hit_rate': 0.9306, 'avg_return': 0.082187, 'median_return': 0.075552, 'mean_absolute_return': 0.088639, 'max_adverse_excursion': -0.091644, 'max_favorable_excursion': 0.22272}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.425}, '5d': {'sample_size': 80, 'hit_rate': 0.425}, '10d': {'sample_size': 80, 'hit_rate': 0.3875}, '20d': {'sample_size': 80, 'hit_rate': 0.3}, '60d': {'sample_size': 80, 'hit_rate': 0.075}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.225, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.3, 'secondary_hit_rate': 0.7, 'primary_minus_secondary': -0.4, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.075, 'secondary_hit_rate': 0.925, 'primary_minus_secondary': -0.85, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.006989, 'median_return': 0.013761, 'mean_absolute_return': 0.019338, 'max_adverse_excursion': -0.038862, 'max_favorable_excursion': 0.048093}, '5d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.009367, 'median_return': 0.016693, 'mean_absolute_return': 0.024883, 'max_adverse_excursion': -0.045822, 'max_favorable_excursion': 0.047281}, '10d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.017458, 'median_return': 0.045742, 'mean_absolute_return': 0.047178, 'max_adverse_excursion': -0.123398, 'max_favorable_excursion': 0.08177}, '20d': {'sample_size': 20, 'hit_rate': 0.85, 'avg_return': 0.055549, 'median_return': 0.08386, 'mean_absolute_return': 0.060677, 'max_adverse_excursion': -0.030498, 'max_favorable_excursion': 0.126033}, '60d': {'sample_size': 20, 'hit_rate': 1.0, 'avg_return': 0.099491, 'median_return': 0.093834, 'mean_absolute_return': 0.099491, 'max_adverse_excursion': 0.011393, 'max_favorable_excursion': 0.22272}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.002795, 'median_return': 0.004243, 'mean_absolute_return': 0.01868, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.008327, 'median_return': 0.004465, 'mean_absolute_return': 0.023651, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.070736}, '10d': {'sample_size': 60, 'hit_rate': 0.5833, 'avg_return': 0.007106, 'median_return': 0.006183, 'mean_absolute_return': 0.030721, 'max_adverse_excursion': -0.125677, 'max_favorable_excursion': 0.066653}, '20d': {'sample_size': 60, 'hit_rate': 0.65, 'avg_return': 0.010362, 'median_return': 0.022236, 'mean_absolute_return': 0.046147, 'max_adverse_excursion': -0.213836, 'max_favorable_excursion': 0.136825}, '60d': {'sample_size': 60, 'hit_rate': 0.9, 'avg_return': 0.07207, 'median_return': 0.072891, 'mean_absolute_return': 0.082742, 'max_adverse_excursion': -0.091644, 'max_favorable_excursion': 0.18038}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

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
- 3d: sample `60`, hit `0.5667`, avg `0.002795`, median `0.004243`, mae `0.01868`
- 5d: sample `60`, hit `0.5667`, avg `0.008327`, median `0.004465`, mae `0.023651`
- 10d: sample `60`, hit `0.5833`, avg `0.007106`, median `0.006183`, mae `0.030721`
- 20d: sample `60`, hit `0.65`, avg `0.010362`, median `0.022236`, mae `0.046147`
- 60d: sample `60`, hit `0.9`, avg `0.07207`, median `0.072891`, mae `0.082742`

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
- 3d: sample `60`, hit `0.5667`, avg `0.002795`, median `0.004243`, mae `0.01868`
- 5d: sample `60`, hit `0.5667`, avg `0.008327`, median `0.004465`, mae `0.023651`
- 10d: sample `60`, hit `0.5833`, avg `0.007106`, median `0.006183`, mae `0.030721`
- 20d: sample `60`, hit `0.65`, avg `0.010362`, median `0.022236`, mae `0.046147`
- 60d: sample `60`, hit `0.9`, avg `0.07207`, median `0.072891`, mae `0.082742`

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
