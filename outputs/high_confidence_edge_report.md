# High Confidence Edge Report

Generated at: `2026-12-10T18:58:00.894221+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `264`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `264`, gate `stronger_evidence`
- 5d: completed `264`, gate `stronger_evidence`
- 10d: completed `264`, gate `stronger_evidence`
- 20d: completed `264`, gate `stronger_evidence`
- 60d: completed `264`, gate `stronger_evidence`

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
- 3d: sample `80`, hit `0.575`, avg `0.004753`, median `0.008733`, mae `0.023119`
- 5d: sample `80`, hit `0.675`, avg `0.010815`, median `0.005846`, mae `0.025152`
- 10d: sample `80`, hit `0.6375`, avg `0.010586`, median `0.011855`, mae `0.036931`
- 20d: sample `80`, hit `0.575`, avg `0.004609`, median `0.008672`, mae `0.05193`
- 60d: sample `80`, hit `0.65`, avg `0.032948`, median `0.054522`, mae `0.076352`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.002853`, median `0.007812`, mae `0.023981`
- 5d: sample `8`, hit `0.375`, avg `0.004574`, median `-0.010555`, mae `0.026149`
- 10d: sample `8`, hit `0.5`, avg `-0.001986`, median `0.003145`, mae `0.018272`
- 20d: sample `8`, hit `0.875`, avg `0.016642`, median `0.016764`, mae `0.017342`
- 60d: sample `8`, hit `0.875`, avg `0.076503`, median `0.113901`, mae `0.082397`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.002853`, median `0.007812`, mae `0.023981`
- 5d: sample `8`, hit `0.375`, avg `0.004574`, median `-0.010555`, mae `0.026149`
- 10d: sample `8`, hit `0.5`, avg `-0.001986`, median `0.003145`, mae `0.018272`
- 20d: sample `8`, hit `0.875`, avg `0.016642`, median `0.016764`, mae `0.017342`
- 60d: sample `8`, hit `0.875`, avg `0.076503`, median `0.113901`, mae `0.082397`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.002853, 'median_return': 0.007812, 'mean_absolute_return': 0.023981, 'max_adverse_excursion': -0.026721, 'max_favorable_excursion': 0.043484}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.004574, 'median_return': -0.010555, 'mean_absolute_return': 0.026149, 'max_adverse_excursion': -0.027012, 'max_favorable_excursion': 0.05891}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.001986, 'median_return': 0.003145, 'mean_absolute_return': 0.018272, 'max_adverse_excursion': -0.034557, 'max_favorable_excursion': 0.044681}, '20d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.016642, 'median_return': 0.016764, 'mean_absolute_return': 0.017342, 'max_adverse_excursion': -0.002799, 'max_favorable_excursion': 0.036029}, '60d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.076503, 'median_return': 0.113901, 'mean_absolute_return': 0.082397, 'max_adverse_excursion': -0.023576, 'max_favorable_excursion': 0.162502}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.004964, 'median_return': 0.008937, 'mean_absolute_return': 0.023023, 'max_adverse_excursion': -0.063847, 'max_favorable_excursion': 0.054095}, '5d': {'sample_size': 72, 'hit_rate': 0.7083, 'avg_return': 0.011509, 'median_return': 0.009093, 'mean_absolute_return': 0.025041, 'max_adverse_excursion': -0.075435, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.011983, 'median_return': 0.016658, 'mean_absolute_return': 0.039005, 'max_adverse_excursion': -0.139978, 'max_favorable_excursion': 0.123482}, '20d': {'sample_size': 72, 'hit_rate': 0.5417, 'avg_return': 0.003272, 'median_return': 0.006559, 'mean_absolute_return': 0.055773, 'max_adverse_excursion': -0.302412, 'max_favorable_excursion': 0.136797}, '60d': {'sample_size': 72, 'hit_rate': 0.625, 'avg_return': 0.028108, 'median_return': 0.054522, 'mean_absolute_return': 0.07568, 'max_adverse_excursion': -0.324011, 'max_favorable_excursion': 0.355869}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.425}, '5d': {'sample_size': 80, 'hit_rate': 0.325}, '10d': {'sample_size': 80, 'hit_rate': 0.3625}, '20d': {'sample_size': 80, 'hit_rate': 0.425}, '60d': {'sample_size': 80, 'hit_rate': 0.35}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.325, 'secondary_hit_rate': 0.675, 'primary_minus_secondary': -0.35, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_minus_secondary': -0.275, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.65, 'primary_minus_secondary': -0.3, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 0, 'non_close_call_sample_size': 80, 'close_call_metrics': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'non_close_call_metrics': {'sample_size': 80, 'by_horizon': {'3d': {'sample_size': 80, 'hit_rate': 0.575, 'avg_return': 0.004753, 'median_return': 0.008733, 'mean_absolute_return': 0.023119, 'max_adverse_excursion': -0.063847, 'max_favorable_excursion': 0.054095}, '5d': {'sample_size': 80, 'hit_rate': 0.675, 'avg_return': 0.010815, 'median_return': 0.005846, 'mean_absolute_return': 0.025152, 'max_adverse_excursion': -0.075435, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 80, 'hit_rate': 0.6375, 'avg_return': 0.010586, 'median_return': 0.011855, 'mean_absolute_return': 0.036931, 'max_adverse_excursion': -0.139978, 'max_favorable_excursion': 0.123482}, '20d': {'sample_size': 80, 'hit_rate': 0.575, 'avg_return': 0.004609, 'median_return': 0.008672, 'mean_absolute_return': 0.05193, 'max_adverse_excursion': -0.302412, 'max_favorable_excursion': 0.136797}, '60d': {'sample_size': 80, 'hit_rate': 0.65, 'avg_return': 0.032948, 'median_return': 0.054522, 'mean_absolute_return': 0.076352, 'max_adverse_excursion': -0.324011, 'max_favorable_excursion': 0.355869}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.002966`, median `0.007316`, mae `0.018366`
- 5d: sample `20`, hit `0.65`, avg `0.005728`, median `0.004641`, mae `0.019821`
- 10d: sample `20`, hit `0.55`, avg `-0.000883`, median `0.011855`, mae `0.035451`
- 20d: sample `20`, hit `0.65`, avg `-0.00092`, median `0.025178`, mae `0.050701`
- 60d: sample `20`, hit `0.65`, avg `0.019504`, median `0.049972`, mae `0.053836`

