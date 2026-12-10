# High Confidence Edge Report

Generated at: `2026-12-10T15:26:26.961131+00:00`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.2`, avg `-0.00814`, median `-0.009362`, mae `0.016973`
- 5d: sample `20`, hit `0.2`, avg `-0.011638`, median `-0.015413`, mae `0.019718`
- 10d: sample `20`, hit `0.5`, avg `-0.000894`, median `0.000197`, mae `0.018211`
- 20d: sample `20`, hit `0.7`, avg `0.011259`, median `0.012394`, mae `0.01928`
- 60d: sample `20`, hit `0.8`, avg `0.042957`, median `0.063683`, mae `0.058399`

### NO_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### RISK_WARNING
- sample_size: `60`
- 3d: sample `60`, hit `0.4833`, avg `0.001991`, median `-0.000756`, mae `0.022361`
- 5d: sample `60`, hit `0.5167`, avg `0.002254`, median `0.000989`, mae `0.025755`
- 10d: sample `60`, hit `0.55`, avg `0.009365`, median `0.006053`, mae `0.028786`
- 20d: sample `60`, hit `0.5167`, avg `0.007238`, median `0.001285`, mae `0.035491`
- 60d: sample `60`, hit `0.5833`, avg `0.036125`, median `0.066779`, mae `0.074493`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.125`, avg `-0.01159`, median `-0.009499`, mae `0.013419`
- 5d: sample `8`, hit `0.25`, avg `-0.010996`, median `-0.013733`, mae `0.017805`
- 10d: sample `8`, hit `0.5`, avg `-0.001297`, median `0.002478`, mae `0.027037`
- 20d: sample `8`, hit `0.75`, avg `0.011033`, median `0.014932`, mae `0.019163`
- 60d: sample `8`, hit `0.75`, avg `0.035204`, median `0.063683`, mae `0.056241`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.0`, avg `-0.016386`, median `-0.010094`, mae `0.016386`
- 5d: sample `8`, hit `0.125`, avg `-0.018551`, median `-0.021344`, mae `0.023554`
- 10d: sample `8`, hit `0.375`, avg `0.00016`, median `-0.00174`, mae `0.018335`
- 20d: sample `8`, hit `0.125`, avg `-0.015755`, median `-0.012229`, mae `0.021957`
- 60d: sample `8`, hit `0.375`, avg `0.003545`, median `-0.007199`, mae `0.051473`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.0, 'avg_return': -0.016386, 'median_return': -0.010094, 'mean_absolute_return': 0.016386, 'max_adverse_excursion': -0.03272, 'max_favorable_excursion': -0.000756}, '5d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.018551, 'median_return': -0.021344, 'mean_absolute_return': 0.023554, 'max_adverse_excursion': -0.042713, 'max_favorable_excursion': 0.020014}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.00016, 'median_return': -0.00174, 'mean_absolute_return': 0.018335, 'max_adverse_excursion': -0.049389, 'max_favorable_excursion': 0.059136}, '20d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.015755, 'median_return': -0.012229, 'mean_absolute_return': 0.021957, 'max_adverse_excursion': -0.047796, 'max_favorable_excursion': 0.024811}, '60d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.003545, 'median_return': -0.007199, 'mean_absolute_return': 0.051473, 'max_adverse_excursion': -0.058342, 'max_favorable_excursion': 0.074055}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': 0.001219, 'median_return': -0.004507, 'mean_absolute_return': 0.021528, 'max_adverse_excursion': -0.047619, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.4722, 'avg_return': 0.000707, 'median_return': -0.003879, 'mean_absolute_return': 0.024323, 'max_adverse_excursion': -0.075435, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 72, 'hit_rate': 0.5556, 'avg_return': 0.007538, 'median_return': 0.005477, 'mean_absolute_return': 0.02701, 'max_adverse_excursion': -0.088606, 'max_favorable_excursion': 0.107737}, '20d': {'sample_size': 72, 'hit_rate': 0.6111, 'avg_return': 0.01091, 'median_return': 0.011528, 'mean_absolute_return': 0.032492, 'max_adverse_excursion': -0.098675, 'max_favorable_excursion': 0.100651}, '60d': {'sample_size': 72, 'hit_rate': 0.6667, 'avg_return': 0.041643, 'median_return': 0.066779, 'mean_absolute_return': 0.07258, 'max_adverse_excursion': -0.200412, 'max_favorable_excursion': 0.164619}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.5875}, '5d': {'sample_size': 80, 'hit_rate': 0.55}, '10d': {'sample_size': 80, 'hit_rate': 0.45}, '20d': {'sample_size': 80, 'hit_rate': 0.4375}, '60d': {'sample_size': 80, 'hit_rate': 0.3625}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_minus_secondary': 0.175, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.1125, 'both_hit': 0, 'both_miss': 1}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.0875, 'both_hit': 0, 'both_miss': 1}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.125, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_minus_secondary': -0.275, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.35, 'avg_return': -0.003589, 'median_return': -0.007923, 'mean_absolute_return': 0.019183, 'max_adverse_excursion': -0.047619, 'max_favorable_excursion': 0.052736}, '5d': {'sample_size': 40, 'hit_rate': 0.35, 'avg_return': -0.008415, 'median_return': -0.013733, 'mean_absolute_return': 0.021212, 'max_adverse_excursion': -0.075435, 'max_favorable_excursion': 0.04253}, '10d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.002371, 'median_return': -0.002253, 'mean_absolute_return': 0.024177, 'max_adverse_excursion': -0.088606, 'max_favorable_excursion': 0.065706}, '20d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.017385, 'median_return': 0.016764, 'mean_absolute_return': 0.027921, 'max_adverse_excursion': -0.071567, 'max_favorable_excursion': 0.094221}, '60d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.050475, 'median_return': 0.066779, 'mean_absolute_return': 0.06613, 'max_adverse_excursion': -0.053675, 'max_favorable_excursion': 0.164619}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': 0.002506, 'median_return': -0.000756, 'mean_absolute_return': 0.022845, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': 0.005977, 'median_return': 0.002223, 'mean_absolute_return': 0.027279, 'max_adverse_excursion': -0.043916, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 40, 'hit_rate': 0.625, 'avg_return': 0.015971, 'median_return': 0.013222, 'mean_absolute_return': 0.028108, 'max_adverse_excursion': -0.049389, 'max_favorable_excursion': 0.107737}, '20d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.000898, 'median_return': -0.005905, 'mean_absolute_return': 0.034956, 'max_adverse_excursion': -0.098675, 'max_favorable_excursion': 0.100651}, '60d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.025191, 'median_return': 0.055556, 'mean_absolute_return': 0.074808, 'max_adverse_excursion': -0.200412, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.2`, avg `-0.00814`, median `-0.009362`, mae `0.016973`
- 5d: sample `20`, hit `0.2`, avg `-0.011638`, median `-0.015413`, mae `0.019718`
- 10d: sample `20`, hit `0.5`, avg `-0.000894`, median `0.000197`, mae `0.018211`
- 20d: sample `20`, hit `0.7`, avg `0.011259`, median `0.012394`, mae `0.01928`
- 60d: sample `20`, hit `0.8`, avg `0.042957`, median `0.063683`, mae `0.058399`

