# High Confidence Edge Report

Generated at: `2026-12-18T02:20:42.827759+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `284`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `284`, gate `stronger_evidence`
- 5d: completed `284`, gate `stronger_evidence`
- 10d: completed `284`, gate `stronger_evidence`
- 20d: completed `284`, gate `stronger_evidence`
- 60d: completed `284`, gate `stronger_evidence`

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
- 3d: sample `80`, hit `0.5875`, avg `0.005048`, median `0.007418`, mae `0.020029`
- 5d: sample `80`, hit `0.5`, avg `0.003617`, median `0.000548`, mae `0.024607`
- 10d: sample `80`, hit `0.475`, avg `0.000194`, median `-0.00304`, mae `0.044194`
- 20d: sample `80`, hit `0.65`, avg `0.020384`, median `0.029103`, mae `0.058027`
- 60d: sample `80`, hit `0.925`, avg `0.090944`, median `0.092194`, mae `0.099092`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.005093`, median `0.003066`, mae `0.021134`
- 5d: sample `8`, hit `0.5`, avg `-0.000966`, median `0.000548`, mae `0.023223`
- 10d: sample `8`, hit `0.5`, avg `0.007294`, median `0.031928`, mae `0.036492`
- 20d: sample `8`, hit `0.625`, avg `0.018983`, median `0.043749`, mae `0.052591`
- 60d: sample `8`, hit `0.875`, avg `0.076947`, median `0.114016`, mae `0.102342`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.005093`, median `0.003066`, mae `0.021134`
- 5d: sample `8`, hit `0.5`, avg `-0.000966`, median `0.000548`, mae `0.023223`
- 10d: sample `8`, hit `0.5`, avg `0.007294`, median `0.031928`, mae `0.036492`
- 20d: sample `8`, hit `0.625`, avg `0.018983`, median `0.043749`, mae `0.052591`
- 60d: sample `8`, hit `0.875`, avg `0.076947`, median `0.114016`, mae `0.102342`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.005093, 'median_return': 0.003066, 'mean_absolute_return': 0.021134, 'max_adverse_excursion': -0.027576, 'max_favorable_excursion': 0.049473}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.000966, 'median_return': 0.000548, 'mean_absolute_return': 0.023223, 'max_adverse_excursion': -0.040291, 'max_favorable_excursion': 0.050402}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.007294, 'median_return': 0.031928, 'mean_absolute_return': 0.036492, 'max_adverse_excursion': -0.058014, 'max_favorable_excursion': 0.065859}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.018983, 'median_return': 0.043749, 'mean_absolute_return': 0.052591, 'max_adverse_excursion': -0.050073, 'max_favorable_excursion': 0.088538}, '60d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.076947, 'median_return': 0.114016, 'mean_absolute_return': 0.102342, 'max_adverse_excursion': -0.101583, 'max_favorable_excursion': 0.139575}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5972, 'avg_return': 0.005043, 'median_return': 0.008174, 'mean_absolute_return': 0.019907, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.044418}, '5d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': 0.004126, 'median_return': 0.000906, 'mean_absolute_return': 0.02476, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.4722, 'avg_return': -0.000595, 'median_return': -0.004602, 'mean_absolute_return': 0.04505, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.02054, 'median_return': 0.029103, 'mean_absolute_return': 0.058631, 'max_adverse_excursion': -0.122656, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.9306, 'avg_return': 0.0925, 'median_return': 0.090399, 'mean_absolute_return': 0.098731, 'max_adverse_excursion': -0.12057, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4375}, '5d': {'sample_size': 80, 'hit_rate': 0.45}, '10d': {'sample_size': 80, 'hit_rate': 0.5}, '20d': {'sample_size': 80, 'hit_rate': 0.4}, '60d': {'sample_size': 80, 'hit_rate': 0.275}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.125, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.1, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_minus_secondary': 0.0, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_minus_secondary': -0.2, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.275, 'secondary_hit_rate': 0.725, 'primary_minus_secondary': -0.45, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.6333, 'avg_return': 0.006385, 'median_return': 0.008833, 'mean_absolute_return': 0.020942, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.049473}, '5d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': 0.006286, 'median_return': 0.002462, 'mean_absolute_return': 0.024581, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': 0.003328, 'median_return': 0.005356, 'mean_absolute_return': 0.046976, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 60, 'hit_rate': 0.6667, 'avg_return': 0.025094, 'median_return': 0.029348, 'mean_absolute_return': 0.058064, 'max_adverse_excursion': -0.103293, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.9167, 'avg_return': 0.094492, 'median_return': 0.100324, 'mean_absolute_return': 0.105017, 'max_adverse_excursion': -0.12057, 'max_favorable_excursion': 0.258847}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': 0.001036, 'median_return': -0.001299, 'mean_absolute_return': 0.017291, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.037129}, '5d': {'sample_size': 20, 'hit_rate': 0.4, 'avg_return': -0.004393, 'median_return': -0.014752, 'mean_absolute_return': 0.024684, 'max_adverse_excursion': -0.039725, 'max_favorable_excursion': 0.049393}, '10d': {'sample_size': 20, 'hit_rate': 0.3, 'avg_return': -0.009209, 'median_return': -0.009359, 'mean_absolute_return': 0.035849, 'max_adverse_excursion': -0.104082, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.006254, 'median_return': 0.029103, 'mean_absolute_return': 0.057916, 'max_adverse_excursion': -0.122656, 'max_favorable_excursion': 0.092742}, '60d': {'sample_size': 20, 'hit_rate': 0.95, 'avg_return': 0.080302, 'median_return': 0.084301, 'mean_absolute_return': 0.081317, 'max_adverse_excursion': -0.010153, 'max_favorable_excursion': 0.156899}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.6`, avg `0.006949`, median `0.008174`, mae `0.019713`
- 5d: sample `60`, hit `0.5333`, avg `0.006192`, median `0.002574`, mae `0.025282`
- 10d: sample `60`, hit `0.4833`, avg `0.003815`, median `-0.0004`, mae `0.04488`
- 20d: sample `60`, hit `0.6667`, avg `0.025014`, median `0.033704`, mae `0.061235`
- 60d: sample `60`, hit `0.9333`, avg `0.095749`, median `0.092194`, mae `0.099208`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `-0.000657`, median `0.003066`, mae `0.020978`
- 5d: sample `20`, hit `0.4`, avg `-0.004108`, median `-0.012276`, mae `0.022581`
- 10d: sample `20`, hit `0.45`, avg `-0.010668`, median `-0.00304`, mae `0.042138`
- 20d: sample `20`, hit `0.6`, avg `0.006495`, median `0.02259`, mae `0.048402`
- 60d: sample `20`, hit `0.9`, avg `0.076529`, median `0.104804`, mae `0.098744`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `60`
- 3d: sample `60`, hit `0.6`, avg `0.006949`, median `0.008174`, mae `0.019713`
- 5d: sample `60`, hit `0.5333`, avg `0.006192`, median `0.002574`, mae `0.025282`
- 10d: sample `60`, hit `0.4833`, avg `0.003815`, median `-0.0004`, mae `0.04488`
- 20d: sample `60`, hit `0.6667`, avg `0.025014`, median `0.033704`, mae `0.061235`
- 60d: sample `60`, hit `0.9333`, avg `0.095749`, median `0.092194`, mae `0.099208`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.675`, avg `0.011591`, median `0.013019`, mae `0.022614`
- 5d: sample `40`, hit `0.65`, avg `0.011707`, median `0.012365`, mae `0.029587`
- 10d: sample `40`, hit `0.575`, avg `0.014859`, median `0.024004`, mae `0.051675`
- 20d: sample `40`, hit `0.725`, avg `0.037156`, median `0.052345`, mae `0.073006`
- 60d: sample `40`, hit `0.975`, avg `0.11695`, median `0.121434`, mae `0.117458`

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
- sample_size: `80`
- 3d: sample `80`, hit `0.5875`, avg `0.005048`, median `0.007418`, mae `0.020029`
- 5d: sample `80`, hit `0.5`, avg `0.003617`, median `0.000548`, mae `0.024607`
- 10d: sample `80`, hit `0.475`, avg `0.000194`, median `-0.00304`, mae `0.044194`
- 20d: sample `80`, hit `0.65`, avg `0.020384`, median `0.029103`, mae `0.058027`
- 60d: sample `80`, hit `0.925`, avg `0.090944`, median `0.092194`, mae `0.099092`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `-0.000657`, median `0.003066`, mae `0.020978`
- 5d: sample `20`, hit `0.4`, avg `-0.004108`, median `-0.012276`, mae `0.022581`
- 10d: sample `20`, hit `0.45`, avg `-0.010668`, median `-0.00304`, mae `0.042138`
- 20d: sample `20`, hit `0.6`, avg `0.006495`, median `0.02259`, mae `0.048402`
- 60d: sample `20`, hit `0.9`, avg `0.076529`, median `0.104804`, mae `0.098744`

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
