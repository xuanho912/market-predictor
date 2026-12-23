# High Confidence Edge Report

Generated at: `2026-12-23T07:38:36.193626+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `296`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `historical_proxy_supports_higher_confidence_but_forward_validation_required`

## Forward Sample Gates

- 3d: completed `296`, gate `stronger_evidence`
- 5d: completed `296`, gate `stronger_evidence`
- 10d: completed `296`, gate `stronger_evidence`
- 20d: completed `296`, gate `stronger_evidence`
- 60d: completed `296`, gate `stronger_evidence`

## By Edge Status

### STRONG_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.003903`, median `0.005848`, mae `0.018138`
- 5d: sample `20`, hit `0.55`, avg `0.002238`, median `0.002518`, mae `0.025717`
- 10d: sample `20`, hit `0.55`, avg `0.00913`, median `0.019314`, mae `0.040337`
- 20d: sample `20`, hit `0.75`, avg `0.031151`, median `0.031943`, mae `0.051716`
- 60d: sample `20`, hit `0.85`, avg `0.068014`, median `0.101481`, mae `0.101891`

### MODERATE_EDGE
- sample_size: `60`
- 3d: sample `60`, hit `0.8333`, avg `0.012472`, median `0.012813`, mae `0.018827`
- 5d: sample `60`, hit `0.7333`, avg `0.016164`, median `0.018242`, mae `0.024224`
- 10d: sample `60`, hit `0.7667`, avg `0.021329`, median `0.020119`, mae `0.034738`
- 20d: sample `60`, hit `0.9167`, avg `0.050698`, median `0.043456`, mae `0.057052`
- 60d: sample `60`, hit `0.9333`, avg `0.097159`, median `0.104438`, mae `0.105395`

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
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `1.0`, avg `0.020794`, median `0.022579`, mae `0.020794`
- 5d: sample `8`, hit `0.875`, avg `0.023467`, median `0.03199`, mae `0.025479`
- 10d: sample `8`, hit `1.0`, avg `0.031896`, median `0.041976`, mae `0.031896`
- 20d: sample `8`, hit `1.0`, avg `0.059807`, median `0.075995`, mae `0.059807`
- 60d: sample `8`, hit `1.0`, avg `0.095475`, median `0.095628`, mae `0.095475`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.625`, avg `0.008128`, median `0.01841`, mae `0.024591`
- 5d: sample `8`, hit `0.625`, avg `0.018833`, median `0.034246`, mae `0.035381`
- 10d: sample `8`, hit `0.75`, avg `0.040638`, median `0.051764`, mae `0.048681`
- 20d: sample `8`, hit `0.875`, avg `0.062941`, median `0.077493`, mae `0.066597`
- 60d: sample `8`, hit `0.875`, avg `0.092982`, median `0.128257`, mae `0.141744`

### confidence validation
- `{'strong_edge': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.003903, 'median_return': 0.005848, 'mean_absolute_return': 0.018138, 'max_adverse_excursion': -0.034906, 'max_favorable_excursion': 0.038041}, '5d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.002238, 'median_return': 0.002518, 'mean_absolute_return': 0.025717, 'max_adverse_excursion': -0.040291, 'max_favorable_excursion': 0.055415}, '10d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.00913, 'median_return': 0.019314, 'mean_absolute_return': 0.040337, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.031151, 'median_return': 0.031943, 'mean_absolute_return': 0.051716, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.101125}, '60d': {'sample_size': 20, 'hit_rate': 0.85, 'avg_return': 0.068014, 'median_return': 0.101481, 'mean_absolute_return': 0.101891, 'max_adverse_excursion': -0.195048, 'max_favorable_excursion': 0.186083}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.8333, 'avg_return': 0.012472, 'median_return': 0.012813, 'mean_absolute_return': 0.018827, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 60, 'hit_rate': 0.7333, 'avg_return': 0.016164, 'median_return': 0.018242, 'mean_absolute_return': 0.024224, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 60, 'hit_rate': 0.7667, 'avg_return': 0.021329, 'median_return': 0.020119, 'mean_absolute_return': 0.034738, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 60, 'hit_rate': 0.9167, 'avg_return': 0.050698, 'median_return': 0.043456, 'mean_absolute_return': 0.057052, 'max_adverse_excursion': -0.090558, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.9333, 'avg_return': 0.097159, 'median_return': 0.104438, 'mean_absolute_return': 0.105395, 'max_adverse_excursion': -0.15362, 'max_favorable_excursion': 0.232234}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.008128, 'median_return': 0.01841, 'mean_absolute_return': 0.024591, 'max_adverse_excursion': -0.031642, 'max_favorable_excursion': 0.038041}, '5d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.018833, 'median_return': 0.034246, 'mean_absolute_return': 0.035381, 'max_adverse_excursion': -0.034739, 'max_favorable_excursion': 0.055415}, '10d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.040638, 'median_return': 0.051764, 'mean_absolute_return': 0.048681, 'max_adverse_excursion': -0.019728, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.062941, 'median_return': 0.077493, 'mean_absolute_return': 0.066597, 'max_adverse_excursion': -0.014622, 'max_favorable_excursion': 0.101125}, '60d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.092982, 'median_return': 0.128257, 'mean_absolute_return': 0.141744, 'max_adverse_excursion': -0.195048, 'max_favorable_excursion': 0.186083}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.8194, 'avg_return': 0.010574, 'median_return': 0.011957, 'mean_absolute_return': 0.017995, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 72, 'hit_rate': 0.6944, 'avg_return': 0.011999, 'median_return': 0.012953, 'mean_absolute_return': 0.023399, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 72, 'hit_rate': 0.7083, 'avg_return': 0.015795, 'median_return': 0.01704, 'mean_absolute_return': 0.034744, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 72, 'hit_rate': 0.875, 'avg_return': 0.043908, 'median_return': 0.03801, 'mean_absolute_return': 0.054509, 'max_adverse_excursion': -0.090558, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.9167, 'avg_return': 0.089528, 'median_return': 0.099512, 'mean_absolute_return': 0.100383, 'max_adverse_excursion': -0.15362, 'max_favorable_excursion': 0.232234}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.8}, '5d': {'sample_size': 80, 'hit_rate': 0.6875}, '10d': {'sample_size': 80, 'hit_rate': 0.7125}, '20d': {'sample_size': 80, 'hit_rate': 0.875}, '60d': {'sample_size': 80, 'hit_rate': 0.9125}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.8, 'secondary_hit_rate': 0.8, 'primary_minus_secondary': 0.0, 'both_hit': 64, 'both_miss': 16}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.6875, 'secondary_hit_rate': 0.6875, 'primary_minus_secondary': 0.0, 'both_hit': 55, 'both_miss': 25}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.7125, 'secondary_hit_rate': 0.7125, 'primary_minus_secondary': 0.0, 'both_hit': 57, 'both_miss': 23}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.875, 'secondary_hit_rate': 0.875, 'primary_minus_secondary': 0.0, 'both_hit': 70, 'both_miss': 10}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.9125, 'secondary_hit_rate': 0.9125, 'primary_minus_secondary': 0.0, 'both_hit': 73, 'both_miss': 7}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.8, 'avg_return': 0.010734, 'median_return': 0.011482, 'mean_absolute_return': 0.021148, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 40, 'hit_rate': 0.65, 'avg_return': 0.012102, 'median_return': 0.014781, 'mean_absolute_return': 0.028455, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.02136, 'median_return': 0.02569, 'mean_absolute_return': 0.044936, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 40, 'hit_rate': 0.825, 'avg_return': 0.050086, 'median_return': 0.051541, 'mean_absolute_return': 0.064873, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.85, 'avg_return': 0.089361, 'median_return': 0.117092, 'mean_absolute_return': 0.117611, 'max_adverse_excursion': -0.195048, 'max_favorable_excursion': 0.232234}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.8, 'avg_return': 0.009926, 'median_return': 0.012355, 'mean_absolute_return': 0.016162, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.013263, 'median_return': 0.013852, 'mean_absolute_return': 0.020739, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.053457}, '10d': {'sample_size': 40, 'hit_rate': 0.75, 'avg_return': 0.015199, 'median_return': 0.013997, 'mean_absolute_return': 0.027339, 'max_adverse_excursion': -0.086745, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.925, 'avg_return': 0.041536, 'median_return': 0.039296, 'mean_absolute_return': 0.046563, 'max_adverse_excursion': -0.090558, 'max_favorable_excursion': 0.097919}, '60d': {'sample_size': 40, 'hit_rate': 0.975, 'avg_return': 0.090386, 'median_return': 0.096597, 'mean_absolute_return': 0.091426, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.7667`, avg `0.007918`, median `0.011414`, mae `0.01682`
- 5d: sample `60`, hit `0.6667`, avg `0.009588`, median `0.011604`, mae `0.022398`
- 10d: sample `60`, hit `0.6833`, avg `0.013176`, median `0.013997`, mae `0.031672`
- 20d: sample `60`, hit `0.8667`, avg `0.038074`, median `0.03801`, mae `0.048281`
- 60d: sample `60`, hit `0.9333`, avg `0.082929`, median `0.096597`, mae `0.094915`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.017565`, median `0.022448`, mae `0.024158`
- 5d: sample `20`, hit `0.75`, avg `0.021965`, median `0.025024`, mae `0.031193`
- 10d: sample `20`, hit `0.8`, avg `0.03359`, median `0.046055`, mae `0.049535`
- 20d: sample `20`, hit `0.9`, avg `0.069022`, median `0.058246`, mae `0.078029`
- 60d: sample `20`, hit `0.85`, avg `0.110707`, median `0.147287`, mae `0.133332`

### breadth_confirmed_bounce_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.7667`, avg `0.007918`, median `0.011414`, mae `0.01682`
- 5d: sample `60`, hit `0.6667`, avg `0.009588`, median `0.011604`, mae `0.022398`
- 10d: sample `60`, hit `0.6833`, avg `0.013176`, median `0.013997`, mae `0.031672`
- 20d: sample `60`, hit `0.8667`, avg `0.038074`, median `0.03801`, mae `0.048281`
- 60d: sample `60`, hit `0.9333`, avg `0.082929`, median `0.096597`, mae `0.094915`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.017565`, median `0.022448`, mae `0.024158`
- 5d: sample `20`, hit `0.75`, avg `0.021965`, median `0.025024`, mae `0.031193`
- 10d: sample `20`, hit `0.8`, avg `0.03359`, median `0.046055`, mae `0.049535`
- 20d: sample `20`, hit `0.9`, avg `0.069022`, median `0.058246`, mae `0.078029`
- 60d: sample `20`, hit `0.85`, avg `0.110707`, median `0.147287`, mae `0.133332`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.017565`, median `0.022448`, mae `0.024158`
- 5d: sample `20`, hit `0.75`, avg `0.021965`, median `0.025024`, mae `0.031193`
- 10d: sample `20`, hit `0.8`, avg `0.03359`, median `0.046055`, mae `0.049535`
- 20d: sample `20`, hit `0.9`, avg `0.069022`, median `0.058246`, mae `0.078029`
- 60d: sample `20`, hit `0.85`, avg `0.110707`, median `0.147287`, mae `0.133332`

