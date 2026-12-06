# High Confidence Edge Report

Generated at: `2026-12-06T20:34:42.124924+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `248`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `248`, gate `stronger_evidence`
- 5d: completed `248`, gate `stronger_evidence`
- 10d: completed `248`, gate `stronger_evidence`
- 20d: completed `248`, gate `stronger_evidence`
- 60d: completed `248`, gate `stronger_evidence`

## By Edge Status

### STRONG_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### MODERATE_EDGE
- sample_size: `60`
- 3d: sample `60`, hit `0.4833`, avg `-0.001414`, median `-0.001299`, mae `0.020425`
- 5d: sample `60`, hit `0.45`, avg `-0.005987`, median `-0.00697`, mae `0.024704`
- 10d: sample `60`, hit `0.3833`, avg `-0.008724`, median `-0.009882`, mae `0.030152`
- 20d: sample `60`, hit `0.5167`, avg `0.005859`, median `0.001125`, mae `0.046623`
- 60d: sample `60`, hit `0.65`, avg `0.016815`, median `0.040393`, mae `0.088334`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.6`, avg `0.009035`, median `0.006695`, mae `0.024451`
- 5d: sample `20`, hit `0.65`, avg `0.009109`, median `0.022362`, mae `0.03604`
- 10d: sample `20`, hit `0.45`, avg `0.006628`, median `-0.001703`, mae `0.047847`
- 20d: sample `20`, hit `0.4`, avg `-0.014212`, median `-0.017449`, mae `0.081448`
- 60d: sample `20`, hit `0.45`, avg `-0.034775`, median `-0.131315`, mae `0.187765`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.003418`, median `0.020012`, mae `0.021212`
- 5d: sample `8`, hit `0.375`, avg `-0.009729`, median `-0.007994`, mae `0.020259`
- 10d: sample `8`, hit `0.125`, avg `-0.0121`, median `-0.010456`, mae `0.020244`
- 20d: sample `8`, hit `0.5`, avg `0.014794`, median `0.016745`, mae `0.036643`
- 60d: sample `8`, hit `0.75`, avg `0.049219`, median `0.050438`, mae `0.070939`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.003418`, median `0.020012`, mae `0.021212`
- 5d: sample `8`, hit `0.375`, avg `-0.009729`, median `-0.007994`, mae `0.020259`
- 10d: sample `8`, hit `0.125`, avg `-0.0121`, median `-0.010456`, mae `0.020244`
- 20d: sample `8`, hit `0.5`, avg `0.014794`, median `0.016745`, mae `0.036643`
- 60d: sample `8`, hit `0.75`, avg `0.049219`, median `0.050438`, mae `0.070939`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.4833, 'avg_return': -0.001414, 'median_return': -0.001299, 'mean_absolute_return': 0.020425, 'max_adverse_excursion': -0.057907, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 60, 'hit_rate': 0.45, 'avg_return': -0.005987, 'median_return': -0.00697, 'mean_absolute_return': 0.024704, 'max_adverse_excursion': -0.075965, 'max_favorable_excursion': 0.062512}, '10d': {'sample_size': 60, 'hit_rate': 0.3833, 'avg_return': -0.008724, 'median_return': -0.009882, 'mean_absolute_return': 0.030152, 'max_adverse_excursion': -0.10916, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': 0.005859, 'median_return': 0.001125, 'mean_absolute_return': 0.046623, 'max_adverse_excursion': -0.128948, 'max_favorable_excursion': 0.117235}, '60d': {'sample_size': 60, 'hit_rate': 0.65, 'avg_return': 0.016815, 'median_return': 0.040393, 'mean_absolute_return': 0.088334, 'max_adverse_excursion': -0.210121, 'max_favorable_excursion': 0.195631}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.003418, 'median_return': 0.020012, 'mean_absolute_return': 0.021212, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.033159}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.009729, 'median_return': -0.007994, 'mean_absolute_return': 0.020259, 'max_adverse_excursion': -0.040544, 'max_favorable_excursion': 0.026456}, '10d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.0121, 'median_return': -0.010456, 'mean_absolute_return': 0.020244, 'max_adverse_excursion': -0.051259, 'max_favorable_excursion': 0.032575}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.014794, 'median_return': 0.016745, 'mean_absolute_return': 0.036643, 'max_adverse_excursion': -0.052014, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.049219, 'median_return': 0.050438, 'mean_absolute_return': 0.070939, 'max_adverse_excursion': -0.055789, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': 0.000951, 'median_return': 0.001405, 'mean_absolute_return': 0.021456, 'max_adverse_excursion': -0.057907, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': -0.001378, 'median_return': 0.001826, 'mean_absolute_return': 0.028347, 'max_adverse_excursion': -0.075965, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 72, 'hit_rate': 0.4306, 'avg_return': -0.004085, 'median_return': -0.009408, 'mean_absolute_return': 0.036168, 'max_adverse_excursion': -0.10916, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.000709, 'median_return': -0.001813, 'mean_absolute_return': 0.057406, 'max_adverse_excursion': -0.179965, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': -0.001116, 'median_return': 0.034117, 'mean_absolute_return': 0.117886, 'max_adverse_excursion': -0.386383, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4625}, '5d': {'sample_size': 80, 'hit_rate': 0.425}, '10d': {'sample_size': 80, 'hit_rate': 0.425}, '20d': {'sample_size': 80, 'hit_rate': 0.5375}, '60d': {'sample_size': 80, 'hit_rate': 0.625}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': -0.075, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_minus_secondary': 0.075, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.625, 'secondary_hit_rate': 0.375, 'primary_minus_secondary': 0.25, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -6e-05, 'median_return': 0.001947, 'mean_absolute_return': 0.026341, 'max_adverse_excursion': -0.057907, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.003293, 'median_return': 0.003559, 'mean_absolute_return': 0.031308, 'max_adverse_excursion': -0.075965, 'max_favorable_excursion': 0.062512}, '10d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.000647, 'median_return': 0.00078, 'mean_absolute_return': 0.043961, 'max_adverse_excursion': -0.10916, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 20, 'hit_rate': 0.4, 'avg_return': -0.004316, 'median_return': -0.018886, 'mean_absolute_return': 0.062956, 'max_adverse_excursion': -0.128948, 'max_favorable_excursion': 0.117235}, '60d': {'sample_size': 20, 'hit_rate': 0.35, 'avg_return': -0.047026, 'median_return': -0.06717, 'mean_absolute_return': 0.122763, 'max_adverse_excursion': -0.210121, 'max_favorable_excursion': 0.195631}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': 0.001617, 'median_return': 0.001405, 'mean_absolute_return': 0.019795, 'max_adverse_excursion': -0.053339, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': -0.001853, 'median_return': 0.000526, 'mean_absolute_return': 0.026281, 'max_adverse_excursion': -0.059627, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 60, 'hit_rate': 0.3667, 'avg_return': -0.006299, 'median_return': -0.009882, 'mean_absolute_return': 0.031447, 'max_adverse_excursion': -0.087598, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 60, 'hit_rate': 0.5167, 'avg_return': 0.00256, 'median_return': 0.015416, 'mean_absolute_return': 0.052787, 'max_adverse_excursion': -0.179965, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 60, 'hit_rate': 0.6833, 'avg_return': 0.020898, 'median_return': 0.055076, 'mean_absolute_return': 0.110001, 'max_adverse_excursion': -0.386383, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.4833`, avg `-0.001414`, median `-0.001299`, mae `0.020425`
- 5d: sample `60`, hit `0.45`, avg `-0.005987`, median `-0.00697`, mae `0.024704`
- 10d: sample `60`, hit `0.3833`, avg `-0.008724`, median `-0.009882`, mae `0.030152`
- 20d: sample `60`, hit `0.5167`, avg `0.005859`, median `0.001125`, mae `0.046623`
- 60d: sample `60`, hit `0.65`, avg `0.016815`, median `0.040393`, mae `0.088334`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.6`, avg `0.009035`, median `0.006695`, mae `0.024451`
- 5d: sample `20`, hit `0.65`, avg `0.009109`, median `0.022362`, mae `0.03604`
- 10d: sample `20`, hit `0.45`, avg `0.006628`, median `-0.001703`, mae `0.047847`
- 20d: sample `20`, hit `0.4`, avg `-0.014212`, median `-0.017449`, mae `0.081448`
- 60d: sample `20`, hit `0.45`, avg `-0.034775`, median `-0.131315`, mae `0.187765`