### breadth_conflicted_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.5833`, avg `0.005349`, median `0.010671`, mae `0.024703`
- 5d: sample `60`, hit `0.6833`, avg `0.012511`, median `0.009093`, mae `0.026928`
- 10d: sample `60`, hit `0.6667`, avg `0.014409`, median `0.013222`, mae `0.037425`
- 20d: sample `60`, hit `0.55`, avg `0.006452`, median `0.005859`, mae `0.052339`
- 60d: sample `60`, hit `0.65`, avg `0.037429`, median `0.055556`, mae `0.083857`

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
- 3d: sample `60`, hit `0.5833`, avg `0.005349`, median `0.010671`, mae `0.024703`
- 5d: sample `60`, hit `0.6833`, avg `0.012511`, median `0.009093`, mae `0.026928`
- 10d: sample `60`, hit `0.6667`, avg `0.014409`, median `0.013222`, mae `0.037425`
- 20d: sample `60`, hit `0.55`, avg `0.006452`, median `0.005859`, mae `0.052339`
- 60d: sample `60`, hit `0.65`, avg `0.037429`, median `0.055556`, mae `0.083857`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.002966`, median `0.007316`, mae `0.018366`
- 5d: sample `20`, hit `0.65`, avg `0.005728`, median `0.004641`, mae `0.019821`
- 10d: sample `20`, hit `0.55`, avg `-0.000883`, median `0.011855`, mae `0.035451`
- 20d: sample `20`, hit `0.65`, avg `-0.00092`, median `0.025178`, mae `0.050701`
- 60d: sample `20`, hit `0.65`, avg `0.019504`, median `0.049972`, mae `0.053836`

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
- 3d: sample `80`, hit `0.575`, avg `0.004753`, median `0.008733`, mae `0.023119`
- 5d: sample `80`, hit `0.675`, avg `0.010815`, median `0.005846`, mae `0.025152`
- 10d: sample `80`, hit `0.6375`, avg `0.010586`, median `0.011855`, mae `0.036931`
- 20d: sample `80`, hit `0.575`, avg `0.004609`, median `0.008672`, mae `0.05193`
- 60d: sample `80`, hit `0.65`, avg `0.032948`, median `0.054522`, mae `0.076352`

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
- 3d: sample `80`, hit `0.575`, avg `0.004753`, median `0.008733`, mae `0.023119`
- 5d: sample `80`, hit `0.675`, avg `0.010815`, median `0.005846`, mae `0.025152`
- 10d: sample `80`, hit `0.6375`, avg `0.010586`, median `0.011855`, mae `0.036931`
- 20d: sample `80`, hit `0.575`, avg `0.004609`, median `0.008672`, mae `0.05193`
- 60d: sample `80`, hit `0.65`, avg `0.032948`, median `0.054522`, mae `0.076352`

- This report is not proof of alpha; it is a proxy check until forward-only samples mature.
- If strong/high-confirmation buckets do not beat weak/no-edge buckets, model confidence must remain capped.
- Forward completed samples are required before STRONG_EDGE or high-confidence buckets can be treated as validated.
- Breadth buckets remain not_enough_forward_samples until enough forward-only observations complete.
- Flow buckets are proxy-only until true fund-flow / positioning feeds are connected and forward validation matures.
