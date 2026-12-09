# High Confidence Edge Report

Generated at: `2026-12-09T17:23:36.062252+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `260`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `260`, gate `stronger_evidence`
- 5d: completed `260`, gate `stronger_evidence`
- 10d: completed `260`, gate `stronger_evidence`
- 20d: completed `260`, gate `stronger_evidence`
- 60d: completed `260`, gate `stronger_evidence`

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
- 3d: sample `80`, hit `0.4`, avg `-0.001881`, median `-0.005064`, mae `0.020453`
- 5d: sample `80`, hit `0.45`, avg `-0.003348`, median `-0.006464`, mae `0.023119`
- 10d: sample `80`, hit `0.4625`, avg `0.001301`, median `-0.004074`, mae `0.027269`
- 20d: sample `80`, hit `0.55`, avg `0.005182`, median `0.008871`, mae `0.038872`
- 60d: sample `80`, hit `0.6625`, avg `0.032098`, median `0.073482`, mae `0.093914`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.125`, avg `-0.012024`, median `-0.012923`, mae `0.014749`
- 5d: sample `8`, hit `0.125`, avg `-0.014966`, median `-0.014235`, mae `0.016126`
- 10d: sample `8`, hit `0.5`, avg `-0.007836`, median `0.000197`, mae `0.018002`
- 20d: sample `8`, hit `0.625`, avg `0.010395`, median `0.014932`, mae `0.021113`
- 60d: sample `8`, hit `0.375`, avg `0.005447`, median `-0.020815`, mae `0.049255`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.125`, avg `-0.012024`, median `-0.012923`, mae `0.014749`
- 5d: sample `8`, hit `0.125`, avg `-0.014966`, median `-0.014235`, mae `0.016126`
- 10d: sample `8`, hit `0.5`, avg `-0.007836`, median `0.000197`, mae `0.018002`
- 20d: sample `8`, hit `0.625`, avg `0.010395`, median `0.014932`, mae `0.021113`
- 60d: sample `8`, hit `0.375`, avg `0.005447`, median `-0.020815`, mae `0.049255`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.012024, 'median_return': -0.012923, 'mean_absolute_return': 0.014749, 'max_adverse_excursion': -0.023634, 'max_favorable_excursion': 0.010897}, '5d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.014966, 'median_return': -0.014235, 'mean_absolute_return': 0.016126, 'max_adverse_excursion': -0.033868, 'max_favorable_excursion': 0.004641}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.007836, 'median_return': 0.000197, 'mean_absolute_return': 0.018002, 'max_adverse_excursion': -0.038784, 'max_favorable_excursion': 0.018119}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.010395, 'median_return': 0.014932, 'mean_absolute_return': 0.021113, 'max_adverse_excursion': -0.02849, 'max_favorable_excursion': 0.039296}, '60d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.005447, 'median_return': -0.020815, 'mean_absolute_return': 0.049255, 'max_adverse_excursion': -0.053675, 'max_favorable_excursion': 0.081641}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4306, 'avg_return': -0.000754, 'median_return': -0.002373, 'mean_absolute_return': 0.021087, 'max_adverse_excursion': -0.057907, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.002057, 'median_return': -0.000362, 'mean_absolute_return': 0.023896, 'max_adverse_excursion': -0.078114, 'max_favorable_excursion': 0.063815}, '10d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': 0.002316, 'median_return': -0.004074, 'mean_absolute_return': 0.028298, 'max_adverse_excursion': -0.087598, 'max_favorable_excursion': 0.097457}, '20d': {'sample_size': 72, 'hit_rate': 0.5417, 'avg_return': 0.004603, 'median_return': 0.008871, 'mean_absolute_return': 0.040845, 'max_adverse_excursion': -0.179965, 'max_favorable_excursion': 0.111385}, '60d': {'sample_size': 72, 'hit_rate': 0.6944, 'avg_return': 0.035059, 'median_return': 0.076597, 'mean_absolute_return': 0.098876, 'max_adverse_excursion': -0.413456, 'max_favorable_excursion': 0.229735}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.475}, '5d': {'sample_size': 80, 'hit_rate': 0.45}, '10d': {'sample_size': 80, 'hit_rate': 0.5625}, '20d': {'sample_size': 80, 'hit_rate': 0.575}, '60d': {'sample_size': 80, 'hit_rate': 0.4625}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': -0.05, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.1, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.125, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_minus_secondary': 0.15, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.075, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.3167, 'avg_return': -0.005942, 'median_return': -0.007923, 'mean_absolute_return': 0.017492, 'max_adverse_excursion': -0.057907, 'max_favorable_excursion': 0.052736}, '5d': {'sample_size': 60, 'hit_rate': 0.35, 'avg_return': -0.010245, 'median_return': -0.012956, 'mean_absolute_return': 0.020065, 'max_adverse_excursion': -0.078114, 'max_favorable_excursion': 0.04253}, '10d': {'sample_size': 60, 'hit_rate': 0.4167, 'avg_return': -0.000392, 'median_return': -0.005223, 'mean_absolute_return': 0.025352, 'max_adverse_excursion': -0.062942, 'max_favorable_excursion': 0.097457}, '20d': {'sample_size': 60, 'hit_rate': 0.6667, 'avg_return': 0.018083, 'median_return': 0.024811, 'mean_absolute_return': 0.033118, 'max_adverse_excursion': -0.124791, 'max_favorable_excursion': 0.111385}, '60d': {'sample_size': 60, 'hit_rate': 0.7167, 'avg_return': 0.045984, 'median_return': 0.074393, 'mean_absolute_return': 0.088318, 'max_adverse_excursion': -0.413456, 'max_favorable_excursion': 0.195631}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.010303, 'median_return': 0.019143, 'mean_absolute_return': 0.029337, 'max_adverse_excursion': -0.053339, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.017344, 'median_return': 0.019949, 'mean_absolute_return': 0.032281, 'max_adverse_excursion': -0.059627, 'max_favorable_excursion': 0.063815}, '10d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.006379, 'median_return': 0.013222, 'mean_absolute_return': 0.03302, 'max_adverse_excursion': -0.087598, 'max_favorable_excursion': 0.078661}, '20d': {'sample_size': 20, 'hit_rate': 0.2, 'avg_return': -0.033521, 'median_return': -0.024124, 'mean_absolute_return': 0.056134, 'max_adverse_excursion': -0.179965, 'max_favorable_excursion': 0.101612}, '60d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.009559, 'median_return': 0.00464, 'mean_absolute_return': 0.110702, 'max_adverse_excursion': -0.386383, 'max_favorable_excursion': 0.229735}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.275`, avg `-0.008086`, median `-0.009031`, mae `0.015438`
- 5d: sample `40`, hit `0.3`, avg `-0.011733`, median `-0.013733`, mae `0.017682`
- 10d: sample `40`, hit `0.475`, avg `8.2e-05`, median `-0.001222`, mae `0.020643`
- 20d: sample `40`, hit `0.625`, avg `0.016468`, median `0.024811`, mae `0.028183`
- 60d: sample `40`, hit `0.675`, avg `0.042321`, median `0.072891`, mae `0.068977`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.65`, avg `0.010303`, median `0.019143`, mae `0.029337`
- 5d: sample `20`, hit `0.75`, avg `0.017344`, median `0.019949`, mae `0.032281`
- 10d: sample `20`, hit `0.6`, avg `0.006379`, median `0.013222`, mae `0.03302`
- 20d: sample `20`, hit `0.2`, avg `-0.033521`, median `-0.024124`, mae `0.056134`
- 60d: sample `20`, hit `0.5`, avg `-0.009559`, median `0.00464`, mae `0.110702`

### breadth_confirmed_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.25`, avg `-0.007542`, median `-0.009031`, mae `0.013629`
- 5d: sample `20`, hit `0.3`, avg `-0.009865`, median `-0.013733`, mae `0.017237`
- 10d: sample `20`, hit `0.55`, avg `0.001099`, median `0.002478`, mae `0.020727`
- 20d: sample `20`, hit `0.75`, avg `0.018585`, median `0.029348`, mae `0.024399`
- 60d: sample `20`, hit `0.75`, avg `0.043624`, median `0.063683`, mae `0.061147`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.25`, avg `-0.007542`, median `-0.009031`, mae `0.013629`
- 5d: sample `20`, hit `0.3`, avg `-0.009865`, median `-0.013733`, mae `0.017237`
- 10d: sample `20`, hit `0.55`, avg `0.001099`, median `0.002478`, mae `0.020727`
- 20d: sample `20`, hit `0.75`, avg `0.018585`, median `0.029348`, mae `0.024399`
- 60d: sample `20`, hit `0.75`, avg `0.043624`, median `0.063683`, mae `0.061147`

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
- 3d: sample `20`, hit `0.65`, avg `0.010303`, median `0.019143`, mae `0.029337`
- 5d: sample `20`, hit `0.75`, avg `0.017344`, median `0.019949`, mae `0.032281`
- 10d: sample `20`, hit `0.6`, avg `0.006379`, median `0.013222`, mae `0.03302`
- 20d: sample `20`, hit `0.2`, avg `-0.033521`, median `-0.024124`, mae `0.056134`
- 60d: sample `20`, hit `0.5`, avg `-0.009559`, median `0.00464`, mae `0.110702`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.275`, avg `-0.008086`, median `-0.009031`, mae `0.015438`
- 5d: sample `40`, hit `0.3`, avg `-0.011733`, median `-0.013733`, mae `0.017682`
- 10d: sample `40`, hit `0.475`, avg `8.2e-05`, median `-0.001222`, mae `0.020643`
- 20d: sample `40`, hit `0.625`, avg `0.016468`, median `0.024811`, mae `0.028183`
- 60d: sample `40`, hit `0.675`, avg `0.042321`, median `0.072891`, mae `0.068977`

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