### breadth_confirmed_bounce_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.4833`, avg `-0.001414`, median `-0.001299`, mae `0.020425`
- 5d: sample `60`, hit `0.45`, avg `-0.005987`, median `-0.00697`, mae `0.024704`
- 10d: sample `60`, hit `0.3833`, avg `-0.008724`, median `-0.009882`, mae `0.030152`
- 20d: sample `60`, hit `0.5167`, avg `0.005859`, median `0.001125`, mae `0.046623`
- 60d: sample `60`, hit `0.65`, avg `0.016815`, median `0.040393`, mae `0.088334`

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
- sample_size: `60`
- 3d: sample `60`, hit `0.4833`, avg `-0.001414`, median `-0.001299`, mae `0.020425`
- 5d: sample `60`, hit `0.45`, avg `-0.005987`, median `-0.00697`, mae `0.024704`
- 10d: sample `60`, hit `0.3833`, avg `-0.008724`, median `-0.009882`, mae `0.030152`
- 20d: sample `60`, hit `0.5167`, avg `0.005859`, median `0.001125`, mae `0.046623`
- 60d: sample `60`, hit `0.65`, avg `0.016815`, median `0.040393`, mae `0.088334`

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
- 3d: sample `20`, hit `0.6`, avg `0.009035`, median `0.006695`, mae `0.024451`
- 5d: sample `20`, hit `0.65`, avg `0.009109`, median `0.022362`, mae `0.03604`
- 10d: sample `20`, hit `0.45`, avg `0.006628`, median `-0.001703`, mae `0.047847`
- 20d: sample `20`, hit `0.4`, avg `-0.014212`, median `-0.017449`, mae `0.081448`
- 60d: sample `20`, hit `0.45`, avg `-0.034775`, median `-0.131315`, mae `0.187765`

