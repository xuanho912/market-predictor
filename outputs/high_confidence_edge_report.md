# High Confidence Edge Report

Generated at: `2026-12-30T19:35:48.022822+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `316`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `316`, gate `stronger_evidence`
- 5d: completed `316`, gate `stronger_evidence`
- 10d: completed `316`, gate `stronger_evidence`
- 20d: completed `316`, gate `stronger_evidence`
- 60d: completed `316`, gate `stronger_evidence`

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
- 3d: sample `60`, hit `0.4333`, avg `-0.003819`, median `-0.003594`, mae `0.013486`
- 5d: sample `60`, hit `0.4667`, avg `-0.006415`, median `-0.000379`, mae `0.015569`
- 10d: sample `60`, hit `0.4333`, avg `-0.004345`, median `-0.006017`, mae `0.020387`
- 20d: sample `60`, hit `0.5667`, avg `0.005813`, median `0.012958`, mae `0.035189`
- 60d: sample `60`, hit `0.65`, avg `0.027539`, median `0.039121`, mae `0.070063`

### WEAK_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `0.000116`, median `0.00682`, mae `0.021522`
- 5d: sample `20`, hit `0.55`, avg `-0.000571`, median `0.005763`, mae `0.026769`
- 10d: sample `20`, hit `0.5`, avg `-0.006218`, median `0.004462`, mae `0.042387`
- 20d: sample `20`, hit `0.65`, avg `0.018314`, median `0.036446`, mae `0.055479`
- 60d: sample `20`, hit `0.8`, avg `0.056137`, median `0.067625`, mae `0.09132`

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
- 3d: sample `8`, hit `0.25`, avg `-0.007281`, median `-0.009383`, mae `0.0101`
- 5d: sample `8`, hit `0.25`, avg `-0.010754`, median `-0.012956`, mae `0.012381`
- 10d: sample `8`, hit `0.375`, avg `-0.002996`, median `-0.006017`, mae `0.01612`
- 20d: sample `8`, hit `0.5`, avg `0.003375`, median `0.012958`, mae `0.034651`
- 60d: sample `8`, hit `0.5`, avg `0.009897`, median `0.029831`, mae `0.08049`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.007281`, median `-0.009383`, mae `0.0101`
- 5d: sample `8`, hit `0.25`, avg `-0.010754`, median `-0.012956`, mae `0.012381`
- 10d: sample `8`, hit `0.375`, avg `-0.002996`, median `-0.006017`, mae `0.01612`
- 20d: sample `8`, hit `0.5`, avg `0.003375`, median `0.012958`, mae `0.034651`
- 60d: sample `8`, hit `0.5`, avg `0.009897`, median `0.029831`, mae `0.08049`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': -0.003819, 'median_return': -0.003594, 'mean_absolute_return': 0.013486, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.035961}, '5d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.006415, 'median_return': -0.000379, 'mean_absolute_return': 0.015569, 'max_adverse_excursion': -0.043999, 'max_favorable_excursion': 0.035224}, '10d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': -0.004345, 'median_return': -0.006017, 'mean_absolute_return': 0.020387, 'max_adverse_excursion': -0.058014, 'max_favorable_excursion': 0.035901}, '20d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.005813, 'median_return': 0.012958, 'mean_absolute_return': 0.035189, 'max_adverse_excursion': -0.095492, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 60, 'hit_rate': 0.65, 'avg_return': 0.027539, 'median_return': 0.039121, 'mean_absolute_return': 0.070063, 'max_adverse_excursion': -0.103316, 'max_favorable_excursion': 0.153078}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.007281, 'median_return': -0.009383, 'mean_absolute_return': 0.0101, 'max_adverse_excursion': -0.022062, 'max_favorable_excursion': 0.009718}, '5d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.010754, 'median_return': -0.012956, 'mean_absolute_return': 0.012381, 'max_adverse_excursion': -0.022865, 'max_favorable_excursion': 0.00609}, '10d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.002996, 'median_return': -0.006017, 'mean_absolute_return': 0.01612, 'max_adverse_excursion': -0.023505, 'max_favorable_excursion': 0.023979}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.003375, 'median_return': 0.012958, 'mean_absolute_return': 0.034651, 'max_adverse_excursion': -0.047316, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.009897, 'median_return': 0.029831, 'mean_absolute_return': 0.08049, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.002341, 'median_return': -0.001428, 'mean_absolute_return': 0.016095, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.036604}, '5d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': -0.00431, 'median_return': 0.000688, 'mean_absolute_return': 0.019034, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.051659}, '10d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': -0.005016, 'median_return': -0.005891, 'mean_absolute_return': 0.026972, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.080879}, '20d': {'sample_size': 72, 'hit_rate': 0.5972, 'avg_return': 0.009556, 'median_return': 0.019201, 'mean_absolute_return': 0.040885, 'max_adverse_excursion': -0.095492, 'max_favorable_excursion': 0.147965}, '60d': {'sample_size': 72, 'hit_rate': 0.7083, 'avg_return': 0.037443, 'median_return': 0.050752, 'mean_absolute_return': 0.074809, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.192595}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4625}, '5d': {'sample_size': 80, 'hit_rate': 0.425}, '10d': {'sample_size': 80, 'hit_rate': 0.425}, '20d': {'sample_size': 80, 'hit_rate': 0.4625}, '60d': {'sample_size': 80, 'hit_rate': 0.4125}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': -0.025, 'both_hit': 8, 'both_miss': 12}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.0875, 'both_hit': 8, 'both_miss': 13}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.5, 'primary_minus_secondary': -0.075, 'both_hit': 7, 'both_miss': 13}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5625, 'primary_minus_secondary': -0.1, 'both_hit': 11, 'both_miss': 9}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.6125, 'primary_minus_secondary': -0.2, 'both_hit': 11, 'both_miss': 9}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.002216, 'median_return': -0.003726, 'mean_absolute_return': 0.01562, 'max_adverse_excursion': -0.033283, 'max_favorable_excursion': 0.035961}, '5d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': -0.000985, 'median_return': 0.00175, 'mean_absolute_return': 0.017425, 'max_adverse_excursion': -0.043999, 'max_favorable_excursion': 0.035224}, '10d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': -0.003486, 'median_return': 0.000276, 'mean_absolute_return': 0.020759, 'max_adverse_excursion': -0.058014, 'max_favorable_excursion': 0.034209}, '20d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.010257, 'median_return': 0.019201, 'mean_absolute_return': 0.041658, 'max_adverse_excursion': -0.050996, 'max_favorable_excursion': 0.070371}, '60d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.036463, 'median_return': 0.040914, 'mean_absolute_return': 0.079609, 'max_adverse_excursion': -0.103316, 'max_favorable_excursion': 0.153078}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.003042, 'median_return': -0.001641, 'mean_absolute_return': 0.015454, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.036604}, '5d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.006277, 'median_return': -0.003948, 'mean_absolute_return': 0.018684, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.051659}, '10d': {'sample_size': 60, 'hit_rate': 0.4167, 'avg_return': -0.005256, 'median_return': -0.007491, 'mean_absolute_return': 0.027597, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.080879}, '20d': {'sample_size': 60, 'hit_rate': 0.5833, 'avg_return': 0.008499, 'median_return': 0.017416, 'mean_absolute_return': 0.039796, 'max_adverse_excursion': -0.095492, 'max_favorable_excursion': 0.147965}, '60d': {'sample_size': 60, 'hit_rate': 0.6667, 'avg_return': 0.034097, 'median_return': 0.050752, 'mean_absolute_return': 0.073966, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.192595}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.00462`, median `-0.001811`, mae `0.012419`
- 5d: sample `40`, hit `0.425`, avg `-0.009131`, median `-0.006464`, mae `0.014641`
- 10d: sample `40`, hit `0.375`, avg `-0.004775`, median `-0.007491`, mae `0.020202`
- 20d: sample `40`, hit `0.55`, avg `0.003591`, median `0.012958`, mae `0.031954`
- 60d: sample `40`, hit `0.6`, avg `0.023077`, median `0.037425`, mae `0.06529`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.5`, avg `-0.00105`, median `0.004287`, mae `0.018571`
- 5d: sample `40`, hit `0.55`, avg `-0.000778`, median `0.002518`, mae `0.022097`
- 10d: sample `40`, hit `0.525`, avg `-0.004852`, median `0.000276`, mae `0.031573`
- 20d: sample `40`, hit `0.625`, avg `0.014286`, median `0.019201`, mae `0.048569`
- 60d: sample `40`, hit `0.775`, avg `0.0463`, median `0.050993`, mae `0.085465`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.00462`, median `-0.001811`, mae `0.012419`
- 5d: sample `40`, hit `0.425`, avg `-0.009131`, median `-0.006464`, mae `0.014641`
- 10d: sample `40`, hit `0.375`, avg `-0.004775`, median `-0.007491`, mae `0.020202`
- 20d: sample `40`, hit `0.55`, avg `0.003591`, median `0.012958`, mae `0.031954`
- 60d: sample `40`, hit `0.6`, avg `0.023077`, median `0.037425`, mae `0.06529`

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
- 3d: sample `40`, hit `0.425`, avg `-0.00462`, median `-0.001811`, mae `0.012419`
- 5d: sample `40`, hit `0.425`, avg `-0.009131`, median `-0.006464`, mae `0.014641`
- 10d: sample `40`, hit `0.375`, avg `-0.004775`, median `-0.007491`, mae `0.020202`
- 20d: sample `40`, hit `0.55`, avg `0.003591`, median `0.012958`, mae `0.031954`
- 60d: sample `40`, hit `0.6`, avg `0.023077`, median `0.037425`, mae `0.06529`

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
- 3d: sample `40`, hit `0.5`, avg `-0.00105`, median `0.004287`, mae `0.018571`
- 5d: sample `40`, hit `0.55`, avg `-0.000778`, median `0.002518`, mae `0.022097`
- 10d: sample `40`, hit `0.525`, avg `-0.004852`, median `0.000276`, mae `0.031573`
- 20d: sample `40`, hit `0.625`, avg `0.014286`, median `0.019201`, mae `0.048569`
- 60d: sample `40`, hit `0.775`, avg `0.0463`, median `0.050993`, mae `0.085465`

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
- 3d: sample `40`, hit `0.425`, avg `-0.00462`, median `-0.001811`, mae `0.012419`
- 5d: sample `40`, hit `0.425`, avg `-0.009131`, median `-0.006464`, mae `0.014641`
- 10d: sample `40`, hit `0.375`, avg `-0.004775`, median `-0.007491`, mae `0.020202`
- 20d: sample `40`, hit `0.55`, avg `0.003591`, median `0.012958`, mae `0.031954`
- 60d: sample `40`, hit `0.6`, avg `0.023077`, median `0.037425`, mae `0.06529`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.4625`, avg `-0.002835`, median `-0.001811`, mae `0.015495`
- 5d: sample `80`, hit `0.4875`, avg `-0.004954`, median `0.0`, mae `0.018369`
- 10d: sample `80`, hit `0.45`, avg `-0.004814`, median `-0.006017`, mae `0.025887`
- 20d: sample `80`, hit `0.5875`, avg `0.008938`, median `0.017416`, mae `0.040261`
- 60d: sample `80`, hit `0.6875`, avg `0.034688`, median `0.046132`, mae `0.075377`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.00462`, median `-0.001811`, mae `0.012419`
- 5d: sample `40`, hit `0.425`, avg `-0.009131`, median `-0.006464`, mae `0.014641`
- 10d: sample `40`, hit `0.375`, avg `-0.004775`, median `-0.007491`, mae `0.020202`
- 20d: sample `40`, hit `0.55`, avg `0.003591`, median `0.012958`, mae `0.031954`
- 60d: sample `40`, hit `0.6`, avg `0.023077`, median `0.037425`, mae `0.06529`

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
