# High Confidence Edge Report

Generated at: `2026-12-03T21:10:56.775804+00:00`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.2`, avg `-0.012023`, median `-0.012923`, mae `0.02054`
- 5d: sample `40`, hit `0.275`, avg `-0.017383`, median `-0.020312`, mae `0.021141`
- 10d: sample `40`, hit `0.125`, avg `-0.02424`, median `-0.016373`, mae `0.027879`
- 20d: sample `40`, hit `0.425`, avg `-0.005974`, median `-0.001813`, mae `0.037191`
- 60d: sample `40`, hit `0.525`, avg `0.007844`, median `0.004409`, mae `0.061566`

### NO_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### RISK_WARNING
- sample_size: `40`
- 3d: sample `40`, hit `0.575`, avg `0.008794`, median `0.006214`, mae `0.021514`
- 5d: sample `40`, hit `0.6`, avg `0.0116`, median `0.01169`, mae `0.028972`
- 10d: sample `40`, hit `0.575`, avg `0.017437`, median `0.021007`, mae `0.043779`
- 20d: sample `40`, hit `0.55`, avg `0.035294`, median `0.017719`, mae `0.058508`
- 60d: sample `40`, hit `0.6`, avg `0.025489`, median `0.068712`, mae `0.117215`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.002071`, median `-0.003823`, mae `0.017809`
- 5d: sample `8`, hit `0.375`, avg `-7.3e-05`, median `-0.004858`, mae `0.021052`
- 10d: sample `8`, hit `0.5`, avg `-0.002864`, median `0.00078`, mae `0.030074`
- 20d: sample `8`, hit `0.5`, avg `0.002971`, median `0.013823`, mae `0.046497`
- 60d: sample `8`, hit `0.375`, avg `-0.038957`, median `-0.036478`, mae `0.099345`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.002071`, median `-0.003823`, mae `0.017809`
- 5d: sample `8`, hit `0.375`, avg `-7.3e-05`, median `-0.004858`, mae `0.021052`
- 10d: sample `8`, hit `0.5`, avg `-0.002864`, median `0.00078`, mae `0.030074`
- 20d: sample `8`, hit `0.5`, avg `0.002971`, median `0.013823`, mae `0.046497`
- 60d: sample `8`, hit `0.375`, avg `-0.038957`, median `-0.036478`, mae `0.099345`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.002071, 'median_return': -0.003823, 'mean_absolute_return': 0.017809, 'max_adverse_excursion': -0.03396, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -7.3e-05, 'median_return': -0.004858, 'mean_absolute_return': 0.021052, 'max_adverse_excursion': -0.027292, 'max_favorable_excursion': 0.061998}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.002864, 'median_return': 0.00078, 'mean_absolute_return': 0.030074, 'max_adverse_excursion': -0.044024, 'max_favorable_excursion': 0.067122}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.002971, 'median_return': 0.013823, 'mean_absolute_return': 0.046497, 'max_adverse_excursion': -0.053202, 'max_favorable_excursion': 0.086975}, '60d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.038957, 'median_return': -0.036478, 'mean_absolute_return': 0.099345, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.110432}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.3889, 'avg_return': -0.001564, 'median_return': -0.007311, 'mean_absolute_return': 0.021384, 'max_adverse_excursion': -0.071995, 'max_favorable_excursion': 0.038193}, '5d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': -0.003205, 'median_return': -0.00589, 'mean_absolute_return': 0.025501, 'max_adverse_excursion': -0.084627, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 72, 'hit_rate': 0.3333, 'avg_return': -0.003461, 'median_return': -0.013558, 'mean_absolute_return': 0.036469, 'max_adverse_excursion': -0.086701, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': 0.015959, 'median_return': -0.001062, 'mean_absolute_return': 0.048, 'max_adverse_excursion': -0.090946, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.022847, 'median_return': 0.01631, 'mean_absolute_return': 0.088285, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.2875}, '5d': {'sample_size': 80, 'hit_rate': 0.3125}, '10d': {'sample_size': 80, 'hit_rate': 0.3}, '20d': {'sample_size': 80, 'hit_rate': 0.4875}, '60d': {'sample_size': 80, 'hit_rate': 0.4875}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.2875, 'secondary_hit_rate': 0.7125, 'primary_minus_secondary': -0.425, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.3125, 'secondary_hit_rate': 0.6875, 'primary_minus_secondary': -0.375, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.3, 'secondary_hit_rate': 0.7, 'primary_minus_secondary': -0.4, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.2833, 'avg_return': -0.007229, 'median_return': -0.009383, 'mean_absolute_return': 0.019447, 'max_adverse_excursion': -0.071995, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 60, 'hit_rate': 0.3333, 'avg_return': -0.010846, 'median_return': -0.017712, 'mean_absolute_return': 0.022074, 'max_adverse_excursion': -0.084627, 'max_favorable_excursion': 0.062512}, '10d': {'sample_size': 60, 'hit_rate': 0.2667, 'avg_return': -0.012903, 'median_return': -0.015783, 'mean_absolute_return': 0.03144, 'max_adverse_excursion': -0.086701, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.4833, 'avg_return': 0.006795, 'median_return': -0.001062, 'mean_absolute_return': 0.04474, 'max_adverse_excursion': -0.090946, 'max_favorable_excursion': 0.117235}, '60d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': 0.008746, 'median_return': 0.006294, 'mean_absolute_return': 0.078467, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.195631}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.015228, 'median_return': 0.028679, 'mean_absolute_return': 0.025768, 'max_adverse_excursion': -0.035222, 'max_favorable_excursion': 0.038193}, '5d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.020973, 'median_return': 0.033918, 'mean_absolute_return': 0.034004, 'max_adverse_excursion': -0.032427, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.025105, 'median_return': 0.035575, 'mean_absolute_return': 0.048996, 'max_adverse_excursion': -0.065085, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.038256, 'median_return': 0.017416, 'mean_absolute_return': 0.057179, 'max_adverse_excursion': -0.038857, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.040429, 'median_return': 0.072268, 'mean_absolute_return': 0.122162, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.2833`, avg `-0.007229`, median `-0.009383`, mae `0.019447`
- 5d: sample `60`, hit `0.3333`, avg `-0.010846`, median `-0.017712`, mae `0.022074`
- 10d: sample `60`, hit `0.2667`, avg `-0.012903`, median `-0.015783`, mae `0.03144`
- 20d: sample `60`, hit `0.4833`, avg `0.006795`, median `-0.001062`, mae `0.04474`
- 60d: sample `60`, hit `0.5333`, avg `0.008746`, median `0.006294`, mae `0.078467`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.015228`, median `0.028679`, mae `0.025768`
- 5d: sample `20`, hit `0.75`, avg `0.020973`, median `0.033918`, mae `0.034004`
- 10d: sample `20`, hit `0.6`, avg `0.025105`, median `0.035575`, mae `0.048996`
- 20d: sample `20`, hit `0.5`, avg `0.038256`, median `0.017416`, mae `0.057179`
- 60d: sample `20`, hit `0.65`, avg `0.040429`, median `0.072268`, mae `0.122162`

### breadth_confirmed_bounce_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.2833`, avg `-0.007229`, median `-0.009383`, mae `0.019447`
- 5d: sample `60`, hit `0.3333`, avg `-0.010846`, median `-0.017712`, mae `0.022074`
- 10d: sample `60`, hit `0.2667`, avg `-0.012903`, median `-0.015783`, mae `0.03144`
- 20d: sample `60`, hit `0.4833`, avg `0.006795`, median `-0.001062`, mae `0.04474`
- 60d: sample `60`, hit `0.5333`, avg `0.008746`, median `0.006294`, mae `0.078467`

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
- sample_size: `60`
- 3d: sample `60`, hit `0.2833`, avg `-0.007229`, median `-0.009383`, mae `0.019447`
- 5d: sample `60`, hit `0.3333`, avg `-0.010846`, median `-0.017712`, mae `0.022074`
- 10d: sample `60`, hit `0.2667`, avg `-0.012903`, median `-0.015783`, mae `0.03144`
- 20d: sample `60`, hit `0.4833`, avg `0.006795`, median `-0.001062`, mae `0.04474`
- 60d: sample `60`, hit `0.5333`, avg `0.008746`, median `0.006294`, mae `0.078467`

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
- 3d: sample `20`, hit `0.7`, avg `0.015228`, median `0.028679`, mae `0.025768`
- 5d: sample `20`, hit `0.75`, avg `0.020973`, median `0.033918`, mae `0.034004`
- 10d: sample `20`, hit `0.6`, avg `0.025105`, median `0.035575`, mae `0.048996`
- 20d: sample `20`, hit `0.5`, avg `0.038256`, median `0.017416`, mae `0.057179`
- 60d: sample `20`, hit `0.65`, avg `0.040429`, median `0.072268`, mae `0.122162`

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
- 3d: sample `60`, hit `0.2833`, avg `-0.007229`, median `-0.009383`, mae `0.019447`
- 5d: sample `60`, hit `0.3333`, avg `-0.010846`, median `-0.017712`, mae `0.022074`
- 10d: sample `60`, hit `0.2667`, avg `-0.012903`, median `-0.015783`, mae `0.03144`
- 20d: sample `60`, hit `0.4833`, avg `0.006795`, median `-0.001062`, mae `0.04474`
- 60d: sample `60`, hit `0.5333`, avg `0.008746`, median `0.006294`, mae `0.078467`

### surface_only_strength
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.015228`, median `0.028679`, mae `0.025768`
- 5d: sample `20`, hit `0.75`, avg `0.020973`, median `0.033918`, mae `0.034004`
- 10d: sample `20`, hit `0.6`, avg `0.025105`, median `0.035575`, mae `0.048996`
- 20d: sample `20`, hit `0.5`, avg `0.038256`, median `0.017416`, mae `0.057179`
- 60d: sample `20`, hit `0.65`, avg `0.040429`, median `0.072268`, mae `0.122162`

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
