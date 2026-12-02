# High Confidence Edge Report

Generated at: `2026-12-02T17:56:22.765174+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `240`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `240`, gate `stronger_evidence`
- 5d: completed `240`, gate `stronger_evidence`
- 10d: completed `240`, gate `stronger_evidence`
- 20d: completed `240`, gate `stronger_evidence`
- 60d: completed `240`, gate `stronger_evidence`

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
- 3d: sample `40`, hit `0.275`, avg `-0.008246`, median `-0.010033`, mae `0.018752`
- 5d: sample `40`, hit `0.425`, avg `-0.010536`, median `-0.00589`, mae `0.019209`
- 10d: sample `40`, hit `0.2`, avg `-0.011681`, median `-0.013832`, mae `0.02175`
- 20d: sample `40`, hit `0.475`, avg `-0.000249`, median `-0.001062`, mae `0.035524`
- 60d: sample `40`, hit `0.475`, avg `-0.000944`, median `-0.005523`, mae `0.068056`

### NO_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### RISK_WARNING
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `0.00793`, median `0.006214`, mae `0.021425`
- 5d: sample `40`, hit `0.5`, avg `0.006715`, median `0.003559`, mae `0.028176`
- 10d: sample `40`, hit `0.45`, avg `0.005624`, median `-0.013558`, mae `0.040736`
- 20d: sample `40`, hit `0.5`, avg `0.017117`, median `0.01011`, mae `0.062448`
- 60d: sample `40`, hit `0.55`, avg `0.015465`, median `0.010749`, mae `0.1128`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.002751`, median `-0.003823`, mae `0.017129`
- 5d: sample `8`, hit `0.25`, avg `-0.000966`, median `-0.004858`, mae `0.021055`
- 10d: sample `8`, hit `0.375`, avg `-0.007901`, median `-0.027071`, mae `0.034915`
- 20d: sample `8`, hit `0.5`, avg `0.002467`, median `0.013823`, mae `0.047001`
- 60d: sample `8`, hit `0.375`, avg `-0.030667`, median `-0.036478`, mae `0.091055`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.125`, avg `-0.014139`, median `-0.010094`, mae `0.019142`
- 5d: sample `8`, hit `0.25`, avg `-0.017817`, median `-0.022295`, mae `0.019189`
- 10d: sample `8`, hit `0.0`, avg `-0.015109`, median `-0.011432`, mae `0.015109`
- 20d: sample `8`, hit `0.375`, avg `0.004121`, median `-0.001666`, mae `0.033108`
- 60d: sample `8`, hit `0.5`, avg `0.010735`, median `0.037425`, mae `0.07112`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.014139, 'median_return': -0.010094, 'mean_absolute_return': 0.019142, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.020012}, '5d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.017817, 'median_return': -0.022295, 'mean_absolute_return': 0.019189, 'max_adverse_excursion': -0.040544, 'max_favorable_excursion': 0.005072}, '10d': {'sample_size': 8, 'hit_rate': 0.0, 'avg_return': -0.015109, 'median_return': -0.011432, 'mean_absolute_return': 0.015109, 'max_adverse_excursion': -0.030486, 'max_favorable_excursion': -0.005891}, '20d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.004121, 'median_return': -0.001666, 'mean_absolute_return': 0.033108, 'max_adverse_excursion': -0.047316, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.010735, 'median_return': 0.037425, 'mean_absolute_return': 0.07112, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': 0.001396, 'median_return': -0.002654, 'mean_absolute_return': 0.020194, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.000143, 'median_return': -0.000513, 'mean_absolute_return': 0.024193, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 72, 'hit_rate': 0.3611, 'avg_return': -0.001686, 'median_return': -0.013832, 'mean_absolute_return': 0.033036, 'max_adverse_excursion': -0.065085, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': 0.008913, 'median_return': 0.000245, 'mean_absolute_return': 0.05075, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': 0.006874, 'median_return': 0.003374, 'mean_absolute_return': 0.092573, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.5875}, '5d': {'sample_size': 80, 'hit_rate': 0.5375}, '10d': {'sample_size': 80, 'hit_rate': 0.675}, '20d': {'sample_size': 80, 'hit_rate': 0.5125}, '60d': {'sample_size': 80, 'hit_rate': 0.4875}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_minus_secondary': 0.175, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_minus_secondary': 0.075, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.675, 'secondary_hit_rate': 0.325, 'primary_minus_secondary': 0.35, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.3, 'avg_return': -0.005981, 'median_return': -0.007923, 'mean_absolute_return': 0.01767, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 60, 'hit_rate': 0.3833, 'avg_return': -0.008827, 'median_return': -0.013034, 'mean_absolute_return': 0.020609, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061998}, '10d': {'sample_size': 60, 'hit_rate': 0.25, 'avg_return': -0.011449, 'median_return': -0.015783, 'mean_absolute_return': 0.02549, 'max_adverse_excursion': -0.062837, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.4833, 'avg_return': 0.002833, 'median_return': -0.001062, 'mean_absolute_return': 0.042503, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.105019}, '60d': {'sample_size': 60, 'hit_rate': 0.4833, 'avg_return': 0.000745, 'median_return': -0.003685, 'mean_absolute_return': 0.075207, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.186083}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.017312, 'median_return': 0.028679, 'mean_absolute_return': 0.027345, 'max_adverse_excursion': -0.035222, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.018838, 'median_return': 0.033821, 'mean_absolute_return': 0.032942, 'max_adverse_excursion': -0.032427, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.022232, 'median_return': 0.029475, 'mean_absolute_return': 0.048504, 'max_adverse_excursion': -0.065085, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.025237, 'median_return': 0.017416, 'mean_absolute_return': 0.068435, 'max_adverse_excursion': -0.093242, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.026807, 'median_return': 0.028986, 'mean_absolute_return': 0.136091, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.3`, avg `-0.005981`, median `-0.007923`, mae `0.01767`
- 5d: sample `60`, hit `0.3833`, avg `-0.008827`, median `-0.013034`, mae `0.020609`
- 10d: sample `60`, hit `0.25`, avg `-0.011449`, median `-0.015783`, mae `0.02549`
- 20d: sample `60`, hit `0.4833`, avg `0.002833`, median `-0.001062`, mae `0.042503`
- 60d: sample `60`, hit `0.4833`, avg `0.000745`, median `-0.003685`, mae `0.075207`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.75`, avg `0.017312`, median `0.028679`, mae `0.027345`
- 5d: sample `20`, hit `0.7`, avg `0.018838`, median `0.033821`, mae `0.032942`
- 10d: sample `20`, hit `0.55`, avg `0.022232`, median `0.029475`, mae `0.048504`
- 20d: sample `20`, hit `0.5`, avg `0.025237`, median `0.017416`, mae `0.068435`
- 60d: sample `20`, hit `0.6`, avg `0.026807`, median `0.028986`, mae `0.136091`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.75`, avg `0.017312`, median `0.028679`, mae `0.027345`
- 5d: sample `20`, hit `0.7`, avg `0.018838`, median `0.033821`, mae `0.032942`
- 10d: sample `20`, hit `0.55`, avg `0.022232`, median `0.029475`, mae `0.048504`
- 20d: sample `20`, hit `0.5`, avg `0.025237`, median `0.017416`, mae `0.068435`
- 60d: sample `20`, hit `0.6`, avg `0.026807`, median `0.028986`, mae `0.136091`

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
- 3d: sample `60`, hit `0.3`, avg `-0.005981`, median `-0.007923`, mae `0.01767`
- 5d: sample `60`, hit `0.3833`, avg `-0.008827`, median `-0.013034`, mae `0.020609`
- 10d: sample `60`, hit `0.25`, avg `-0.011449`, median `-0.015783`, mae `0.02549`
- 20d: sample `60`, hit `0.4833`, avg `0.002833`, median `-0.001062`, mae `0.042503`
- 60d: sample `60`, hit `0.4833`, avg `0.000745`, median `-0.003685`, mae `0.075207`

### surface_only_strength
- sample_size: `20`
- 3d: sample `20`, hit `0.75`, avg `0.017312`, median `0.028679`, mae `0.027345`
- 5d: sample `20`, hit `0.7`, avg `0.018838`, median `0.033821`, mae `0.032942`
- 10d: sample `20`, hit `0.55`, avg `0.022232`, median `0.029475`, mae `0.048504`
- 20d: sample `20`, hit `0.5`, avg `0.025237`, median `0.017416`, mae `0.068435`
- 60d: sample `20`, hit `0.6`, avg `0.026807`, median `0.028986`, mae `0.136091`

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
