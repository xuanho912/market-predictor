# High Confidence Edge Report

Generated at: `2026-12-17T23:44:27.023317+00:00`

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
- 3d: sample `80`, hit `0.3625`, avg `-0.00449`, median `-0.00581`, mae `0.014837`
- 5d: sample `80`, hit `0.3625`, avg `-0.008413`, median `-0.006798`, mae `0.01838`
- 10d: sample `80`, hit `0.4875`, avg `-0.001752`, median `-0.001703`, mae `0.021562`
- 20d: sample `80`, hit `0.6125`, avg `0.007891`, median `0.017416`, mae `0.038418`
- 60d: sample `80`, hit `0.65`, avg `0.024326`, median `0.060438`, mae `0.082597`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.125`, avg `-0.015434`, median `-0.009362`, mae `0.016532`
- 5d: sample `8`, hit `0.0`, avg `-0.021361`, median `-0.018136`, mae `0.021361`
- 10d: sample `8`, hit `0.5`, avg `-0.004642`, median `0.002478`, mae `0.011838`
- 20d: sample `8`, hit `0.875`, avg `0.012536`, median `0.011528`, mae `0.018053`
- 60d: sample `8`, hit `1.0`, avg `0.064681`, median `0.078453`, mae `0.064681`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.002398`, median `-0.000261`, mae `0.010936`
- 5d: sample `8`, hit `0.625`, avg `0.008374`, median `0.008734`, mae `0.014314`
- 10d: sample `8`, hit `0.75`, avg `0.006459`, median `0.018699`, mae `0.021822`
- 20d: sample `8`, hit `0.625`, avg `0.017494`, median `0.053822`, mae `0.04259`
- 60d: sample `8`, hit `0.625`, avg `0.050645`, median `0.115618`, mae `0.105025`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.002398, 'median_return': -0.000261, 'mean_absolute_return': 0.010936, 'max_adverse_excursion': -0.029185, 'max_favorable_excursion': 0.020211}, '5d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.008374, 'median_return': 0.008734, 'mean_absolute_return': 0.014314, 'max_adverse_excursion': -0.018521, 'max_favorable_excursion': 0.032128}, '10d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.006459, 'median_return': 0.018699, 'mean_absolute_return': 0.021822, 'max_adverse_excursion': -0.032623, 'max_favorable_excursion': 0.033164}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.017494, 'median_return': 0.053822, 'mean_absolute_return': 0.04259, 'max_adverse_excursion': -0.044361, 'max_favorable_excursion': 0.069105}, '60d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.050645, 'median_return': 0.115618, 'mean_absolute_return': 0.105025, 'max_adverse_excursion': -0.118502, 'max_favorable_excursion': 0.152478}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.3611, 'avg_return': -0.004722, 'median_return': -0.006441, 'mean_absolute_return': 0.015271, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.036604}, '5d': {'sample_size': 72, 'hit_rate': 0.3333, 'avg_return': -0.010279, 'median_return': -0.010729, 'mean_absolute_return': 0.018832, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.044159}, '10d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': -0.002664, 'median_return': -0.002253, 'mean_absolute_return': 0.021534, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.078661}, '20d': {'sample_size': 72, 'hit_rate': 0.6111, 'avg_return': 0.006824, 'median_return': 0.017416, 'mean_absolute_return': 0.037954, 'max_adverse_excursion': -0.127299, 'max_favorable_excursion': 0.089385}, '60d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.021402, 'median_return': 0.058024, 'mean_absolute_return': 0.080105, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.214651}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4625}, '5d': {'sample_size': 80, 'hit_rate': 0.4625}, '10d': {'sample_size': 80, 'hit_rate': 0.5375}, '20d': {'sample_size': 80, 'hit_rate': 0.5375}, '60d': {'sample_size': 80, 'hit_rate': 0.55}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.075, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.075, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_minus_secondary': 0.075, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_minus_secondary': 0.075, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.1, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.325, 'avg_return': -0.004874, 'median_return': -0.004566, 'mean_absolute_return': 0.011701, 'max_adverse_excursion': -0.036555, 'max_favorable_excursion': 0.023395}, '5d': {'sample_size': 40, 'hit_rate': 0.325, 'avg_return': -0.008721, 'median_return': -0.009403, 'mean_absolute_return': 0.017488, 'max_adverse_excursion': -0.044779, 'max_favorable_excursion': 0.032128}, '10d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': -0.002656, 'median_return': 0.002478, 'mean_absolute_return': 0.020969, 'max_adverse_excursion': -0.062204, 'max_favorable_excursion': 0.041004}, '20d': {'sample_size': 40, 'hit_rate': 0.65, 'avg_return': 0.008971, 'median_return': 0.016364, 'mean_absolute_return': 0.035574, 'max_adverse_excursion': -0.127299, 'max_favorable_excursion': 0.071921}, '60d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.040658, 'median_return': 0.064124, 'mean_absolute_return': 0.077816, 'max_adverse_excursion': -0.118502, 'max_favorable_excursion': 0.167676}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.4, 'avg_return': -0.004105, 'median_return': -0.00581, 'mean_absolute_return': 0.017973, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.036604}, '5d': {'sample_size': 40, 'hit_rate': 0.4, 'avg_return': -0.008106, 'median_return': -0.004438, 'mean_absolute_return': 0.019272, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.044159}, '10d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.000848, 'median_return': -0.00174, 'mean_absolute_return': 0.022156, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.078661}, '20d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.006811, 'median_return': 0.017719, 'mean_absolute_return': 0.041261, 'max_adverse_excursion': -0.095231, 'max_favorable_excursion': 0.089385}, '60d': {'sample_size': 40, 'hit_rate': 0.6, 'avg_return': 0.007994, 'median_return': 0.043431, 'mean_absolute_return': 0.087378, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.214651}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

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
- 3d: sample `60`, hit `0.3667`, avg `-0.004687`, median `-0.00581`, mae `0.015848`
- 5d: sample `60`, hit `0.35`, avg `-0.009514`, median `-0.007346`, mae `0.017955`
- 10d: sample `60`, hit `0.4833`, avg `-0.001438`, median `-0.001703`, mae `0.019199`
- 20d: sample `60`, hit `0.6333`, avg `0.010001`, median `0.017974`, mae `0.035871`
- 60d: sample `60`, hit `0.6667`, avg `0.022116`, median `0.058024`, mae `0.078967`

