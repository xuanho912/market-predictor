# High Confidence Edge Report

Generated at: `2026-12-01T11:18:13.339724+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `232`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `232`, gate `stronger_evidence`
- 5d: completed `232`, gate `stronger_evidence`
- 10d: completed `232`, gate `stronger_evidence`
- 20d: completed `232`, gate `stronger_evidence`
- 60d: completed `232`, gate `stronger_evidence`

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
- 3d: sample `80`, hit `0.475`, avg `0.001469`, median `-0.002654`, mae `0.020033`
- 5d: sample `80`, hit `0.5`, avg `0.00117`, median `0.000415`, mae `0.023208`
- 10d: sample `80`, hit `0.475`, avg `0.007104`, median `-0.001676`, mae `0.028043`
- 20d: sample `80`, hit `0.525`, avg `0.009366`, median `0.007017`, mae `0.038926`
- 60d: sample `80`, hit `0.45`, avg `-0.000947`, median `-0.006198`, mae `0.08004`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.00378`, median `-0.002654`, mae `0.007884`
- 5d: sample `8`, hit `0.75`, avg `0.000795`, median `0.003402`, mae `0.004777`
- 10d: sample `8`, hit `0.25`, avg `-0.007622`, median `-0.004918`, mae `0.010015`
- 20d: sample `8`, hit `0.375`, avg `-0.011268`, median `-0.001813`, mae `0.035403`
- 60d: sample `8`, hit `0.0`, avg `-0.045654`, median `-0.046594`, mae `0.045654`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.00078`, median `-0.009383`, mae `0.019738`
- 5d: sample `8`, hit `0.5`, avg `-0.000311`, median `0.000415`, mae `0.019995`
- 10d: sample `8`, hit `0.25`, avg `-0.00107`, median `-0.010456`, mae `0.022536`
- 20d: sample `8`, hit `0.5`, avg `0.006544`, median `0.029103`, mae `0.03782`
- 60d: sample `8`, hit `0.5`, avg `0.000614`, median `0.015678`, mae `0.071206`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.00078, 'median_return': -0.009383, 'mean_absolute_return': 0.019738, 'max_adverse_excursion': -0.030499, 'max_favorable_excursion': 0.037129}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.000311, 'median_return': 0.000415, 'mean_absolute_return': 0.019995, 'max_adverse_excursion': -0.031628, 'max_favorable_excursion': 0.049393}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.00107, 'median_return': -0.010456, 'mean_absolute_return': 0.022536, 'max_adverse_excursion': -0.023505, 'max_favorable_excursion': 0.051606}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.006544, 'median_return': 0.029103, 'mean_absolute_return': 0.03782, 'max_adverse_excursion': -0.047316, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.000614, 'median_return': 0.015678, 'mean_absolute_return': 0.071206, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': 0.001719, 'median_return': -0.000285, 'mean_absolute_return': 0.020066, 'max_adverse_excursion': -0.057125, 'max_favorable_excursion': 0.071126}, '5d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': 0.001335, 'median_return': 0.000519, 'mean_absolute_return': 0.023565, 'max_adverse_excursion': -0.061828, 'max_favorable_excursion': 0.087795}, '10d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': 0.008013, 'median_return': 0.000197, 'mean_absolute_return': 0.028655, 'max_adverse_excursion': -0.065085, 'max_favorable_excursion': 0.13116}, '20d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.00968, 'median_return': 0.007017, 'mean_absolute_return': 0.039049, 'max_adverse_excursion': -0.087813, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': -0.001121, 'median_return': -0.006198, 'mean_absolute_return': 0.081021, 'max_adverse_excursion': -0.316659, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4}, '5d': {'sample_size': 80, 'hit_rate': 0.4}, '10d': {'sample_size': 80, 'hit_rate': 0.425}, '20d': {'sample_size': 80, 'hit_rate': 0.575}, '60d': {'sample_size': 80, 'hit_rate': 0.55}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_minus_secondary': -0.2, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_minus_secondary': -0.2, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_minus_secondary': 0.15, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.1, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.4, 'avg_return': -0.001974, 'median_return': -0.004565, 'mean_absolute_return': 0.01724, 'max_adverse_excursion': -0.042503, 'max_favorable_excursion': 0.038451}, '5d': {'sample_size': 60, 'hit_rate': 0.4167, 'avg_return': -0.00432, 'median_return': -0.004438, 'mean_absolute_return': 0.019651, 'max_adverse_excursion': -0.042713, 'max_favorable_excursion': 0.050365}, '10d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': 0.000507, 'median_return': -0.004918, 'mean_absolute_return': 0.022061, 'max_adverse_excursion': -0.055936, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.55, 'avg_return': 0.006707, 'median_return': 0.008871, 'mean_absolute_return': 0.034933, 'max_adverse_excursion': -0.059023, 'max_favorable_excursion': 0.101125}, '60d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': 0.003609, 'median_return': -0.006198, 'mean_absolute_return': 0.069001, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.186083}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.011798, 'median_return': 0.027337, 'mean_absolute_return': 0.028414, 'max_adverse_excursion': -0.057125, 'max_favorable_excursion': 0.071126}, '5d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.017642, 'median_return': 0.022362, 'mean_absolute_return': 0.03388, 'max_adverse_excursion': -0.061828, 'max_favorable_excursion': 0.087795}, '10d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.026895, 'median_return': 0.025681, 'mean_absolute_return': 0.04599, 'max_adverse_excursion': -0.065085, 'max_favorable_excursion': 0.13116}, '20d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': 0.017344, 'median_return': -0.003517, 'mean_absolute_return': 0.050905, 'max_adverse_excursion': -0.087813, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.014617, 'median_return': 0.003374, 'mean_absolute_return': 0.113155, 'max_adverse_excursion': -0.316659, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.4`, avg `-0.001974`, median `-0.004565`, mae `0.01724`
- 5d: sample `60`, hit `0.4167`, avg `-0.00432`, median `-0.004438`, mae `0.019651`
- 10d: sample `60`, hit `0.4333`, avg `0.000507`, median `-0.004918`, mae `0.022061`
- 20d: sample `60`, hit `0.55`, avg `0.006707`, median `0.008871`, mae `0.034933`
- 60d: sample `60`, hit `0.4333`, avg `0.003609`, median `-0.006198`, mae `0.069001`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.011798`, median `0.027337`, mae `0.028414`
- 5d: sample `20`, hit `0.75`, avg `0.017642`, median `0.022362`, mae `0.03388`
- 10d: sample `20`, hit `0.6`, avg `0.026895`, median `0.025681`, mae `0.04599`
- 20d: sample `20`, hit `0.45`, avg `0.017344`, median `-0.003517`, mae `0.050905`
- 60d: sample `20`, hit `0.5`, avg `-0.014617`, median `0.003374`, mae `0.113155`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.375`, avg `-0.001734`, median `-0.00581`, mae `0.016803`
- 5d: sample `40`, hit `0.4`, avg `-0.005542`, median `-0.003796`, mae `0.019352`
- 10d: sample `40`, hit `0.4`, avg `-0.000362`, median `-0.004918`, mae `0.01974`
- 20d: sample `40`, hit `0.6`, avg `0.010713`, median `0.012958`, mae `0.033784`
- 60d: sample `40`, hit `0.5`, avg `0.01686`, median `0.004409`, mae `0.061712`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.375`, avg `-0.001734`, median `-0.00581`, mae `0.016803`
- 5d: sample `40`, hit `0.4`, avg `-0.005542`, median `-0.003796`, mae `0.019352`
- 10d: sample `40`, hit `0.4`, avg `-0.000362`, median `-0.004918`, mae `0.01974`
- 20d: sample `40`, hit `0.6`, avg `0.010713`, median `0.012958`, mae `0.033784`
- 60d: sample `40`, hit `0.5`, avg `0.01686`, median `0.004409`, mae `0.061712`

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
- 3d: sample `20`, hit `0.7`, avg `0.011798`, median `0.027337`, mae `0.028414`
- 5d: sample `20`, hit `0.75`, avg `0.017642`, median `0.022362`, mae `0.03388`
- 10d: sample `20`, hit `0.6`, avg `0.026895`, median `0.025681`, mae `0.04599`
- 20d: sample `20`, hit `0.45`, avg `0.017344`, median `-0.003517`, mae `0.050905`
- 60d: sample `20`, hit `0.5`, avg `-0.014617`, median `0.003374`, mae `0.113155`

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
- 3d: sample `60`, hit `0.4`, avg `-0.001974`, median `-0.004565`, mae `0.01724`
- 5d: sample `60`, hit `0.4167`, avg `-0.00432`, median `-0.004438`, mae `0.019651`
- 10d: sample `60`, hit `0.4333`, avg `0.000507`, median `-0.004918`, mae `0.022061`
- 20d: sample `60`, hit `0.55`, avg `0.006707`, median `0.008871`, mae `0.034933`
- 60d: sample `60`, hit `0.4333`, avg `0.003609`, median `-0.006198`, mae `0.069001`

### surface_only_strength
- sample_size: `20`
- 3d: sample `20`, hit `0.7`, avg `0.011798`, median `0.027337`, mae `0.028414`
- 5d: sample `20`, hit `0.75`, avg `0.017642`, median `0.022362`, mae `0.03388`
- 10d: sample `20`, hit `0.6`, avg `0.026895`, median `0.025681`, mae `0.04599`
- 20d: sample `20`, hit `0.45`, avg `0.017344`, median `-0.003517`, mae `0.050905`
- 60d: sample `20`, hit `0.5`, avg `-0.014617`, median `0.003374`, mae `0.113155`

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
