# High Confidence Edge Report

Generated at: `2026-12-03T15:06:17.267390+00:00`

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
- 3d: sample `80`, hit `0.425`, avg `0.000339`, median `-0.005064`, mae `0.02042`
- 5d: sample `80`, hit `0.4375`, avg `-0.0021`, median `-0.005548`, mae `0.024464`
- 10d: sample `80`, hit `0.325`, avg `-0.003814`, median `-0.013558`, mae `0.034547`
- 20d: sample `80`, hit `0.475`, avg `0.011577`, median `-0.001666`, mae `0.047527`
- 60d: sample `80`, hit `0.55`, avg `0.014918`, median `0.006294`, mae `0.08894`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.006067`, median `-0.003823`, mae `0.013813`
- 5d: sample `8`, hit `0.375`, avg `-0.00661`, median `-0.004858`, mae `0.014515`
- 10d: sample `8`, hit `0.5`, avg `-0.007838`, median `0.00078`, mae `0.025101`
- 20d: sample `8`, hit `0.375`, avg `-0.005936`, median `-0.005101`, mae `0.038866`
- 60d: sample `8`, hit `0.25`, avg `-0.06052`, median `-0.080041`, mae `0.106689`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.006067`, median `-0.003823`, mae `0.013813`
- 5d: sample `8`, hit `0.375`, avg `-0.00661`, median `-0.004858`, mae `0.014515`
- 10d: sample `8`, hit `0.5`, avg `-0.007838`, median `0.00078`, mae `0.025101`
- 20d: sample `8`, hit `0.375`, avg `-0.005936`, median `-0.005101`, mae `0.038866`
- 60d: sample `8`, hit `0.25`, avg `-0.06052`, median `-0.080041`, mae `0.106689`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.006067, 'median_return': -0.003823, 'mean_absolute_return': 0.013813, 'max_adverse_excursion': -0.03396, 'max_favorable_excursion': 0.017332}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.00661, 'median_return': -0.004858, 'mean_absolute_return': 0.014515, 'max_adverse_excursion': -0.027292, 'max_favorable_excursion': 0.018358}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.007838, 'median_return': 0.00078, 'mean_absolute_return': 0.025101, 'max_adverse_excursion': -0.044024, 'max_favorable_excursion': 0.039489}, '20d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.005936, 'median_return': -0.005101, 'mean_absolute_return': 0.038866, 'max_adverse_excursion': -0.053202, 'max_favorable_excursion': 0.086975}, '60d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.06052, 'median_return': -0.080041, 'mean_absolute_return': 0.106689, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.110432}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4306, 'avg_return': 0.001051, 'median_return': -0.005064, 'mean_absolute_return': 0.021155, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': -0.001598, 'median_return': -0.00589, 'mean_absolute_return': 0.025569, 'max_adverse_excursion': -0.061411, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 72, 'hit_rate': 0.3056, 'avg_return': -0.003367, 'median_return': -0.013558, 'mean_absolute_return': 0.035597, 'max_adverse_excursion': -0.081978, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': 0.013523, 'median_return': -0.001062, 'mean_absolute_return': 0.048489, 'max_adverse_excursion': -0.090946, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.0233, 'median_return': 0.009227, 'mean_absolute_return': 0.086968, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.5}, '5d': {'sample_size': 80, 'hit_rate': 0.4375}, '10d': {'sample_size': 80, 'hit_rate': 0.475}, '20d': {'sample_size': 80, 'hit_rate': 0.525}, '60d': {'sample_size': 80, 'hit_rate': 0.475}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_minus_secondary': 0.0, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.125, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': -0.05, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_minus_secondary': 0.05, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': -0.05, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.35, 'avg_return': -0.003763, 'median_return': -0.007794, 'mean_absolute_return': 0.018953, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 60, 'hit_rate': 0.35, 'avg_return': -0.008146, 'median_return': -0.013499, 'mean_absolute_return': 0.020881, 'max_adverse_excursion': -0.049407, 'max_favorable_excursion': 0.062512}, '10d': {'sample_size': 60, 'hit_rate': 0.25, 'avg_return': -0.012387, 'median_return': -0.015123, 'mean_absolute_return': 0.029849, 'max_adverse_excursion': -0.081978, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': 0.003618, 'median_return': -0.001666, 'mean_absolute_return': 0.043376, 'max_adverse_excursion': -0.090946, 'max_favorable_excursion': 0.117235}, '60d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': 0.008468, 'median_return': 0.006294, 'mean_absolute_return': 0.07826, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.195631}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.012645, 'median_return': 0.027337, 'mean_absolute_return': 0.024823, 'max_adverse_excursion': -0.035222, 'max_favorable_excursion': 0.038193}, '5d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.016038, 'median_return': 0.033821, 'mean_absolute_return': 0.035211, 'max_adverse_excursion': -0.061411, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.021903, 'median_return': 0.031449, 'mean_absolute_return': 0.04864, 'max_adverse_excursion': -0.065085, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.035454, 'median_return': 0.017416, 'mean_absolute_return': 0.05998, 'max_adverse_excursion': -0.068139, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.034269, 'median_return': 0.068712, 'mean_absolute_return': 0.120982, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.35`, avg `-0.003763`, median `-0.007794`, mae `0.018953`
- 5d: sample `60`, hit `0.35`, avg `-0.008146`, median `-0.013499`, mae `0.020881`
- 10d: sample `60`, hit `0.25`, avg `-0.012387`, median `-0.015123`, mae `0.029849`
- 20d: sample `60`, hit `0.4667`, avg `0.003618`, median `-0.001666`, mae `0.043376`
- 60d: sample `60`, hit `0.5333`, avg `0.008468`, median `0.006294`, mae `0.07826`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.012645`, median `0.027337`, mae `0.024823`
- 5d: sample `20`, hit `0.7`, avg `0.016038`, median `0.033821`, mae `0.035211`
- 10d: sample `20`, hit `0.55`, avg `0.021903`, median `0.031449`, mae `0.04864`
- 20d: sample `20`, hit `0.5`, avg `0.035454`, median `0.017416`, mae `0.05998`
- 60d: sample `20`, hit `0.6`, avg `0.034269`, median `0.068712`, mae `0.120982`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.00057`, median `-0.003823`, mae `0.019097`
- 5d: sample `40`, hit `0.375`, avg `-0.004437`, median `-0.00589`, mae `0.022061`
- 10d: sample `40`, hit `0.3`, avg `-0.006054`, median `-0.013832`, mae `0.031036`
- 20d: sample `40`, hit `0.5`, avg `0.012022`, median `0.000519`, mae `0.048687`
- 60d: sample `40`, hit `0.525`, avg `0.010334`, median `0.009227`, mae `0.090187`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.00057`, median `-0.003823`, mae `0.019097`
- 5d: sample `40`, hit `0.375`, avg `-0.004437`, median `-0.00589`, mae `0.022061`
- 10d: sample `40`, hit `0.3`, avg `-0.006054`, median `-0.013832`, mae `0.031036`
- 20d: sample `40`, hit `0.5`, avg `0.012022`, median `0.000519`, mae `0.048687`
- 60d: sample `40`, hit `0.525`, avg `0.010334`, median `0.009227`, mae `0.090187`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.012645`, median `0.027337`, mae `0.024823`
- 5d: sample `20`, hit `0.7`, avg `0.016038`, median `0.033821`, mae `0.035211`
- 10d: sample `20`, hit `0.55`, avg `0.021903`, median `0.031449`, mae `0.04864`
- 20d: sample `20`, hit `0.5`, avg `0.035454`, median `0.017416`, mae `0.05998`
- 60d: sample `20`, hit `0.6`, avg `0.034269`, median `0.068712`, mae `0.120982`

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
- 3d: sample `60`, hit `0.35`, avg `-0.003763`, median `-0.007794`, mae `0.018953`
- 5d: sample `60`, hit `0.35`, avg `-0.008146`, median `-0.013499`, mae `0.020881`
- 10d: sample `60`, hit `0.25`, avg `-0.012387`, median `-0.015123`, mae `0.029849`
- 20d: sample `60`, hit `0.4667`, avg `0.003618`, median `-0.001666`, mae `0.043376`
- 60d: sample `60`, hit `0.5333`, avg `0.008468`, median `0.006294`, mae `0.07826`

### surface_only_strength
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.012645`, median `0.027337`, mae `0.024823`
- 5d: sample `20`, hit `0.7`, avg `0.016038`, median `0.033821`, mae `0.035211`
- 10d: sample `20`, hit `0.55`, avg `0.021903`, median `0.031449`, mae `0.04864`
- 20d: sample `20`, hit `0.5`, avg `0.035454`, median `0.017416`, mae `0.05998`
- 60d: sample `20`, hit `0.6`, avg `0.034269`, median `0.068712`, mae `0.120982`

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
