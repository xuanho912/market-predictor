# High Confidence Edge Report

Generated at: `2026-12-23T03:16:04.154520+00:00`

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
- 3d: sample `20`, hit `0.5`, avg `-0.001202`, median `0.000701`, mae `0.019467`
- 5d: sample `20`, hit `0.4`, avg `-0.002335`, median `-0.015482`, mae `0.02736`
- 10d: sample `20`, hit `0.55`, avg `0.006243`, median `0.021778`, mae `0.045743`
- 20d: sample `20`, hit `0.5`, avg `0.012949`, median `0.009812`, mae `0.060317`
- 60d: sample `20`, hit `0.55`, avg `0.031837`, median `0.064124`, mae `0.090746`

### MODERATE_EDGE
- sample_size: `60`
- 3d: sample `60`, hit `0.8833`, avg `0.015374`, median `0.017982`, mae `0.020301`
- 5d: sample `60`, hit `0.8167`, avg `0.0199`, median `0.020343`, mae `0.025606`
- 10d: sample `60`, hit `0.8167`, avg `0.0274`, median `0.023034`, mae `0.038932`
- 20d: sample `60`, hit `0.8833`, avg `0.052188`, median `0.048825`, mae `0.059907`
- 60d: sample `60`, hit `0.95`, avg `0.106592`, median `0.111345`, mae `0.109706`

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
- 3d: sample `8`, hit `0.75`, avg `0.012253`, median `0.022579`, mae `0.023042`
- 5d: sample `8`, hit `0.75`, avg `0.015861`, median `0.03199`, mae `0.027998`
- 10d: sample `8`, hit `0.75`, avg `0.02506`, median `0.041976`, mae `0.034186`
- 20d: sample `8`, hit `1.0`, avg `0.06703`, median `0.076296`, mae `0.06703`
- 60d: sample `8`, hit `1.0`, avg `0.105115`, median `0.099719`, mae `0.105115`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.625`, avg `-0.001424`, median `0.004287`, mae `0.018512`
- 5d: sample `8`, hit `0.375`, avg `-0.007694`, median `-0.015482`, mae `0.021292`
- 10d: sample `8`, hit `0.5`, avg `-0.012673`, median `0.02569`, mae `0.051067`
- 20d: sample `8`, hit `0.5`, avg `0.001735`, median `0.009812`, mae `0.059752`
- 60d: sample `8`, hit `0.625`, avg `0.02911`, median `0.064286`, mae `0.087374`

### confidence validation
- `{'strong_edge': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.001202, 'median_return': 0.000701, 'mean_absolute_return': 0.019467, 'max_adverse_excursion': -0.034906, 'max_favorable_excursion': 0.038041}, '5d': {'sample_size': 20, 'hit_rate': 0.4, 'avg_return': -0.002335, 'median_return': -0.015482, 'mean_absolute_return': 0.02736, 'max_adverse_excursion': -0.040291, 'max_favorable_excursion': 0.055415}, '10d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.006243, 'median_return': 0.021778, 'mean_absolute_return': 0.045743, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': 0.012949, 'median_return': 0.009812, 'mean_absolute_return': 0.060317, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.101125}, '60d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.031837, 'median_return': 0.064124, 'mean_absolute_return': 0.090746, 'max_adverse_excursion': -0.101583, 'max_favorable_excursion': 0.186083}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.8833, 'avg_return': 0.015374, 'median_return': 0.017982, 'mean_absolute_return': 0.020301, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 60, 'hit_rate': 0.8167, 'avg_return': 0.0199, 'median_return': 0.020343, 'mean_absolute_return': 0.025606, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 60, 'hit_rate': 0.8167, 'avg_return': 0.0274, 'median_return': 0.023034, 'mean_absolute_return': 0.038932, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 60, 'hit_rate': 0.8833, 'avg_return': 0.052188, 'median_return': 0.048825, 'mean_absolute_return': 0.059907, 'max_adverse_excursion': -0.090558, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.95, 'avg_return': 0.106592, 'median_return': 0.111345, 'mean_absolute_return': 0.109706, 'max_adverse_excursion': -0.069897, 'max_favorable_excursion': 0.258847}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': -0.001424, 'median_return': 0.004287, 'mean_absolute_return': 0.018512, 'max_adverse_excursion': -0.034906, 'max_favorable_excursion': 0.025806}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.007694, 'median_return': -0.015482, 'mean_absolute_return': 0.021292, 'max_adverse_excursion': -0.039432, 'max_favorable_excursion': 0.030501}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.012673, 'median_return': 0.02569, 'mean_absolute_return': 0.051067, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.051764}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.001735, 'median_return': 0.009812, 'mean_absolute_return': 0.059752, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.088538}, '60d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.02911, 'median_return': 0.064286, 'mean_absolute_return': 0.087374, 'max_adverse_excursion': -0.091144, 'max_favorable_excursion': 0.135457}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.8056, 'avg_return': 0.012636, 'median_return': 0.01766, 'mean_absolute_return': 0.020268, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 72, 'hit_rate': 0.75, 'avg_return': 0.016789, 'median_return': 0.018242, 'mean_absolute_return': 0.026572, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 72, 'hit_rate': 0.7778, 'avg_return': 0.025976, 'median_return': 0.021778, 'mean_absolute_return': 0.039476, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.8194, 'avg_return': 0.046895, 'median_return': 0.048825, 'mean_absolute_return': 0.060038, 'max_adverse_excursion': -0.090558, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.875, 'avg_return': 0.094435, 'median_return': 0.10629, 'mean_absolute_return': 0.106921, 'max_adverse_excursion': -0.101583, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.7875}, '5d': {'sample_size': 80, 'hit_rate': 0.7125}, '10d': {'sample_size': 80, 'hit_rate': 0.75}, '20d': {'sample_size': 80, 'hit_rate': 0.7875}, '60d': {'sample_size': 80, 'hit_rate': 0.85}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.7875, 'secondary_hit_rate': 0.7875, 'primary_minus_secondary': 0.0, 'both_hit': 63, 'both_miss': 17}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.7125, 'secondary_hit_rate': 0.7125, 'primary_minus_secondary': 0.0, 'both_hit': 57, 'both_miss': 23}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.75, 'secondary_hit_rate': 0.75, 'primary_minus_secondary': 0.0, 'both_hit': 60, 'both_miss': 20}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.7875, 'secondary_hit_rate': 0.7875, 'primary_minus_secondary': 0.0, 'both_hit': 63, 'both_miss': 17}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.85, 'secondary_hit_rate': 0.85, 'primary_minus_secondary': 0.0, 'both_hit': 68, 'both_miss': 12}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.95, 'avg_return': 0.022841, 'median_return': 0.027969, 'mean_absolute_return': 0.02781, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 20, 'hit_rate': 0.95, 'avg_return': 0.029632, 'median_return': 0.029711, 'mean_absolute_return': 0.033839, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 20, 'hit_rate': 0.9, 'avg_return': 0.049695, 'median_return': 0.067569, 'mean_absolute_return': 0.06555, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 20, 'hit_rate': 0.9, 'avg_return': 0.082258, 'median_return': 0.091224, 'mean_absolute_return': 0.091265, 'max_adverse_excursion': -0.078831, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 20, 'hit_rate': 0.9, 'avg_return': 0.135423, 'median_return': 0.162638, 'mean_absolute_return': 0.142686, 'max_adverse_excursion': -0.069897, 'max_favorable_excursion': 0.258847}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.7333, 'avg_return': 0.00736, 'median_return': 0.011957, 'mean_absolute_return': 0.01752, 'max_adverse_excursion': -0.034906, 'max_favorable_excursion': 0.038041}, '5d': {'sample_size': 60, 'hit_rate': 0.6333, 'avg_return': 0.009244, 'median_return': 0.012091, 'mean_absolute_return': 0.023446, 'max_adverse_excursion': -0.040291, 'max_favorable_excursion': 0.055415}, '10d': {'sample_size': 60, 'hit_rate': 0.7, 'avg_return': 0.012917, 'median_return': 0.013997, 'mean_absolute_return': 0.03233, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.75, 'avg_return': 0.029085, 'median_return': 0.033597, 'mean_absolute_return': 0.049591, 'max_adverse_excursion': -0.090558, 'max_favorable_excursion': 0.101125}, '60d': {'sample_size': 60, 'hit_rate': 0.8333, 'avg_return': 0.072063, 'median_return': 0.095628, 'mean_absolute_return': 0.092393, 'max_adverse_excursion': -0.101583, 'max_favorable_excursion': 0.186083}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.7333`, avg `0.00736`, median `0.011957`, mae `0.01752`
- 5d: sample `60`, hit `0.6333`, avg `0.009244`, median `0.012091`, mae `0.023446`
- 10d: sample `60`, hit `0.7`, avg `0.012917`, median `0.013997`, mae `0.03233`
- 20d: sample `60`, hit `0.75`, avg `0.029085`, median `0.033597`, mae `0.049591`
- 60d: sample `60`, hit `0.8333`, avg `0.072063`, median `0.095628`, mae `0.092393`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.95`, avg `0.022841`, median `0.027969`, mae `0.02781`
- 5d: sample `20`, hit `0.95`, avg `0.029632`, median `0.029711`, mae `0.033839`
- 10d: sample `20`, hit `0.9`, avg `0.049695`, median `0.067569`, mae `0.06555`
- 20d: sample `20`, hit `0.9`, avg `0.082258`, median `0.091224`, mae `0.091265`
- 60d: sample `20`, hit `0.9`, avg `0.135423`, median `0.162638`, mae `0.142686`

### breadth_confirmed_bounce_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.7333`, avg `0.00736`, median `0.011957`, mae `0.01752`
- 5d: sample `60`, hit `0.6333`, avg `0.009244`, median `0.012091`, mae `0.023446`
- 10d: sample `60`, hit `0.7`, avg `0.012917`, median `0.013997`, mae `0.03233`
- 20d: sample `60`, hit `0.75`, avg `0.029085`, median `0.033597`, mae `0.049591`
- 60d: sample `60`, hit `0.8333`, avg `0.072063`, median `0.095628`, mae `0.092393`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.95`, avg `0.022841`, median `0.027969`, mae `0.02781`
- 5d: sample `20`, hit `0.95`, avg `0.029632`, median `0.029711`, mae `0.033839`
- 10d: sample `20`, hit `0.9`, avg `0.049695`, median `0.067569`, mae `0.06555`
- 20d: sample `20`, hit `0.9`, avg `0.082258`, median `0.091224`, mae `0.091265`
- 60d: sample `20`, hit `0.9`, avg `0.135423`, median `0.162638`, mae `0.142686`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.95`, avg `0.022841`, median `0.027969`, mae `0.02781`
- 5d: sample `20`, hit `0.95`, avg `0.029632`, median `0.029711`, mae `0.033839`
- 10d: sample `20`, hit `0.9`, avg `0.049695`, median `0.067569`, mae `0.06555`
- 20d: sample `20`, hit `0.9`, avg `0.082258`, median `0.091224`, mae `0.091265`
- 60d: sample `20`, hit `0.9`, avg `0.135423`, median `0.162638`, mae `0.142686`