### bounce_with_breadth_support
- sample_size: `60`
- 3d: sample `60`, hit `0.7667`, avg `0.007918`, median `0.011414`, mae `0.01682`
- 5d: sample `60`, hit `0.6667`, avg `0.009588`, median `0.011604`, mae `0.022398`
- 10d: sample `60`, hit `0.6833`, avg `0.013176`, median `0.013997`, mae `0.031672`
- 20d: sample `60`, hit `0.8667`, avg `0.038074`, median `0.03801`, mae `0.048281`
- 60d: sample `60`, hit `0.9333`, avg `0.082929`, median `0.096597`, mae `0.094915`

### bounce_without_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.017565`, median `0.022448`, mae `0.024158`
- 5d: sample `20`, hit `0.75`, avg `0.021965`, median `0.025024`, mae `0.031193`
- 10d: sample `20`, hit `0.8`, avg `0.03359`, median `0.046055`, mae `0.049535`
- 20d: sample `20`, hit `0.9`, avg `0.069022`, median `0.058246`, mae `0.078029`
- 60d: sample `20`, hit `0.85`, avg `0.110707`, median `0.147287`, mae `0.133332`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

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
- sample_size: `60`
- 3d: sample `60`, hit `0.8333`, avg `0.012472`, median `0.012813`, mae `0.018827`
- 5d: sample `60`, hit `0.7333`, avg `0.016164`, median `0.018242`, mae `0.024224`
- 10d: sample `60`, hit `0.7667`, avg `0.021329`, median `0.020119`, mae `0.034738`
- 20d: sample `60`, hit `0.9167`, avg `0.050698`, median `0.043456`, mae `0.057052`
- 60d: sample `60`, hit `0.9333`, avg `0.097159`, median `0.104438`, mae `0.105395`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `60`
- 3d: sample `60`, hit `0.8333`, avg `0.012472`, median `0.012813`, mae `0.018827`
- 5d: sample `60`, hit `0.7333`, avg `0.016164`, median `0.018242`, mae `0.024224`
- 10d: sample `60`, hit `0.7667`, avg `0.021329`, median `0.020119`, mae `0.034738`
- 20d: sample `60`, hit `0.9167`, avg `0.050698`, median `0.043456`, mae `0.057052`
- 60d: sample `60`, hit `0.9333`, avg `0.097159`, median `0.104438`, mae `0.105395`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.8`, avg `0.01033`, median `0.012272`, mae `0.018655`
- 5d: sample `80`, hit `0.6875`, avg `0.012682`, median `0.013852`, mae `0.024597`
- 10d: sample `80`, hit `0.7125`, avg `0.018279`, median `0.019314`, mae `0.036137`
- 20d: sample `80`, hit `0.875`, avg `0.045811`, median `0.04151`, mae `0.055718`
- 60d: sample `80`, hit `0.9125`, avg `0.089873`, median `0.101481`, mae `0.104519`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.8`, avg `0.01033`, median `0.012272`, mae `0.018655`
- 5d: sample `80`, hit `0.6875`, avg `0.012682`, median `0.013852`, mae `0.024597`
- 10d: sample `80`, hit `0.7125`, avg `0.018279`, median `0.019314`, mae `0.036137`
- 20d: sample `80`, hit `0.875`, avg `0.045811`, median `0.04151`, mae `0.055718`
- 60d: sample `80`, hit `0.9125`, avg `0.089873`, median `0.101481`, mae `0.104519`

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
