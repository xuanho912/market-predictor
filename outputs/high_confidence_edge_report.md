# High Confidence Edge Report

Generated at: `2026-12-02T10:57:18.410101+00:00`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.3`, avg `-0.007829`, median `-0.010033`, mae `0.021836`
- 5d: sample `20`, hit `0.3`, avg `-0.014119`, median `-0.018175`, mae `0.023105`
- 10d: sample `20`, hit `0.1`, avg `-0.017723`, median `-0.017071`, mae `0.028537`
- 20d: sample `20`, hit `0.4`, avg `-0.006023`, median `-0.009122`, mae `0.044251`
- 60d: sample `20`, hit `0.5`, avg `0.005074`, median `0.024134`, mae `0.079337`

### NO_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### RISK_WARNING
- sample_size: `60`
- 3d: sample `60`, hit `0.4667`, avg `0.002389`, median `-0.001651`, mae `0.020547`
- 5d: sample `60`, hit `0.5333`, avg `0.001809`, median `0.003651`, mae `0.02556`
- 10d: sample `60`, hit `0.4167`, avg `0.002596`, median `-0.01051`, mae `0.03623`
- 20d: sample `60`, hit `0.5167`, avg `0.014716`, median `0.001125`, mae `0.050569`
- 60d: sample `60`, hit `0.5167`, avg `0.003944`, median `0.003374`, mae `0.100641`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `0.002435`, median `-0.003823`, mae `0.022314`
- 5d: sample `8`, hit `0.375`, avg `0.003928`, median `-0.004858`, mae `0.025053`
- 10d: sample `8`, hit `0.5`, avg `0.004578`, median `0.00078`, mae `0.037516`
- 20d: sample `8`, hit `0.5`, avg `0.011746`, median `0.013823`, mae `0.055273`
- 60d: sample `8`, hit `0.375`, avg `-0.024977`, median `-0.036478`, mae `0.113325`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `0.002435`, median `-0.003823`, mae `0.022314`
- 5d: sample `8`, hit `0.375`, avg `0.003928`, median `-0.004858`, mae `0.025053`
- 10d: sample `8`, hit `0.5`, avg `0.004578`, median `0.00078`, mae `0.037516`
- 20d: sample `8`, hit `0.5`, avg `0.011746`, median `0.013823`, mae `0.055273`
- 60d: sample `8`, hit `0.375`, avg `-0.024977`, median `-0.036478`, mae `0.113325`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.002435, 'median_return': -0.003823, 'mean_absolute_return': 0.022314, 'max_adverse_excursion': -0.03396, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.003928, 'median_return': -0.004858, 'mean_absolute_return': 0.025053, 'max_adverse_excursion': -0.027292, 'max_favorable_excursion': 0.061998}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.004578, 'median_return': 0.00078, 'mean_absolute_return': 0.037516, 'max_adverse_excursion': -0.044024, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.011746, 'median_return': 0.013823, 'mean_absolute_return': 0.055273, 'max_adverse_excursion': -0.053202, 'max_favorable_excursion': 0.101125}, '60d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.024977, 'median_return': -0.036478, 'mean_absolute_return': 0.113325, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.186083}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4306, 'avg_return': -0.000454, 'median_return': -0.004565, 'mean_absolute_return': 0.020709, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.002851, 'median_return': -0.000513, 'mean_absolute_return': 0.024935, 'max_adverse_excursion': -0.062419, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 72, 'hit_rate': 0.3194, 'avg_return': -0.003269, 'median_return': -0.013832, 'mean_absolute_return': 0.03395, 'max_adverse_excursion': -0.081978, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': 0.009285, 'median_return': -0.001062, 'mean_absolute_return': 0.048291, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.007472, 'median_return': 0.004409, 'mean_absolute_return': 0.093314, 'max_adverse_excursion': -0.239719, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.55}, '5d': {'sample_size': 80, 'hit_rate': 0.525}, '10d': {'sample_size': 80, 'hit_rate': 0.6875}, '20d': {'sample_size': 80, 'hit_rate': 0.5625}, '60d': {'sample_size': 80, 'hit_rate': 0.4875}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.1, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_minus_secondary': 0.05, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.6875, 'secondary_hit_rate': 0.3125, 'primary_minus_secondary': 0.375, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.125, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.3333, 'avg_return': -0.004756, 'median_return': -0.007923, 'mean_absolute_return': 0.019353, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 60, 'hit_rate': 0.4, 'avg_return': -0.007639, 'median_return': -0.00589, 'mean_absolute_return': 0.022382, 'max_adverse_excursion': -0.062419, 'max_favorable_excursion': 0.062512}, '10d': {'sample_size': 60, 'hit_rate': 0.2833, 'avg_return': -0.009404, 'median_return': -0.015783, 'mean_absolute_return': 0.031033, 'max_adverse_excursion': -0.081978, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.4833, 'avg_return': 0.004573, 'median_return': -0.001062, 'mean_absolute_return': 0.044241, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.117235}, '60d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': 0.004155, 'median_return': 0.002294, 'mean_absolute_return': 0.079525, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.195631}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.013606, 'median_return': 0.027337, 'mean_absolute_return': 0.025418, 'max_adverse_excursion': -0.035222, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.014223, 'median_return': 0.022362, 'mean_absolute_return': 0.032639, 'max_adverse_excursion': -0.053842, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.018276, 'median_return': 0.011598, 'mean_absolute_return': 0.044127, 'max_adverse_excursion': -0.065085, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.024405, 'median_return': 0.017416, 'mean_absolute_return': 0.063235, 'max_adverse_excursion': -0.095231, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.004441, 'median_return': 0.00464, 'mean_absolute_return': 0.142686, 'max_adverse_excursion': -0.239719, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.3333`, avg `-0.004756`, median `-0.007923`, mae `0.019353`
- 5d: sample `60`, hit `0.4`, avg `-0.007639`, median `-0.00589`, mae `0.022382`
- 10d: sample `60`, hit `0.2833`, avg `-0.009404`, median `-0.015783`, mae `0.031033`
- 20d: sample `60`, hit `0.4833`, avg `0.004573`, median `-0.001062`, mae `0.044241`
- 60d: sample `60`, hit `0.5`, avg `0.004155`, median `0.002294`, mae `0.079525`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.013606`, median `0.027337`, mae `0.025418`
- 5d: sample `20`, hit `0.7`, avg `0.014223`, median `0.022362`, mae `0.032639`
- 10d: sample `20`, hit `0.5`, avg `0.018276`, median `0.011598`, mae `0.044127`
- 20d: sample `20`, hit `0.5`, avg `0.024405`, median `0.017416`, mae `0.063235`
- 60d: sample `20`, hit `0.55`, avg `0.004441`, median `0.00464`, mae `0.142686`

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
- 3d: sample `20`, hit `0.7`, avg `0.013606`, median `0.027337`, mae `0.025418`
- 5d: sample `20`, hit `0.7`, avg `0.014223`, median `0.022362`, mae `0.032639`
- 10d: sample `20`, hit `0.5`, avg `0.018276`, median `0.011598`, mae `0.044127`
- 20d: sample `20`, hit `0.5`, avg `0.024405`, median `0.017416`, mae `0.063235`
- 60d: sample `20`, hit `0.55`, avg `0.004441`, median `0.00464`, mae `0.142686`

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
- 3d: sample `60`, hit `0.3333`, avg `-0.004756`, median `-0.007923`, mae `0.019353`
- 5d: sample `60`, hit `0.4`, avg `-0.007639`, median `-0.00589`, mae `0.022382`
- 10d: sample `60`, hit `0.2833`, avg `-0.009404`, median `-0.015783`, mae `0.031033`
- 20d: sample `60`, hit `0.4833`, avg `0.004573`, median `-0.001062`, mae `0.044241`
- 60d: sample `60`, hit `0.5`, avg `0.004155`, median `0.002294`, mae `0.079525`

### surface_only_strength
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.013606`, median `0.027337`, mae `0.025418`
- 5d: sample `20`, hit `0.7`, avg `0.014223`, median `0.022362`, mae `0.032639`
- 10d: sample `20`, hit `0.5`, avg `0.018276`, median `0.011598`, mae `0.044127`
- 20d: sample `20`, hit `0.5`, avg `0.024405`, median `0.017416`, mae `0.063235`
- 60d: sample `20`, hit `0.55`, avg `0.004441`, median `0.00464`, mae `0.142686`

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