### bounce_with_breadth_support
- sample_size: `60`
- 3d: sample `60`, hit `0.7333`, avg `0.00736`, median `0.011957`, mae `0.01752`
- 5d: sample `60`, hit `0.6333`, avg `0.009244`, median `0.012091`, mae `0.023446`
- 10d: sample `60`, hit `0.7`, avg `0.012917`, median `0.013997`, mae `0.03233`
- 20d: sample `60`, hit `0.75`, avg `0.029085`, median `0.033597`, mae `0.049591`
- 60d: sample `60`, hit `0.8333`, avg `0.072063`, median `0.095628`, mae `0.092393`

### bounce_without_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.95`, avg `0.022841`, median `0.027969`, mae `0.02781`
- 5d: sample `20`, hit `0.95`, avg `0.029632`, median `0.029711`, mae `0.033839`
- 10d: sample `20`, hit `0.9`, avg `0.049695`, median `0.067569`, mae `0.06555`
- 20d: sample `20`, hit `0.9`, avg `0.082258`, median `0.091224`, mae `0.091265`
- 60d: sample `20`, hit `0.9`, avg `0.135423`, median `0.162638`, mae `0.142686`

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
- 3d: sample `60`, hit `0.8833`, avg `0.015374`, median `0.017982`, mae `0.020301`
- 5d: sample `60`, hit `0.8167`, avg `0.0199`, median `0.020343`, mae `0.025606`
- 10d: sample `60`, hit `0.8167`, avg `0.0274`, median `0.023034`, mae `0.038932`
- 20d: sample `60`, hit `0.8833`, avg `0.052188`, median `0.048825`, mae `0.059907`
- 60d: sample `60`, hit `0.95`, avg `0.106592`, median `0.111345`, mae `0.109706`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `60`
- 3d: sample `60`, hit `0.8833`, avg `0.015374`, median `0.017982`, mae `0.020301`
- 5d: sample `60`, hit `0.8167`, avg `0.0199`, median `0.020343`, mae `0.025606`
- 10d: sample `60`, hit `0.8167`, avg `0.0274`, median `0.023034`, mae `0.038932`
- 20d: sample `60`, hit `0.8833`, avg `0.052188`, median `0.048825`, mae `0.059907`
- 60d: sample `60`, hit `0.95`, avg `0.106592`, median `0.111345`, mae `0.109706`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.7875`, avg `0.01123`, median `0.014926`, mae `0.020092`
- 5d: sample `80`, hit `0.7125`, avg `0.014341`, median `0.016468`, mae `0.026044`
- 10d: sample `80`, hit `0.75`, avg `0.022111`, median `0.021778`, mae `0.040635`
- 20d: sample `80`, hit `0.7875`, avg `0.042379`, median `0.043456`, mae `0.060009`
- 60d: sample `80`, hit `0.85`, avg `0.087903`, median `0.099838`, mae `0.104966`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.7875`, avg `0.01123`, median `0.014926`, mae `0.020092`
- 5d: sample `80`, hit `0.7125`, avg `0.014341`, median `0.016468`, mae `0.026044`
- 10d: sample `80`, hit `0.75`, avg `0.022111`, median `0.021778`, mae `0.040635`
- 20d: sample `80`, hit `0.7875`, avg `0.042379`, median `0.043456`, mae `0.060009`
- 60d: sample `80`, hit `0.85`, avg `0.087903`, median `0.099838`, mae `0.104966`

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