## Internal Resonance Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare aligned internals against surface-only cases before raising confidence.`

### aligned_internal_resonance
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `0.000127`, median `0.003757`, mae `0.018214`
- 5d: sample `20`, hit `0.4`, avg `-0.007183`, median `-0.007994`, mae `0.021795`
- 10d: sample `20`, hit `0.3`, avg `-0.007771`, median `-0.009359`, mae `0.020659`
- 20d: sample `20`, hit `0.55`, avg `0.01775`, median `0.021759`, mae `0.041214`
- 60d: sample `20`, hit `0.8`, avg `0.06514`, median `0.099838`, mae `0.089299`

### mixed_internal_resonance
- sample_size: `40`
- 3d: sample `40`, hit `0.475`, avg `-0.002185`, median `-0.002755`, mae `0.02153`
- 5d: sample `40`, hit `0.475`, avg `-0.005389`, median `-0.002769`, mae `0.026158`
- 10d: sample `40`, hit `0.425`, avg `-0.009201`, median `-0.011506`, mae `0.034898`
- 20d: sample `40`, hit `0.5`, avg `-8.7e-05`, median `0.000245`, mae `0.049328`
- 60d: sample `40`, hit `0.575`, avg `-0.007348`, median `0.009227`, mae `0.087851`

### surface_only_strength
- sample_size: `20`
- 3d: sample `20`, hit `0.6`, avg `0.009035`, median `0.006695`, mae `0.024451`
- 5d: sample `20`, hit `0.65`, avg `0.009109`, median `0.022362`, mae `0.03604`
- 10d: sample `20`, hit `0.45`, avg `0.006628`, median `-0.001703`, mae `0.047847`
- 20d: sample `20`, hit `0.4`, avg `-0.014212`, median `-0.017449`, mae `0.081448`
- 60d: sample `20`, hit `0.45`, avg `-0.034775`, median `-0.131315`, mae `0.187765`

### bounce_with_internal_resonance
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `0.000127`, median `0.003757`, mae `0.018214`
- 5d: sample `20`, hit `0.4`, avg `-0.007183`, median `-0.007994`, mae `0.021795`
- 10d: sample `20`, hit `0.3`, avg `-0.007771`, median `-0.009359`, mae `0.020659`
- 20d: sample `20`, hit `0.55`, avg `0.01775`, median `0.021759`, mae `0.041214`
- 60d: sample `20`, hit `0.8`, avg `0.06514`, median `0.099838`, mae `0.089299`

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
- 3d: sample `80`, hit `0.5125`, avg `0.001198`, median `0.001405`, mae `0.021431`
- 5d: sample `80`, hit `0.5`, avg `-0.002213`, median `0.000526`, mae `0.027538`
- 10d: sample `80`, hit `0.4`, avg `-0.004886`, median `-0.009882`, mae `0.034575`
- 20d: sample `80`, hit `0.4875`, avg `0.000841`, median `-0.001666`, mae `0.055329`
- 60d: sample `80`, hit `0.6`, avg `0.003917`, median `0.037425`, mae `0.113191`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `60`
- 3d: sample `60`, hit `0.4833`, avg `-0.001414`, median `-0.001299`, mae `0.020425`
- 5d: sample `60`, hit `0.45`, avg `-0.005987`, median `-0.00697`, mae `0.024704`
- 10d: sample `60`, hit `0.3833`, avg `-0.008724`, median `-0.009882`, mae `0.030152`
- 20d: sample `60`, hit `0.5167`, avg `0.005859`, median `0.001125`, mae `0.046623`
- 60d: sample `60`, hit `0.65`, avg `0.016815`, median `0.040393`, mae `0.088334`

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
