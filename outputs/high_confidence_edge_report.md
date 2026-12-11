# High Confidence Edge Report

Generated at: `2026-12-11T05:54:58.302966+00:00`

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
- 3d: sample `80`, hit `0.5625`, avg `0.003697`, median `0.007328`, mae `0.022408`
- 5d: sample `80`, hit `0.6625`, avg `0.01029`, median `0.009093`, mae `0.025724`
- 10d: sample `80`, hit `0.65`, avg `0.011472`, median `0.014392`, mae `0.037787`
- 20d: sample `80`, hit `0.5625`, avg `0.003273`, median `0.006559`, mae `0.052344`
- 60d: sample `80`, hit `0.6625`, avg `0.036349`, median `0.055556`, mae `0.078604`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.00526`, median `0.003885`, mae `0.011735`
- 5d: sample `8`, hit `0.5`, avg `0.007013`, median `0.022594`, mae `0.024193`
- 10d: sample `8`, hit `0.5`, avg `0.012529`, median `0.032676`, mae `0.035788`
- 20d: sample `8`, hit `0.5`, avg `0.008714`, median `0.012394`, mae `0.018866`
- 60d: sample `8`, hit `0.875`, avg `0.038279`, median `0.065834`, mae `0.041439`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.003411`, median `-0.00201`, mae `0.012607`
- 5d: sample `8`, hit `0.5`, avg `0.003672`, median `0.004366`, mae `0.014156`
- 10d: sample `8`, hit `0.625`, avg `-0.002164`, median `0.011432`, mae `0.037767`
- 20d: sample `8`, hit `0.375`, avg `-0.015803`, median `-0.001131`, mae `0.059644`
- 60d: sample `8`, hit `0.75`, avg `0.052517`, median `0.072891`, mae `0.067655`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.003411, 'median_return': -0.00201, 'mean_absolute_return': 0.012607, 'max_adverse_excursion': -0.03272, 'max_favorable_excursion': 0.021154}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.003672, 'median_return': 0.004366, 'mean_absolute_return': 0.014156, 'max_adverse_excursion': -0.021415, 'max_favorable_excursion': 0.036358}, '10d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': -0.002164, 'median_return': 0.011432, 'mean_absolute_return': 0.037767, 'max_adverse_excursion': -0.11923, 'max_favorable_excursion': 0.059136}, '20d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.015803, 'median_return': -0.001131, 'mean_absolute_return': 0.059644, 'max_adverse_excursion': -0.207737, 'max_favorable_excursion': 0.080933}, '60d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.052517, 'median_return': 0.072891, 'mean_absolute_return': 0.067655, 'max_adverse_excursion': -0.053355, 'max_favorable_excursion': 0.109145}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.004487, 'median_return': 0.008637, 'mean_absolute_return': 0.023498, 'max_adverse_excursion': -0.063847, 'max_favorable_excursion': 0.054095}, '5d': {'sample_size': 72, 'hit_rate': 0.6806, 'avg_return': 0.011025, 'median_return': 0.0127, 'mean_absolute_return': 0.027009, 'max_adverse_excursion': -0.075435, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.012987, 'median_return': 0.016658, 'mean_absolute_return': 0.037789, 'max_adverse_excursion': -0.139978, 'max_favorable_excursion': 0.123482}, '20d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.005392, 'median_return': 0.008672, 'mean_absolute_return': 0.051533, 'max_adverse_excursion': -0.302412, 'max_favorable_excursion': 0.136797}, '60d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.034552, 'median_return': 0.054522, 'mean_absolute_return': 0.079821, 'max_adverse_excursion': -0.324011, 'max_favorable_excursion': 0.355869}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4375}, '5d': {'sample_size': 80, 'hit_rate': 0.3375}, '10d': {'sample_size': 80, 'hit_rate': 0.35}, '20d': {'sample_size': 80, 'hit_rate': 0.4375}, '60d': {'sample_size': 80, 'hit_rate': 0.3375}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.125, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.3375, 'secondary_hit_rate': 0.6625, 'primary_minus_secondary': -0.325, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.65, 'primary_minus_secondary': -0.3, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.125, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.3375, 'secondary_hit_rate': 0.6625, 'primary_minus_secondary': -0.325, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 0, 'non_close_call_sample_size': 80, 'close_call_metrics': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'non_close_call_metrics': {'sample_size': 80, 'by_horizon': {'3d': {'sample_size': 80, 'hit_rate': 0.5625, 'avg_return': 0.003697, 'median_return': 0.007328, 'mean_absolute_return': 0.022408, 'max_adverse_excursion': -0.063847, 'max_favorable_excursion': 0.054095}, '5d': {'sample_size': 80, 'hit_rate': 0.6625, 'avg_return': 0.01029, 'median_return': 0.009093, 'mean_absolute_return': 0.025724, 'max_adverse_excursion': -0.075435, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 80, 'hit_rate': 0.65, 'avg_return': 0.011472, 'median_return': 0.014392, 'mean_absolute_return': 0.037787, 'max_adverse_excursion': -0.139978, 'max_favorable_excursion': 0.123482}, '20d': {'sample_size': 80, 'hit_rate': 0.5625, 'avg_return': 0.003273, 'median_return': 0.006559, 'mean_absolute_return': 0.052344, 'max_adverse_excursion': -0.302412, 'max_favorable_excursion': 0.136797}, '60d': {'sample_size': 80, 'hit_rate': 0.6625, 'avg_return': 0.036349, 'median_return': 0.055556, 'mean_absolute_return': 0.078604, 'max_adverse_excursion': -0.324011, 'max_favorable_excursion': 0.355869}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.001979`, median `0.006098`, mae `0.01738`
- 5d: sample `20`, hit `0.65`, avg `0.005935`, median `0.004641`, mae `0.020028`
- 10d: sample `20`, hit `0.55`, avg `0.000498`, median `0.016658`, mae `0.036832`
- 20d: sample `20`, hit `0.65`, avg `-0.000324`, median `0.025178`, mae `0.051296`
- 60d: sample `20`, hit `0.65`, avg `0.0222`, median `0.049972`, mae `0.056531`

### breadth_conflicted_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.5667`, avg `0.00427`, median `0.008733`, mae `0.024085`
- 5d: sample `60`, hit `0.6667`, avg `0.011741`, median `0.010572`, mae `0.027623`
- 10d: sample `60`, hit `0.6833`, avg `0.01513`, median `0.014392`, mae `0.038105`
- 20d: sample `60`, hit `0.5333`, avg `0.004472`, median `0.001287`, mae `0.052693`
- 60d: sample `60`, hit `0.6667`, avg `0.041065`, median `0.059797`, mae `0.085962`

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
- 3d: sample `60`, hit `0.5667`, avg `0.00427`, median `0.008733`, mae `0.024085`
- 5d: sample `60`, hit `0.6667`, avg `0.011741`, median `0.010572`, mae `0.027623`
- 10d: sample `60`, hit `0.6833`, avg `0.01513`, median `0.014392`, mae `0.038105`
- 20d: sample `60`, hit `0.5333`, avg `0.004472`, median `0.001287`, mae `0.052693`
- 60d: sample `60`, hit `0.6667`, avg `0.041065`, median `0.059797`, mae `0.085962`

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
- 3d: sample `20`, hit `0.55`, avg `0.001979`, median `0.006098`, mae `0.01738`
- 5d: sample `20`, hit `0.65`, avg `0.005935`, median `0.004641`, mae `0.020028`
- 10d: sample `20`, hit `0.55`, avg `0.000498`, median `0.016658`, mae `0.036832`
- 20d: sample `20`, hit `0.65`, avg `-0.000324`, median `0.025178`, mae `0.051296`
- 60d: sample `20`, hit `0.65`, avg `0.0222`, median `0.049972`, mae `0.056531`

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
- 3d: sample `80`, hit `0.5625`, avg `0.003697`, median `0.007328`, mae `0.022408`
- 5d: sample `80`, hit `0.6625`, avg `0.01029`, median `0.009093`, mae `0.025724`
- 10d: sample `80`, hit `0.65`, avg `0.011472`, median `0.014392`, mae `0.037787`
- 20d: sample `80`, hit `0.5625`, avg `0.003273`, median `0.006559`, mae `0.052344`
- 60d: sample `80`, hit `0.6625`, avg `0.036349`, median `0.055556`, mae `0.078604`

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
- 3d: sample `80`, hit `0.5625`, avg `0.003697`, median `0.007328`, mae `0.022408`
- 5d: sample `80`, hit `0.6625`, avg `0.01029`, median `0.009093`, mae `0.025724`
- 10d: sample `80`, hit `0.65`, avg `0.011472`, median `0.014392`, mae `0.037787`
- 20d: sample `80`, hit `0.5625`, avg `0.003273`, median `0.006559`, mae `0.052344`
- 60d: sample `80`, hit `0.6625`, avg `0.036349`, median `0.055556`, mae `0.078604`

- This report is not proof of alpha; it is a proxy check until forward-only samples mature.
- If strong/high-confirmation buckets do not beat weak/no-edge buckets, model confidence must remain capped.
- Forward completed samples are required before STRONG_EDGE or high-confidence buckets can be treated as validated.
- Breadth buckets remain not_enough_forward_samples until enough forward-only observations complete.
- Flow buckets are proxy-only until true fund-flow / positioning feeds are connected and forward validation matures.
