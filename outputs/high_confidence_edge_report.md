# High Confidence Edge Report

Generated at: `2026-12-15T16:43:01.436161+00:00`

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
- 3d: sample `80`, hit `0.575`, avg `0.003523`, median `0.005726`, mae `0.019425`
- 5d: sample `80`, hit `0.525`, avg `0.006184`, median `0.004415`, mae `0.025016`
- 10d: sample `80`, hit `0.5875`, avg `0.009505`, median `0.006298`, mae `0.029068`
- 20d: sample `80`, hit `0.675`, avg `0.020953`, median `0.016584`, mae `0.039798`
- 60d: sample `80`, hit `0.9375`, avg `0.075151`, median `0.072365`, mae `0.080071`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.625`, avg `0.004008`, median `0.013761`, mae `0.016282`
- 5d: sample `8`, hit `0.375`, avg `0.000499`, median `-0.003115`, mae `0.019971`
- 10d: sample `8`, hit `0.625`, avg `0.015132`, median `0.011727`, mae `0.028563`
- 20d: sample `8`, hit `0.75`, avg `0.035134`, median `0.031569`, mae `0.044935`
- 60d: sample `8`, hit `1.0`, avg `0.091014`, median `0.087522`, mae `0.091014`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.005647`, median `-0.000756`, mae `0.017344`
- 5d: sample `8`, hit `0.25`, avg `-0.009732`, median `-0.006048`, mae `0.016436`
- 10d: sample `8`, hit `0.375`, avg `0.000882`, median `-0.001663`, mae `0.011495`
- 20d: sample `8`, hit `0.625`, avg `0.005933`, median `0.008802`, mae `0.016694`
- 60d: sample `8`, hit `0.875`, avg `0.048072`, median `0.072891`, mae `0.070039`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.005647, 'median_return': -0.000756, 'mean_absolute_return': 0.017344, 'max_adverse_excursion': -0.03272, 'max_favorable_excursion': 0.031732}, '5d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.009732, 'median_return': -0.006048, 'mean_absolute_return': 0.016436, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.01371}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.000882, 'median_return': -0.001663, 'mean_absolute_return': 0.011495, 'max_adverse_excursion': -0.021975, 'max_favorable_excursion': 0.038296}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.005933, 'median_return': 0.008802, 'mean_absolute_return': 0.016694, 'max_adverse_excursion': -0.027614, 'max_favorable_excursion': 0.028264}, '60d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.048072, 'median_return': 0.072891, 'mean_absolute_return': 0.070039, 'max_adverse_excursion': -0.087865, 'max_favorable_excursion': 0.074922}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5972, 'avg_return': 0.004542, 'median_return': 0.007137, 'mean_absolute_return': 0.019656, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.5556, 'avg_return': 0.007952, 'median_return': 0.00633, 'mean_absolute_return': 0.025969, 'max_adverse_excursion': -0.045822, 'max_favorable_excursion': 0.070736}, '10d': {'sample_size': 72, 'hit_rate': 0.6111, 'avg_return': 0.010464, 'median_return': 0.007161, 'mean_absolute_return': 0.031021, 'max_adverse_excursion': -0.123398, 'max_favorable_excursion': 0.077778}, '20d': {'sample_size': 72, 'hit_rate': 0.6806, 'avg_return': 0.022622, 'median_return': 0.022236, 'mean_absolute_return': 0.042365, 'max_adverse_excursion': -0.098675, 'max_favorable_excursion': 0.136825}, '60d': {'sample_size': 72, 'hit_rate': 0.9444, 'avg_return': 0.078159, 'median_return': 0.072365, 'mean_absolute_return': 0.081186, 'max_adverse_excursion': -0.058342, 'max_favorable_excursion': 0.22272}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.425}, '5d': {'sample_size': 80, 'hit_rate': 0.475}, '10d': {'sample_size': 80, 'hit_rate': 0.4}, '20d': {'sample_size': 80, 'hit_rate': 0.325}, '60d': {'sample_size': 80, 'hit_rate': 0.0625}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': -0.05, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.5875, 'primary_minus_secondary': -0.1875, 'both_hit': 0, 'both_miss': 1}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.325, 'secondary_hit_rate': 0.675, 'primary_minus_secondary': -0.35, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.0625, 'secondary_hit_rate': 0.9375, 'primary_minus_secondary': -0.875, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.003849, 'median_return': 0.005726, 'mean_absolute_return': 0.016671, 'max_adverse_excursion': -0.038862, 'max_favorable_excursion': 0.048093}, '5d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.004049, 'median_return': 0.012471, 'mean_absolute_return': 0.023682, 'max_adverse_excursion': -0.045822, 'max_favorable_excursion': 0.047241}, '10d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.011077, 'median_return': 0.019956, 'mean_absolute_return': 0.042521, 'max_adverse_excursion': -0.123398, 'max_favorable_excursion': 0.077778}, '20d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.040447, 'median_return': 0.031569, 'mean_absolute_return': 0.04685, 'max_adverse_excursion': -0.030498, 'max_favorable_excursion': 0.126033}, '60d': {'sample_size': 20, 'hit_rate': 0.95, 'avg_return': 0.088633, 'median_return': 0.068384, 'mean_absolute_return': 0.090323, 'max_adverse_excursion': -0.0169, 'max_favorable_excursion': 0.22272}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5833, 'avg_return': 0.003415, 'median_return': 0.007137, 'mean_absolute_return': 0.020342, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': 0.006896, 'median_return': 0.004415, 'mean_absolute_return': 0.025461, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.070736}, '10d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.008981, 'median_return': 0.006053, 'mean_absolute_return': 0.024584, 'max_adverse_excursion': -0.053431, 'max_favorable_excursion': 0.066653}, '20d': {'sample_size': 60, 'hit_rate': 0.65, 'avg_return': 0.014456, 'median_return': 0.01402, 'mean_absolute_return': 0.037447, 'max_adverse_excursion': -0.098675, 'max_favorable_excursion': 0.136825}, '60d': {'sample_size': 60, 'hit_rate': 0.9333, 'avg_return': 0.070656, 'median_return': 0.072891, 'mean_absolute_return': 0.076654, 'max_adverse_excursion': -0.087865, 'max_favorable_excursion': 0.168962}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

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
- 3d: sample `60`, hit `0.5833`, avg `0.003415`, median `0.007137`, mae `0.020342`
- 5d: sample `60`, hit `0.5167`, avg `0.006896`, median `0.004415`, mae `0.025461`
- 10d: sample `60`, hit `0.5667`, avg `0.008981`, median `0.006053`, mae `0.024584`
- 20d: sample `60`, hit `0.65`, avg `0.014456`, median `0.01402`, mae `0.037447`
- 60d: sample `60`, hit `0.9333`, avg `0.070656`, median `0.072891`, mae `0.076654`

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
- 3d: sample `60`, hit `0.5833`, avg `0.003415`, median `0.007137`, mae `0.020342`
- 5d: sample `60`, hit `0.5167`, avg `0.006896`, median `0.004415`, mae `0.025461`
- 10d: sample `60`, hit `0.5667`, avg `0.008981`, median `0.006053`, mae `0.024584`
- 20d: sample `60`, hit `0.65`, avg `0.014456`, median `0.01402`, mae `0.037447`
- 60d: sample `60`, hit `0.9333`, avg `0.070656`, median `0.072891`, mae `0.076654`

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
