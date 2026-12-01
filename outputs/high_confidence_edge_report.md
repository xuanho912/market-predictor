# High Confidence Edge Report

Generated at: `2026-12-01T17:27:51.514162+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `236`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `236`, gate `stronger_evidence`
- 5d: completed `236`, gate `stronger_evidence`
- 10d: completed `236`, gate `stronger_evidence`
- 20d: completed `236`, gate `stronger_evidence`
- 60d: completed `236`, gate `stronger_evidence`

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
- 3d: sample `80`, hit `0.425`, avg `0.000441`, median `-0.004565`, mae `0.021476`
- 5d: sample `80`, hit `0.4625`, avg `-0.002242`, median `-0.004438`, mae `0.025215`
- 10d: sample `80`, hit `0.3375`, avg `-0.00276`, median `-0.013832`, mae `0.034658`
- 20d: sample `80`, hit `0.4875`, avg `0.008942`, median `-0.001062`, mae `0.049579`
- 60d: sample `80`, hit `0.525`, avg `0.006947`, median `0.004409`, mae `0.094815`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.005985`, median `0.011652`, mae `0.023097`
- 5d: sample `8`, hit `0.5`, avg `0.00828`, median `0.003559`, mae `0.023127`
- 10d: sample `8`, hit `0.625`, avg `0.013498`, median `0.001447`, mae `0.03543`
- 20d: sample `8`, hit `0.375`, avg `0.000237`, median `-0.005101`, mae `0.045039`
- 60d: sample `8`, hit `0.25`, avg `-0.053235`, median `-0.080041`, mae `0.113974`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.005985`, median `0.011652`, mae `0.023097`
- 5d: sample `8`, hit `0.5`, avg `0.00828`, median `0.003559`, mae `0.023127`
- 10d: sample `8`, hit `0.625`, avg `0.013498`, median `0.001447`, mae `0.03543`
- 20d: sample `8`, hit `0.375`, avg `0.000237`, median `-0.005101`, mae `0.045039`
- 60d: sample `8`, hit `0.25`, avg `-0.053235`, median `-0.080041`, mae `0.113974`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.005985, 'median_return': 0.011652, 'mean_absolute_return': 0.023097, 'max_adverse_excursion': -0.03396, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.00828, 'median_return': 0.003559, 'mean_absolute_return': 0.023127, 'max_adverse_excursion': -0.027292, 'max_favorable_excursion': 0.061998}, '10d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.013498, 'median_return': 0.001447, 'mean_absolute_return': 0.03543, 'max_adverse_excursion': -0.031826, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.000237, 'median_return': -0.005101, 'mean_absolute_return': 0.045039, 'max_adverse_excursion': -0.053202, 'max_favorable_excursion': 0.101125}, '60d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.053235, 'median_return': -0.080041, 'mean_absolute_return': 0.113974, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.186083}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4167, 'avg_return': -0.000175, 'median_return': -0.007311, 'mean_absolute_return': 0.021295, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': -0.003411, 'median_return': -0.004438, 'mean_absolute_return': 0.025447, 'max_adverse_excursion': -0.062419, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 72, 'hit_rate': 0.3056, 'avg_return': -0.004566, 'median_return': -0.014739, 'mean_absolute_return': 0.034573, 'max_adverse_excursion': -0.081978, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': 0.009909, 'median_return': 0.000245, 'mean_absolute_return': 0.050083, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 72, 'hit_rate': 0.5556, 'avg_return': 0.013633, 'median_return': 0.006294, 'mean_absolute_return': 0.092686, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.55}, '5d': {'sample_size': 80, 'hit_rate': 0.5375}, '10d': {'sample_size': 80, 'hit_rate': 0.6875}, '20d': {'sample_size': 80, 'hit_rate': 0.5625}, '60d': {'sample_size': 80, 'hit_rate': 0.475}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.1, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_minus_secondary': 0.075, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.6875, 'secondary_hit_rate': 0.3125, 'primary_minus_secondary': 0.375, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.125, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': -0.05, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.3333, 'avg_return': -0.004491, 'median_return': -0.007923, 'mean_absolute_return': 0.019619, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 60, 'hit_rate': 0.3833, 'avg_return': -0.007938, 'median_return': -0.007994, 'mean_absolute_return': 0.022533, 'max_adverse_excursion': -0.062419, 'max_favorable_excursion': 0.062512}, '10d': {'sample_size': 60, 'hit_rate': 0.2833, 'avg_return': -0.009822, 'median_return': -0.015783, 'mean_absolute_return': 0.031451, 'max_adverse_excursion': -0.081978, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.4833, 'avg_return': 0.004549, 'median_return': -0.001062, 'mean_absolute_return': 0.044265, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.117235}, '60d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': 0.006596, 'median_return': 0.004409, 'mean_absolute_return': 0.080044, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.195631}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.015235, 'median_return': 0.028679, 'mean_absolute_return': 0.027047, 'max_adverse_excursion': -0.035222, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.014846, 'median_return': 0.022362, 'mean_absolute_return': 0.033261, 'max_adverse_excursion': -0.053842, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.018428, 'median_return': 0.014632, 'mean_absolute_return': 0.044279, 'max_adverse_excursion': -0.065085, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.022121, 'median_return': 0.017416, 'mean_absolute_return': 0.065518, 'max_adverse_excursion': -0.095231, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.007998, 'median_return': 0.00464, 'mean_absolute_return': 0.139129, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.3333`, avg `-0.004491`, median `-0.007923`, mae `0.019619`
- 5d: sample `60`, hit `0.3833`, avg `-0.007938`, median `-0.007994`, mae `0.022533`
- 10d: sample `60`, hit `0.2833`, avg `-0.009822`, median `-0.015783`, mae `0.031451`
- 20d: sample `60`, hit `0.4833`, avg `0.004549`, median `-0.001062`, mae `0.044265`
- 60d: sample `60`, hit `0.5167`, avg `0.006596`, median `0.004409`, mae `0.080044`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.015235`, median `0.028679`, mae `0.027047`
- 5d: sample `20`, hit `0.7`, avg `0.014846`, median `0.022362`, mae `0.033261`
- 10d: sample `20`, hit `0.5`, avg `0.018428`, median `0.014632`, mae `0.044279`
- 20d: sample `20`, hit `0.5`, avg `0.022121`, median `0.017416`, mae `0.065518`
- 60d: sample `20`, hit `0.55`, avg `0.007998`, median `0.00464`, mae `0.139129`

### breadth_confirmed_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.45`, avg `0.001863`, median `-0.001651`, mae `0.017757`
- 5d: sample `20`, hit `0.5`, avg `0.002984`, median `0.003559`, mae `0.025564`
- 10d: sample `20`, hit `0.55`, avg `0.007572`, median `0.001447`, mae `0.038173`
- 20d: sample `20`, hit `0.6`, avg `0.027432`, median `0.030922`, mae `0.056337`
- 60d: sample `20`, hit `0.5`, avg `0.008182`, median `0.009227`, mae `0.104592`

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
- 3d: sample `20`, hit `0.45`, avg `0.001863`, median `-0.001651`, mae `0.017757`
- 5d: sample `20`, hit `0.5`, avg `0.002984`, median `0.003559`, mae `0.025564`
- 10d: sample `20`, hit `0.55`, avg `0.007572`, median `0.001447`, mae `0.038173`
- 20d: sample `20`, hit `0.6`, avg `0.027432`, median `0.030922`, mae `0.056337`
- 60d: sample `20`, hit `0.5`, avg `0.008182`, median `0.009227`, mae `0.104592`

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
- 3d: sample `20`, hit `0.7`, avg `0.015235`, median `0.028679`, mae `0.027047`
- 5d: sample `20`, hit `0.7`, avg `0.014846`, median `0.022362`, mae `0.033261`
- 10d: sample `20`, hit `0.5`, avg `0.018428`, median `0.014632`, mae `0.044279`
- 20d: sample `20`, hit `0.5`, avg `0.022121`, median `0.017416`, mae `0.065518`
- 60d: sample `20`, hit `0.55`, avg `0.007998`, median `0.00464`, mae `0.139129`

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
- 3d: sample `60`, hit `0.3333`, avg `-0.004491`, median `-0.007923`, mae `0.019619`
- 5d: sample `60`, hit `0.3833`, avg `-0.007938`, median `-0.007994`, mae `0.022533`
- 10d: sample `60`, hit `0.2833`, avg `-0.009822`, median `-0.015783`, mae `0.031451`
- 20d: sample `60`, hit `0.4833`, avg `0.004549`, median `-0.001062`, mae `0.044265`
- 60d: sample `60`, hit `0.5167`, avg `0.006596`, median `0.004409`, mae `0.080044`

### surface_only_strength
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.015235`, median `0.028679`, mae `0.027047`
- 5d: sample `20`, hit `0.7`, avg `0.014846`, median `0.022362`, mae `0.033261`
- 10d: sample `20`, hit `0.5`, avg `0.018428`, median `0.014632`, mae `0.044279`
- 20d: sample `20`, hit `0.5`, avg `0.022121`, median `0.017416`, mae `0.065518`
- 60d: sample `20`, hit `0.55`, avg `0.007998`, median `0.00464`, mae `0.139129`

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