### breadth_conflicted_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.4833`, avg `0.001991`, median `-0.000756`, mae `0.022361`
- 5d: sample `60`, hit `0.5167`, avg `0.002254`, median `0.000989`, mae `0.025755`
- 10d: sample `60`, hit `0.55`, avg `0.009365`, median `0.006053`, mae `0.028786`
- 20d: sample `60`, hit `0.5167`, avg `0.007238`, median `0.001285`, mae `0.035491`
- 60d: sample `60`, hit `0.5833`, avg `0.036125`, median `0.066779`, mae `0.074493`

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
- 3d: sample `60`, hit `0.4833`, avg `0.001991`, median `-0.000756`, mae `0.022361`
- 5d: sample `60`, hit `0.5167`, avg `0.002254`, median `0.000989`, mae `0.025755`
- 10d: sample `60`, hit `0.55`, avg `0.009365`, median `0.006053`, mae `0.028786`
- 20d: sample `60`, hit `0.5167`, avg `0.007238`, median `0.001285`, mae `0.035491`
- 60d: sample `60`, hit `0.5833`, avg `0.036125`, median `0.066779`, mae `0.074493`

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
- 3d: sample `20`, hit `0.2`, avg `-0.00814`, median `-0.009362`, mae `0.016973`
- 5d: sample `20`, hit `0.2`, avg `-0.011638`, median `-0.015413`, mae `0.019718`
- 10d: sample `20`, hit `0.5`, avg `-0.000894`, median `0.000197`, mae `0.018211`
- 20d: sample `20`, hit `0.7`, avg `0.011259`, median `0.012394`, mae `0.01928`
- 60d: sample `20`, hit `0.8`, avg `0.042957`, median `0.063683`, mae `0.058399`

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
- 3d: sample `80`, hit `0.4125`, avg `-0.000542`, median `-0.005064`, mae `0.021014`
- 5d: sample `80`, hit `0.4375`, avg `-0.001219`, median `-0.006798`, mae `0.024246`
- 10d: sample `80`, hit `0.5375`, avg `0.0068`, median `0.004768`, mae `0.026142`
- 20d: sample `80`, hit `0.5625`, avg `0.008243`, median `0.006559`, mae `0.031438`
- 60d: sample `80`, hit `0.6375`, avg `0.037833`, median `0.063683`, mae `0.070469`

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
- 3d: sample `80`, hit `0.4125`, avg `-0.000542`, median `-0.005064`, mae `0.021014`
- 5d: sample `80`, hit `0.4375`, avg `-0.001219`, median `-0.006798`, mae `0.024246`
- 10d: sample `80`, hit `0.5375`, avg `0.0068`, median `0.004768`, mae `0.026142`
- 20d: sample `80`, hit `0.5625`, avg `0.008243`, median `0.006559`, mae `0.031438`
- 60d: sample `80`, hit `0.6375`, avg `0.037833`, median `0.063683`, mae `0.070469`

- This report is not proof of alpha; it is a proxy check until forward-only samples mature.
- If strong/high-confirmation buckets do not beat weak/no-edge buckets, model confidence must remain capped.
- Forward completed samples are required before STRONG_EDGE or high-confidence buckets can be treated as validated.
- Breadth buckets remain not_enough_forward_samples until enough forward-only observations complete.
- Flow buckets are proxy-only until true fund-flow / positioning feeds are connected and forward validation matures.
