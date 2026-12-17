# High Confidence Edge Report

Generated at: `2026-12-17T17:57:39.199158+00:00`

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
- 3d: sample `80`, hit `0.3375`, avg `-0.005496`, median `-0.006202`, mae `0.015132`
- 5d: sample `80`, hit `0.3625`, avg `-0.008739`, median `-0.007346`, mae `0.018616`
- 10d: sample `80`, hit `0.5`, avg `-0.001102`, median `0.000197`, mae `0.021066`
- 20d: sample `80`, hit `0.6125`, avg `0.008359`, median `0.016364`, mae `0.038903`
- 60d: sample `80`, hit `0.65`, avg `0.028343`, median `0.062737`, mae `0.087662`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.002398`, median `-0.000261`, mae `0.010936`
- 5d: sample `8`, hit `0.625`, avg `0.008374`, median `0.008734`, mae `0.014314`
- 10d: sample `8`, hit `0.75`, avg `0.006459`, median `0.018699`, mae `0.021822`
- 20d: sample `8`, hit `0.625`, avg `0.017494`, median `0.053822`, mae `0.04259`
- 60d: sample `8`, hit `0.625`, avg `0.050645`, median `0.115618`, mae `0.105025`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.002398`, median `-0.000261`, mae `0.010936`
- 5d: sample `8`, hit `0.625`, avg `0.008374`, median `0.008734`, mae `0.014314`
- 10d: sample `8`, hit `0.75`, avg `0.006459`, median `0.018699`, mae `0.021822`
- 20d: sample `8`, hit `0.625`, avg `0.017494`, median `0.053822`, mae `0.04259`
- 60d: sample `8`, hit `0.625`, avg `0.050645`, median `0.115618`, mae `0.105025`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.002398, 'median_return': -0.000261, 'mean_absolute_return': 0.010936, 'max_adverse_excursion': -0.029185, 'max_favorable_excursion': 0.020211}, '5d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.008374, 'median_return': 0.008734, 'mean_absolute_return': 0.014314, 'max_adverse_excursion': -0.018521, 'max_favorable_excursion': 0.032128}, '10d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.006459, 'median_return': 0.018699, 'mean_absolute_return': 0.021822, 'max_adverse_excursion': -0.032623, 'max_favorable_excursion': 0.033164}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.017494, 'median_return': 0.053822, 'mean_absolute_return': 0.04259, 'max_adverse_excursion': -0.044361, 'max_favorable_excursion': 0.069105}, '60d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.050645, 'median_return': 0.115618, 'mean_absolute_return': 0.105025, 'max_adverse_excursion': -0.118502, 'max_favorable_excursion': 0.152478}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.3333, 'avg_return': -0.00584, 'median_return': -0.007311, 'mean_absolute_return': 0.015598, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.036604}, '5d': {'sample_size': 72, 'hit_rate': 0.3333, 'avg_return': -0.010641, 'median_return': -0.010729, 'mean_absolute_return': 0.019094, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.044159}, '10d': {'sample_size': 72, 'hit_rate': 0.4722, 'avg_return': -0.001942, 'median_return': -0.001703, 'mean_absolute_return': 0.020982, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.078661}, '20d': {'sample_size': 72, 'hit_rate': 0.6111, 'avg_return': 0.007344, 'median_return': 0.016364, 'mean_absolute_return': 0.038493, 'max_adverse_excursion': -0.127299, 'max_favorable_excursion': 0.089385}, '60d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.025865, 'median_return': 0.062004, 'mean_absolute_return': 0.085733, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.214651}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.5875}, '5d': {'sample_size': 80, 'hit_rate': 0.5875}, '10d': {'sample_size': 80, 'hit_rate': 0.5}, '20d': {'sample_size': 80, 'hit_rate': 0.4125}, '60d': {'sample_size': 80, 'hit_rate': 0.4}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_minus_secondary': 0.175, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_minus_secondary': 0.175, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_minus_secondary': 0.0, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.5875, 'primary_minus_secondary': -0.175, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_minus_secondary': -0.2, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.3, 'avg_return': -0.006253, 'median_return': -0.004566, 'mean_absolute_return': 0.011952, 'max_adverse_excursion': -0.039293, 'max_favorable_excursion': 0.020686}, '5d': {'sample_size': 40, 'hit_rate': 0.3, 'avg_return': -0.009383, 'median_return': -0.009403, 'mean_absolute_return': 0.017751, 'max_adverse_excursion': -0.044779, 'max_favorable_excursion': 0.032128}, '10d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': -0.002706, 'median_return': 0.002478, 'mean_absolute_return': 0.020324, 'max_adverse_excursion': -0.062204, 'max_favorable_excursion': 0.036066}, '20d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.010468, 'median_return': 0.016364, 'mean_absolute_return': 0.036649, 'max_adverse_excursion': -0.127299, 'max_favorable_excursion': 0.071921}, '60d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.046956, 'median_return': 0.067462, 'mean_absolute_return': 0.083804, 'max_adverse_excursion': -0.118502, 'max_favorable_excursion': 0.173052}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.375, 'avg_return': -0.00474, 'median_return': -0.009383, 'mean_absolute_return': 0.018312, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.036604}, '5d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.008096, 'median_return': -0.004438, 'mean_absolute_return': 0.01948, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.044159}, '10d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': 0.000503, 'median_return': -0.001703, 'mean_absolute_return': 0.021807, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.078661}, '20d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.00625, 'median_return': 0.017416, 'mean_absolute_return': 0.041156, 'max_adverse_excursion': -0.095231, 'max_favorable_excursion': 0.089385}, '60d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.009731, 'median_return': 0.036637, 'mean_absolute_return': 0.09152, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.214651}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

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
- 3d: sample `60`, hit `0.3333`, avg `-0.005523`, median `-0.007311`, mae `0.015735`
- 5d: sample `60`, hit `0.35`, avg `-0.009775`, median `-0.008099`, mae `0.018095`
- 10d: sample `60`, hit `0.5`, avg `-0.000407`, median `0.000197`, mae `0.018702`
- 20d: sample `60`, hit `0.6333`, avg `0.009998`, median `0.017719`, mae `0.035891`
- 60d: sample `60`, hit `0.6667`, avg `0.026136`, median `0.062004`, mae `0.084384`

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
- 3d: sample `20`, hit `0.35`, avg `-0.005416`, median `-0.004565`, mae `0.013322`
- 5d: sample `20`, hit `0.4`, avg `-0.005633`, median `-0.003585`, mae `0.020176`
- 10d: sample `20`, hit `0.5`, avg `-0.003187`, median `0.004924`, mae `0.028157`
- 20d: sample `20`, hit `0.55`, avg `0.003442`, median `0.014692`, mae `0.047938`
- 60d: sample `20`, hit `0.6`, avg `0.034964`, median `0.067462`, mae `0.097495`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `60`
- 3d: sample `60`, hit `0.3333`, avg `-0.005523`, median `-0.007311`, mae `0.015735`
- 5d: sample `60`, hit `0.35`, avg `-0.009775`, median `-0.008099`, mae `0.018095`
- 10d: sample `60`, hit `0.5`, avg `-0.000407`, median `0.000197`, mae `0.018702`
- 20d: sample `60`, hit `0.6333`, avg `0.009998`, median `0.017719`, mae `0.035891`
- 60d: sample `60`, hit `0.6667`, avg `0.026136`, median `0.062004`, mae `0.084384`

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
- 3d: sample `40`, hit `0.375`, avg `-0.00474`, median `-0.009383`, mae `0.018312`
- 5d: sample `40`, hit `0.425`, avg `-0.008096`, median `-0.004438`, mae `0.01948`
- 10d: sample `40`, hit `0.475`, avg `0.000503`, median `-0.001703`, mae `0.021807`
- 20d: sample `40`, hit `0.55`, avg `0.00625`, median `0.017416`, mae `0.041156`
- 60d: sample `40`, hit `0.575`, avg `0.009731`, median `0.036637`, mae `0.09152`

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
- sample_size: `60`
- 3d: sample `60`, hit `0.3667`, avg `-0.004965`, median `-0.006202`, mae `0.016648`
- 5d: sample `60`, hit `0.4167`, avg `-0.007275`, median `-0.004438`, mae `0.019712`
- 10d: sample `60`, hit `0.4833`, avg `-0.000727`, median `-0.001703`, mae `0.023924`
- 20d: sample `60`, hit `0.55`, avg `0.005314`, median `0.014692`, mae `0.043417`
- 60d: sample `60`, hit `0.5833`, avg `0.018142`, median `0.05488`, mae `0.093512`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `20`
- 3d: sample `20`, hit `0.35`, avg `-0.005416`, median `-0.004565`, mae `0.013322`
- 5d: sample `20`, hit `0.4`, avg `-0.005633`, median `-0.003585`, mae `0.020176`
- 10d: sample `20`, hit `0.5`, avg `-0.003187`, median `0.004924`, mae `0.028157`
- 20d: sample `20`, hit `0.55`, avg `0.003442`, median `0.014692`, mae `0.047938`
- 60d: sample `20`, hit `0.6`, avg `0.034964`, median `0.067462`, mae `0.097495`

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
