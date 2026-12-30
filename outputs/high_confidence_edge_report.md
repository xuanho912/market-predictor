# High Confidence Edge Report

Generated at: `2026-12-30T02:19:24.390095+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `312`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `312`, gate `stronger_evidence`
- 5d: completed `312`, gate `stronger_evidence`
- 10d: completed `312`, gate `stronger_evidence`
- 20d: completed `312`, gate `stronger_evidence`
- 60d: completed `312`, gate `stronger_evidence`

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
- 3d: sample `60`, hit `0.85`, avg `0.013726`, median `0.014926`, mae `0.019302`
- 5d: sample `60`, hit `0.7833`, avg `0.017826`, median `0.018242`, mae `0.024945`
- 10d: sample `60`, hit `0.8333`, avg `0.025185`, median `0.020334`, mae `0.033825`
- 20d: sample `60`, hit `0.8833`, avg `0.049928`, median `0.043456`, mae `0.054652`
- 60d: sample `60`, hit `0.95`, avg `0.100156`, median `0.099719`, mae `0.103271`

### WEAK_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.000227`, median `0.000701`, mae `0.016777`
- 5d: sample `20`, hit `0.45`, avg `-0.003139`, median `-0.007497`, mae `0.021102`
- 10d: sample `20`, hit `0.45`, avg `-0.000586`, median `-0.00723`, mae `0.038519`
- 20d: sample `20`, hit `0.45`, avg `-0.002303`, median `-0.019215`, mae `0.049168`
- 60d: sample `20`, hit `0.4`, avg `-0.003076`, median `-0.047929`, mae `0.086506`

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
- 3d: sample `8`, hit `0.75`, avg `0.011284`, median `0.0214`, mae `0.022073`
- 5d: sample `8`, hit `0.75`, avg `0.016165`, median `0.03199`, mae `0.028302`
- 10d: sample `8`, hit `0.75`, avg `0.026272`, median `0.041976`, mae `0.035398`
- 20d: sample `8`, hit `1.0`, avg `0.068029`, median `0.076296`, mae `0.068029`
- 60d: sample `8`, hit `1.0`, avg `0.10708`, median `0.099838`, mae `0.10708`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `1.0`, avg `0.014515`, median `0.011957`, mae `0.014515`
- 5d: sample `8`, hit `0.75`, avg `0.012223`, median `0.012091`, mae `0.014909`
- 10d: sample `8`, hit `0.75`, avg `0.018841`, median `0.023034`, mae `0.020767`
- 20d: sample `8`, hit `1.0`, avg `0.032787`, median `0.035222`, mae `0.032787`
- 60d: sample `8`, hit `0.875`, avg `0.071218`, median `0.090809`, mae `0.076422`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.85, 'avg_return': 0.013726, 'median_return': 0.014926, 'mean_absolute_return': 0.019302, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 60, 'hit_rate': 0.7833, 'avg_return': 0.017826, 'median_return': 0.018242, 'mean_absolute_return': 0.024945, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 60, 'hit_rate': 0.8333, 'avg_return': 0.025185, 'median_return': 0.020334, 'mean_absolute_return': 0.033825, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 60, 'hit_rate': 0.8833, 'avg_return': 0.049928, 'median_return': 0.043456, 'mean_absolute_return': 0.054652, 'max_adverse_excursion': -0.078831, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.95, 'avg_return': 0.100156, 'median_return': 0.099719, 'mean_absolute_return': 0.103271, 'max_adverse_excursion': -0.069897, 'max_favorable_excursion': 0.258847}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.014515, 'median_return': 0.011957, 'mean_absolute_return': 0.014515, 'max_adverse_excursion': 0.006198, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.012223, 'median_return': 0.012091, 'mean_absolute_return': 0.014909, 'max_adverse_excursion': -0.006464, 'max_favorable_excursion': 0.032907}, '10d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.018841, 'median_return': 0.023034, 'mean_absolute_return': 0.020767, 'max_adverse_excursion': -0.007491, 'max_favorable_excursion': 0.059044}, '20d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.032787, 'median_return': 0.035222, 'mean_absolute_return': 0.032787, 'max_adverse_excursion': 0.019193, 'max_favorable_excursion': 0.048825}, '60d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.071218, 'median_return': 0.090809, 'mean_absolute_return': 0.076422, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.119181}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.7361, 'avg_return': 0.009762, 'median_return': 0.012542, 'mean_absolute_return': 0.019132, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 72, 'hit_rate': 0.6944, 'avg_return': 0.012625, 'median_return': 0.014781, 'mean_absolute_return': 0.024992, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 72, 'hit_rate': 0.7361, 'avg_return': 0.018731, 'median_return': 0.018352, 'mean_absolute_return': 0.03658, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.75, 'avg_return': 0.037324, 'median_return': 0.039427, 'mean_absolute_return': 0.055558, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.8056, 'avg_return': 0.074696, 'median_return': 0.097048, 'mean_absolute_return': 0.101597, 'max_adverse_excursion': -0.171649, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.7625}, '5d': {'sample_size': 80, 'hit_rate': 0.725}, '10d': {'sample_size': 80, 'hit_rate': 0.7625}, '20d': {'sample_size': 80, 'hit_rate': 0.8}, '60d': {'sample_size': 80, 'hit_rate': 0.8625}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.7625, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': 0.2, 'both_hit': 33, 'both_miss': 7}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.725, 'secondary_hit_rate': 0.525, 'primary_minus_secondary': 0.2, 'both_hit': 30, 'both_miss': 10}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.7625, 'secondary_hit_rate': 0.5375, 'primary_minus_secondary': 0.225, 'both_hit': 32, 'both_miss': 8}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.8, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': 0.225, 'both_hit': 35, 'both_miss': 5}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.8625, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': 0.25, 'both_hit': 39, 'both_miss': 1}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.010072, 'median_return': 0.017165, 'mean_absolute_return': 0.02187, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 40, 'hit_rate': 0.65, 'avg_return': 0.012314, 'median_return': 0.014781, 'mean_absolute_return': 0.028258, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.020732, 'median_return': 0.02569, 'mean_absolute_return': 0.048212, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 40, 'hit_rate': 0.675, 'avg_return': 0.0346, 'median_return': 0.034726, 'mean_absolute_return': 0.064839, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.65, 'avg_return': 0.058981, 'median_return': 0.103071, 'mean_absolute_return': 0.107404, 'max_adverse_excursion': -0.171649, 'max_favorable_excursion': 0.258847}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.825, 'avg_return': 0.010403, 'median_return': 0.012355, 'mean_absolute_return': 0.015471, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.038672}, '5d': {'sample_size': 40, 'hit_rate': 0.75, 'avg_return': 0.012856, 'median_return': 0.013411, 'mean_absolute_return': 0.01971, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.055287}, '10d': {'sample_size': 40, 'hit_rate': 0.8, 'avg_return': 0.016752, 'median_return': 0.013997, 'mean_absolute_return': 0.021785, 'max_adverse_excursion': -0.038784, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.875, 'avg_return': 0.03914, 'median_return': 0.039296, 'mean_absolute_return': 0.041724, 'max_adverse_excursion': -0.019951, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 40, 'hit_rate': 0.975, 'avg_return': 0.089714, 'median_return': 0.095628, 'mean_absolute_return': 0.090755, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.825`, avg `0.010403`, median `0.012355`, mae `0.015471`
- 5d: sample `40`, hit `0.75`, avg `0.012856`, median `0.013411`, mae `0.01971`
- 10d: sample `40`, hit `0.8`, avg `0.016752`, median `0.013997`, mae `0.021785`
- 20d: sample `40`, hit `0.875`, avg `0.03914`, median `0.039296`, mae `0.041724`
- 60d: sample `40`, hit `0.975`, avg `0.089714`, median `0.095628`, mae `0.090755`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.7`, avg `0.010072`, median `0.017165`, mae `0.02187`
- 5d: sample `40`, hit `0.65`, avg `0.012314`, median `0.014781`, mae `0.028258`
- 10d: sample `40`, hit `0.675`, avg `0.020732`, median `0.02569`, mae `0.048212`
- 20d: sample `40`, hit `0.675`, avg `0.0346`, median `0.034726`, mae `0.064839`
- 60d: sample `40`, hit `0.65`, avg `0.058981`, median `0.103071`, mae `0.107404`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.825`, avg `0.010403`, median `0.012355`, mae `0.015471`
- 5d: sample `40`, hit `0.75`, avg `0.012856`, median `0.013411`, mae `0.01971`
- 10d: sample `40`, hit `0.8`, avg `0.016752`, median `0.013997`, mae `0.021785`
- 20d: sample `40`, hit `0.875`, avg `0.03914`, median `0.039296`, mae `0.041724`
- 60d: sample `40`, hit `0.975`, avg `0.089714`, median `0.095628`, mae `0.090755`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.020371`, median `0.025479`, mae `0.026964`
- 5d: sample `20`, hit `0.85`, avg `0.027766`, median `0.039173`, mae `0.035413`
- 10d: sample `20`, hit `0.9`, avg `0.04205`, median `0.061936`, mae `0.057905`
- 20d: sample `20`, hit `0.9`, avg `0.071503`, median `0.058246`, mae `0.080509`
- 60d: sample `20`, hit `0.9`, avg `0.121039`, median `0.147287`, mae `0.128302`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.020371`, median `0.025479`, mae `0.026964`
- 5d: sample `20`, hit `0.85`, avg `0.027766`, median `0.039173`, mae `0.035413`
- 10d: sample `20`, hit `0.9`, avg `0.04205`, median `0.061936`, mae `0.057905`
- 20d: sample `20`, hit `0.9`, avg `0.071503`, median `0.058246`, mae `0.080509`
- 60d: sample `20`, hit `0.9`, avg `0.121039`, median `0.147287`, mae `0.128302`

### bounce_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.825`, avg `0.010403`, median `0.012355`, mae `0.015471`
- 5d: sample `40`, hit `0.75`, avg `0.012856`, median `0.013411`, mae `0.01971`
- 10d: sample `40`, hit `0.8`, avg `0.016752`, median `0.013997`, mae `0.021785`
- 20d: sample `40`, hit `0.875`, avg `0.03914`, median `0.039296`, mae `0.041724`
- 60d: sample `40`, hit `0.975`, avg `0.089714`, median `0.095628`, mae `0.090755`

### bounce_without_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.020371`, median `0.025479`, mae `0.026964`
- 5d: sample `20`, hit `0.85`, avg `0.027766`, median `0.039173`, mae `0.035413`
- 10d: sample `20`, hit `0.9`, avg `0.04205`, median `0.061936`, mae `0.057905`
- 20d: sample `20`, hit `0.9`, avg `0.071503`, median `0.058246`, mae `0.080509`
- 60d: sample `20`, hit `0.9`, avg `0.121039`, median `0.147287`, mae `0.128302`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `-0.000227`, median `0.000701`, mae `0.016777`
- 5d: sample `20`, hit `0.45`, avg `-0.003139`, median `-0.007497`, mae `0.021102`
- 10d: sample `20`, hit `0.45`, avg `-0.000586`, median `-0.00723`, mae `0.038519`
- 20d: sample `20`, hit `0.45`, avg `-0.002303`, median `-0.019215`, mae `0.049168`
- 60d: sample `20`, hit `0.4`, avg `-0.003076`, median `-0.047929`, mae `0.086506`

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
- 3d: sample `40`, hit `0.825`, avg `0.010403`, median `0.012355`, mae `0.015471`
- 5d: sample `40`, hit `0.75`, avg `0.012856`, median `0.013411`, mae `0.01971`
- 10d: sample `40`, hit `0.8`, avg `0.016752`, median `0.013997`, mae `0.021785`
- 20d: sample `40`, hit `0.875`, avg `0.03914`, median `0.039296`, mae `0.041724`
- 60d: sample `40`, hit `0.975`, avg `0.089714`, median `0.095628`, mae `0.090755`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.7625`, avg `0.010238`, median `0.012355`, mae `0.018671`
- 5d: sample `80`, hit `0.7`, avg `0.012585`, median `0.013411`, mae `0.023984`
- 10d: sample `80`, hit `0.7375`, avg `0.018742`, median `0.018352`, mae `0.034999`
- 20d: sample `80`, hit `0.775`, avg `0.03687`, median `0.035222`, mae `0.053281`
- 60d: sample `80`, hit `0.8125`, avg `0.074348`, median `0.095628`, mae `0.099079`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `60`
- 3d: sample `60`, hit `0.85`, avg `0.013726`, median `0.014926`, mae `0.019302`
- 5d: sample `60`, hit `0.7833`, avg `0.017826`, median `0.018242`, mae `0.024945`
- 10d: sample `60`, hit `0.8333`, avg `0.025185`, median `0.020334`, mae `0.033825`
- 20d: sample `60`, hit `0.8833`, avg `0.049928`, median `0.043456`, mae `0.054652`
- 60d: sample `60`, hit `0.95`, avg `0.100156`, median `0.099719`, mae `0.103271`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.7625`, avg `0.010238`, median `0.012355`, mae `0.018671`
- 5d: sample `80`, hit `0.7`, avg `0.012585`, median `0.013411`, mae `0.023984`
- 10d: sample `80`, hit `0.7375`, avg `0.018742`, median `0.018352`, mae `0.034999`
- 20d: sample `80`, hit `0.775`, avg `0.03687`, median `0.035222`, mae `0.053281`
- 60d: sample `80`, hit `0.8125`, avg `0.074348`, median `0.095628`, mae `0.099079`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `60`
- 3d: sample `60`, hit `0.85`, avg `0.013726`, median `0.014926`, mae `0.019302`
- 5d: sample `60`, hit `0.7833`, avg `0.017826`, median `0.018242`, mae `0.024945`
- 10d: sample `60`, hit `0.8333`, avg `0.025185`, median `0.020334`, mae `0.033825`
- 20d: sample `60`, hit `0.8833`, avg `0.049928`, median `0.043456`, mae `0.054652`
- 60d: sample `60`, hit `0.95`, avg `0.100156`, median `0.099719`, mae `0.103271`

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
