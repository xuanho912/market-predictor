# High Confidence Edge Report

Generated at: `2026-12-17T10:34:26.400201+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `280`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `280`, gate `stronger_evidence`
- 5d: completed `280`, gate `stronger_evidence`
- 10d: completed `280`, gate `stronger_evidence`
- 20d: completed `280`, gate `stronger_evidence`
- 60d: completed `280`, gate `stronger_evidence`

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
- 3d: sample `80`, hit `0.5125`, avg `0.000879`, median `0.002087`, mae `0.019885`
- 5d: sample `80`, hit `0.5375`, avg `0.005929`, median `0.003435`, mae `0.024993`
- 10d: sample `80`, hit `0.6`, avg `0.010765`, median `0.006881`, mae `0.027766`
- 20d: sample `80`, hit `0.65`, avg `0.007848`, median `0.016584`, mae `0.043752`
- 60d: sample `80`, hit `0.825`, avg `0.04368`, median `0.069376`, mae `0.090281`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.002494`, median `0.013761`, mae `0.017739`
- 5d: sample `8`, hit `0.5`, avg `0.004526`, median `0.001392`, mae `0.02322`
- 10d: sample `8`, hit `0.5`, avg `0.007823`, median `0.004306`, mae `0.021324`
- 20d: sample `8`, hit `0.75`, avg `0.013168`, median `0.031569`, mae `0.049476`
- 60d: sample `8`, hit `0.875`, avg `0.03834`, median `0.068384`, mae `0.123553`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.002494`, median `0.013761`, mae `0.017739`
- 5d: sample `8`, hit `0.5`, avg `0.004526`, median `0.001392`, mae `0.02322`
- 10d: sample `8`, hit `0.5`, avg `0.007823`, median `0.004306`, mae `0.021324`
- 20d: sample `8`, hit `0.75`, avg `0.013168`, median `0.031569`, mae `0.049476`
- 60d: sample `8`, hit `0.875`, avg `0.03834`, median `0.068384`, mae `0.123553`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.002494, 'median_return': 0.013761, 'mean_absolute_return': 0.017739, 'max_adverse_excursion': -0.038862, 'max_favorable_excursion': 0.037271}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.004526, 'median_return': 0.001392, 'mean_absolute_return': 0.02322, 'max_adverse_excursion': -0.036795, 'max_favorable_excursion': 0.048352}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.007823, 'median_return': 0.004306, 'mean_absolute_return': 0.021324, 'max_adverse_excursion': -0.02736, 'max_favorable_excursion': 0.058718}, '20d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.013168, 'median_return': 0.031569, 'mean_absolute_return': 0.049476, 'max_adverse_excursion': -0.114731, 'max_favorable_excursion': 0.08386}, '60d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.03834, 'median_return': 0.068384, 'mean_absolute_return': 0.123553, 'max_adverse_excursion': -0.340852, 'max_favorable_excursion': 0.193298}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': 0.000699, 'median_return': 0.002087, 'mean_absolute_return': 0.020124, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 72, 'hit_rate': 0.5417, 'avg_return': 0.006085, 'median_return': 0.004415, 'mean_absolute_return': 0.02519, 'max_adverse_excursion': -0.059627, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 72, 'hit_rate': 0.6111, 'avg_return': 0.011092, 'median_return': 0.007161, 'mean_absolute_return': 0.028482, 'max_adverse_excursion': -0.108821, 'max_favorable_excursion': 0.107737}, '20d': {'sample_size': 72, 'hit_rate': 0.6389, 'avg_return': 0.007257, 'median_return': 0.016584, 'mean_absolute_return': 0.043116, 'max_adverse_excursion': -0.179965, 'max_favorable_excursion': 0.125517}, '60d': {'sample_size': 72, 'hit_rate': 0.8194, 'avg_return': 0.044274, 'median_return': 0.07015, 'mean_absolute_return': 0.086584, 'max_adverse_excursion': -0.413456, 'max_favorable_excursion': 0.190526}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.5125}, '5d': {'sample_size': 80, 'hit_rate': 0.5625}, '10d': {'sample_size': 80, 'hit_rate': 0.475}, '20d': {'sample_size': 80, 'hit_rate': 0.45}, '60d': {'sample_size': 80, 'hit_rate': 0.35}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.125, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': -0.05, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.1, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.65, 'primary_minus_secondary': -0.3, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': 0.002113, 'median_return': 0.002087, 'mean_absolute_return': 0.015419, 'max_adverse_excursion': -0.038862, 'max_favorable_excursion': 0.037271}, '5d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': 0.002927, 'median_return': 0.001392, 'mean_absolute_return': 0.020616, 'max_adverse_excursion': -0.04912, 'max_favorable_excursion': 0.058275}, '10d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.010476, 'median_return': 0.004768, 'mean_absolute_return': 0.024483, 'max_adverse_excursion': -0.049389, 'max_favorable_excursion': 0.07191}, '20d': {'sample_size': 60, 'hit_rate': 0.7667, 'avg_return': 0.01837, 'median_return': 0.025065, 'mean_absolute_return': 0.037523, 'max_adverse_excursion': -0.148827, 'max_favorable_excursion': 0.099029}, '60d': {'sample_size': 60, 'hit_rate': 0.8833, 'avg_return': 0.055321, 'median_return': 0.069376, 'mean_absolute_return': 0.086563, 'max_adverse_excursion': -0.413456, 'max_favorable_excursion': 0.193298}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.002823, 'median_return': 0.008937, 'mean_absolute_return': 0.033284, 'max_adverse_excursion': -0.071378, 'max_favorable_excursion': 0.059607}, '5d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.014935, 'median_return': 0.009093, 'mean_absolute_return': 0.038122, 'max_adverse_excursion': -0.059627, 'max_favorable_excursion': 0.083508}, '10d': {'sample_size': 20, 'hit_rate': 0.7, 'avg_return': 0.011634, 'median_return': 0.011001, 'mean_absolute_return': 0.037615, 'max_adverse_excursion': -0.108821, 'max_favorable_excursion': 0.107737}, '20d': {'sample_size': 20, 'hit_rate': 0.3, 'avg_return': -0.023717, 'median_return': -0.026327, 'mean_absolute_return': 0.062439, 'max_adverse_excursion': -0.179965, 'max_favorable_excursion': 0.125517}, '60d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.008757, 'median_return': 0.07015, 'mean_absolute_return': 0.101434, 'max_adverse_excursion': -0.386383, 'max_favorable_excursion': 0.158675}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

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
- 3d: sample `60`, hit `0.5`, avg `-0.000552`, median `0.002087`, mae `0.020753`
- 5d: sample `60`, hit `0.4833`, avg `0.003752`, median `-0.003328`, mae `0.025294`
- 10d: sample `60`, hit `0.5833`, avg `0.007391`, median `0.006183`, mae `0.026337`
- 20d: sample `60`, hit `0.6333`, avg `0.005524`, median `0.008871`, mae `0.039009`
- 60d: sample `60`, hit `0.8167`, avg `0.044358`, median `0.072365`, mae `0.080786`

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
- 3d: sample `20`, hit `0.55`, avg `0.005171`, median `0.005726`, mae `0.017282`
- 5d: sample `20`, hit `0.7`, avg `0.01246`, median `0.012641`, mae `0.024088`
- 10d: sample `20`, hit `0.65`, avg `0.020887`, median `0.0211`, mae `0.032053`
- 20d: sample `20`, hit `0.7`, avg `0.01482`, median `0.031569`, mae `0.05798`
- 60d: sample `20`, hit `0.85`, avg `0.041646`, median `0.068384`, mae `0.118767`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `60`
- 3d: sample `60`, hit `0.5`, avg `-0.000552`, median `0.002087`, mae `0.020753`
- 5d: sample `60`, hit `0.4833`, avg `0.003752`, median `-0.003328`, mae `0.025294`
- 10d: sample `60`, hit `0.5833`, avg `0.007391`, median `0.006183`, mae `0.026337`
- 20d: sample `60`, hit `0.6333`, avg `0.005524`, median `0.008871`, mae `0.039009`
- 60d: sample `60`, hit `0.8167`, avg `0.044358`, median `0.072365`, mae `0.080786`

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
