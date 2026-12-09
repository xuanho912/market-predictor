# High Confidence Edge Report

Generated at: `2026-12-09T12:51:37.032671+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `256`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `256`, gate `stronger_evidence`
- 5d: completed `256`, gate `stronger_evidence`
- 10d: completed `256`, gate `stronger_evidence`
- 20d: completed `256`, gate `stronger_evidence`
- 60d: completed `256`, gate `stronger_evidence`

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
- 3d: sample `80`, hit `0.425`, avg `-0.002414`, median `-0.00402`, mae `0.019924`
- 5d: sample `80`, hit `0.4875`, avg `-0.002215`, median `-0.002452`, mae `0.022254`
- 10d: sample `80`, hit `0.4875`, avg `0.003068`, median `-0.0004`, mae `0.029665`
- 20d: sample `80`, hit `0.575`, avg `0.013513`, median `0.025094`, mae `0.048776`
- 60d: sample `80`, hit `0.6375`, avg `0.032157`, median `0.052378`, mae `0.088123`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.013534`, median `-0.010094`, mae `0.021717`
- 5d: sample `8`, hit `0.125`, avg `-0.023761`, median `-0.022326`, mae `0.025029`
- 10d: sample `8`, hit `0.25`, avg `-0.007321`, median `-0.006017`, mae `0.012695`
- 20d: sample `8`, hit `0.375`, avg `0.016663`, median `-0.001666`, mae `0.036461`
- 60d: sample `8`, hit `0.5`, avg `0.032989`, median `0.037425`, mae `0.076558`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.013534`, median `-0.010094`, mae `0.021717`
- 5d: sample `8`, hit `0.125`, avg `-0.023761`, median `-0.022326`, mae `0.025029`
- 10d: sample `8`, hit `0.25`, avg `-0.007321`, median `-0.006017`, mae `0.012695`
- 20d: sample `8`, hit `0.375`, avg `0.016663`, median `-0.001666`, mae `0.036461`
- 60d: sample `8`, hit `0.5`, avg `0.032989`, median `0.037425`, mae `0.076558`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.013534, 'median_return': -0.010094, 'mean_absolute_return': 0.021717, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.020012}, '5d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.023761, 'median_return': -0.022326, 'mean_absolute_return': 0.025029, 'max_adverse_excursion': -0.040544, 'max_favorable_excursion': 0.005072}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.007321, 'median_return': -0.006017, 'mean_absolute_return': 0.012695, 'max_adverse_excursion': -0.030486, 'max_favorable_excursion': 0.015974}, '20d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.016663, 'median_return': -0.001666, 'mean_absolute_return': 0.036461, 'max_adverse_excursion': -0.034684, 'max_favorable_excursion': 0.092742}, '60d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.032989, 'median_return': 0.037425, 'mean_absolute_return': 0.076558, 'max_adverse_excursion': -0.055789, 'max_favorable_excursion': 0.156899}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': -0.001179, 'median_return': -0.002755, 'mean_absolute_return': 0.019725, 'max_adverse_excursion': -0.055386, 'max_favorable_excursion': 0.071126}, '5d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.000179, 'median_return': 0.001737, 'mean_absolute_return': 0.021946, 'max_adverse_excursion': -0.053563, 'max_favorable_excursion': 0.087795}, '10d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': 0.004222, 'median_return': 0.000397, 'mean_absolute_return': 0.031551, 'max_adverse_excursion': -0.070803, 'max_favorable_excursion': 0.13116}, '20d': {'sample_size': 72, 'hit_rate': 0.5972, 'avg_return': 0.013163, 'median_return': 0.025178, 'mean_absolute_return': 0.050144, 'max_adverse_excursion': -0.107566, 'max_favorable_excursion': 0.152433}, '60d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.032065, 'median_return': 0.053855, 'mean_absolute_return': 0.089408, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.575}, '5d': {'sample_size': 80, 'hit_rate': 0.5125}, '10d': {'sample_size': 80, 'hit_rate': 0.5125}, '20d': {'sample_size': 80, 'hit_rate': 0.425}, '60d': {'sample_size': 80, 'hit_rate': 0.3625}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_minus_secondary': 0.15, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_minus_secondary': -0.275, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.002995, 'median_return': -0.001658, 'mean_absolute_return': 0.015462, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.024649}, '5d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.007837, 'median_return': -0.010073, 'mean_absolute_return': 0.018569, 'max_adverse_excursion': -0.049407, 'max_favorable_excursion': 0.047751}, '10d': {'sample_size': 40, 'hit_rate': 0.4, 'avg_return': -0.00729, 'median_return': -0.006933, 'mean_absolute_return': 0.022077, 'max_adverse_excursion': -0.070803, 'max_favorable_excursion': 0.035901}, '20d': {'sample_size': 40, 'hit_rate': 0.625, 'avg_return': 0.017961, 'median_return': 0.025178, 'mean_absolute_return': 0.036964, 'max_adverse_excursion': -0.073721, 'max_favorable_excursion': 0.092742}, '60d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.042403, 'median_return': 0.053855, 'mean_absolute_return': 0.072315, 'max_adverse_excursion': -0.089779, 'max_favorable_excursion': 0.156899}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.4, 'avg_return': -0.001833, 'median_return': -0.006846, 'mean_absolute_return': 0.024386, 'max_adverse_excursion': -0.055386, 'max_favorable_excursion': 0.071126}, '5d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': 0.003407, 'median_return': 0.00224, 'mean_absolute_return': 0.02594, 'max_adverse_excursion': -0.053563, 'max_favorable_excursion': 0.087795}, '10d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.013425, 'median_return': 0.010682, 'mean_absolute_return': 0.037253, 'max_adverse_excursion': -0.060434, 'max_favorable_excursion': 0.13116}, '20d': {'sample_size': 40, 'hit_rate': 0.525, 'avg_return': 0.009064, 'median_return': 0.025094, 'mean_absolute_return': 0.060588, 'max_adverse_excursion': -0.107566, 'max_favorable_excursion': 0.152433}, '60d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.021911, 'median_return': 0.052378, 'mean_absolute_return': 0.103931, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.002995`, median `-0.001658`, mae `0.015462`
- 5d: sample `40`, hit `0.425`, avg `-0.007837`, median `-0.010073`, mae `0.018569`
- 10d: sample `40`, hit `0.4`, avg `-0.00729`, median `-0.006933`, mae `0.022077`
- 20d: sample `40`, hit `0.625`, avg `0.017961`, median `0.025178`, mae `0.036964`
- 60d: sample `40`, hit `0.7`, avg `0.042403`, median `0.053855`, mae `0.072315`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.4`, avg `-0.001833`, median `-0.006846`, mae `0.024386`
- 5d: sample `40`, hit `0.55`, avg `0.003407`, median `0.00224`, mae `0.02594`
- 10d: sample `40`, hit `0.575`, avg `0.013425`, median `0.010682`, mae `0.037253`
- 20d: sample `40`, hit `0.525`, avg `0.009064`, median `0.025094`, mae `0.060588`
- 60d: sample `40`, hit `0.575`, avg `0.021911`, median `0.052378`, mae `0.103931`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.4`, avg `-0.001833`, median `-0.006846`, mae `0.024386`
- 5d: sample `40`, hit `0.55`, avg `0.003407`, median `0.00224`, mae `0.02594`
- 10d: sample `40`, hit `0.575`, avg `0.013425`, median `0.010682`, mae `0.037253`
- 20d: sample `40`, hit `0.525`, avg `0.009064`, median `0.025094`, mae `0.060588`
- 60d: sample `40`, hit `0.575`, avg `0.021911`, median `0.052378`, mae `0.103931`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.45`, avg `-0.002995`, median `-0.001658`, mae `0.015462`
- 5d: sample `40`, hit `0.425`, avg `-0.007837`, median `-0.010073`, mae `0.018569`
- 10d: sample `40`, hit `0.4`, avg `-0.00729`, median `-0.006933`, mae `0.022077`
- 20d: sample `40`, hit `0.625`, avg `0.017961`, median `0.025178`, mae `0.036964`
- 60d: sample `40`, hit `0.7`, avg `0.042403`, median `0.053855`, mae `0.072315`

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