### breadth_confirmed_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.3`, avg `-0.005851`, median `-0.004566`, mae `0.011598`
- 5d: sample `20`, hit `0.25`, avg `-0.012329`, median `-0.015413`, mae `0.015321`
- 10d: sample `20`, hit `0.55`, avg `-0.002619`, median `0.002478`, mae `0.013287`
- 20d: sample `20`, hit `0.75`, avg `0.01638`, median `0.02604`, mae `0.025091`
- 60d: sample `20`, hit `0.8`, avg `0.050361`, median `0.063683`, mae `0.062146`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.325`, avg `-0.004874`, median `-0.004566`, mae `0.011701`
- 5d: sample `40`, hit `0.325`, avg `-0.008721`, median `-0.009403`, mae `0.017488`
- 10d: sample `40`, hit `0.525`, avg `-0.002656`, median `0.002478`, mae `0.020969`
- 20d: sample `40`, hit `0.65`, avg `0.008971`, median `0.016364`, mae `0.035574`
- 60d: sample `40`, hit `0.7`, avg `0.040658`, median `0.064124`, mae `0.077816`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `40`
- 3d: sample `40`, hit `0.4`, avg `-0.004105`, median `-0.00581`, mae `0.017973`
- 5d: sample `40`, hit `0.4`, avg `-0.008106`, median `-0.004438`, mae `0.019272`
- 10d: sample `40`, hit `0.45`, avg `-0.000848`, median `-0.00174`, mae `0.022156`
- 20d: sample `40`, hit `0.575`, avg `0.006811`, median `0.017719`, mae `0.041261`
- 60d: sample `40`, hit `0.6`, avg `0.007994`, median `0.043431`, mae `0.087378`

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
- 3d: sample `40`, hit `0.4`, avg `-0.004105`, median `-0.00581`, mae `0.017973`
- 5d: sample `40`, hit `0.4`, avg `-0.008106`, median `-0.004438`, mae `0.019272`
- 10d: sample `40`, hit `0.45`, avg `-0.000848`, median `-0.00174`, mae `0.022156`
- 20d: sample `40`, hit `0.575`, avg `0.006811`, median `0.017719`, mae `0.041261`
- 60d: sample `40`, hit `0.6`, avg `0.007994`, median `0.043431`, mae `0.087378`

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
- 3d: sample `80`, hit `0.3625`, avg `-0.00449`, median `-0.00581`, mae `0.014837`
- 5d: sample `80`, hit `0.3625`, avg `-0.008413`, median `-0.006798`, mae `0.01838`
- 10d: sample `80`, hit `0.4875`, avg `-0.001752`, median `-0.001703`, mae `0.021562`
- 20d: sample `80`, hit `0.6125`, avg `0.007891`, median `0.017416`, mae `0.038418`
- 60d: sample `80`, hit `0.65`, avg `0.024326`, median `0.060438`, mae `0.082597`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `40`
- 3d: sample `40`, hit `0.325`, avg `-0.004874`, median `-0.004566`, mae `0.011701`
- 5d: sample `40`, hit `0.325`, avg `-0.008721`, median `-0.009403`, mae `0.017488`
- 10d: sample `40`, hit `0.525`, avg `-0.002656`, median `0.002478`, mae `0.020969`
- 20d: sample `40`, hit `0.65`, avg `0.008971`, median `0.016364`, mae `0.035574`
- 60d: sample `40`, hit `0.7`, avg `0.040658`, median `0.064124`, mae `0.077816`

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
