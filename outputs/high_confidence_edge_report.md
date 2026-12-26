# High Confidence Edge Report

Generated at: `2026-12-26T00:21:17.647163+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `304`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `304`, gate `stronger_evidence`
- 5d: completed `304`, gate `stronger_evidence`
- 10d: completed `304`, gate `stronger_evidence`
- 20d: completed `304`, gate `stronger_evidence`
- 60d: completed `304`, gate `stronger_evidence`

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
- 3d: sample `60`, hit `0.5333`, avg `-0.000996`, median `0.000766`, mae `0.015069`
- 5d: sample `60`, hit `0.5667`, avg `-0.00275`, median `0.001654`, mae `0.019219`
- 10d: sample `60`, hit `0.4333`, avg `-0.002374`, median `-0.006389`, mae `0.026395`
- 20d: sample `60`, hit `0.55`, avg `0.000133`, median `0.006993`, mae `0.040419`
- 60d: sample `60`, hit `0.5833`, avg `-0.004516`, median `0.012092`, mae `0.074991`

### WEAK_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.35`, avg `-0.00661`, median `-0.003723`, mae `0.011654`
- 5d: sample `20`, hit `0.3`, avg `-0.01568`, median `-0.009549`, mae `0.023196`
- 10d: sample `20`, hit `0.15`, avg `-0.031127`, median `-0.028831`, mae `0.034899`
- 20d: sample `20`, hit `0.25`, avg `-0.055958`, median `-0.050985`, mae `0.062411`
- 60d: sample `20`, hit `0.2`, avg `-0.067877`, median `-0.075654`, mae `0.093859`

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
- 3d: sample `8`, hit `0.375`, avg `-0.005093`, median `-0.00162`, mae `0.018294`
- 5d: sample `8`, hit `0.5`, avg `-0.002657`, median `0.018379`, mae `0.029127`
- 10d: sample `8`, hit `0.5`, avg `0.005167`, median `0.018897`, mae `0.037579`
- 20d: sample `8`, hit `0.625`, avg `-0.004506`, median `0.022652`, mae `0.052744`
- 60d: sample `8`, hit `0.375`, avg `-0.03281`, median `-0.03081`, mae `0.110889`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.005093`, median `-0.00162`, mae `0.018294`
- 5d: sample `8`, hit `0.5`, avg `-0.002657`, median `0.018379`, mae `0.029127`
- 10d: sample `8`, hit `0.5`, avg `0.005167`, median `0.018897`, mae `0.037579`
- 20d: sample `8`, hit `0.625`, avg `-0.004506`, median `0.022652`, mae `0.052744`
- 60d: sample `8`, hit `0.375`, avg `-0.03281`, median `-0.03081`, mae `0.110889`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': -0.000996, 'median_return': 0.000766, 'mean_absolute_return': 0.015069, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': -0.00275, 'median_return': 0.001654, 'mean_absolute_return': 0.019219, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': -0.002374, 'median_return': -0.006389, 'mean_absolute_return': 0.026395, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 60, 'hit_rate': 0.55, 'avg_return': 0.000133, 'median_return': 0.006993, 'mean_absolute_return': 0.040419, 'max_adverse_excursion': -0.162095, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.5833, 'avg_return': -0.004516, 'median_return': 0.012092, 'mean_absolute_return': 0.074991, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.005093, 'median_return': -0.00162, 'mean_absolute_return': 0.018294, 'max_adverse_excursion': -0.036428, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.002657, 'median_return': 0.018379, 'mean_absolute_return': 0.029127, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.005167, 'median_return': 0.018897, 'mean_absolute_return': 0.037579, 'max_adverse_excursion': -0.059371, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': -0.004506, 'median_return': 0.022652, 'mean_absolute_return': 0.052744, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.03281, 'median_return': -0.03081, 'mean_absolute_return': 0.110889, 'max_adverse_excursion': -0.158935, 'max_favorable_excursion': 0.134409}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': -0.002101, 'median_return': 0.000201, 'mean_absolute_return': 0.013762, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': -0.006352, 'median_return': 0.000415, 'mean_absolute_return': 0.019223, 'max_adverse_excursion': -0.070559, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.3472, 'avg_return': -0.011199, 'median_return': -0.01051, 'mean_absolute_return': 0.027514, 'max_adverse_excursion': -0.113292, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': -0.014932, 'median_return': -0.001666, 'mean_absolute_return': 0.045158, 'max_adverse_excursion': -0.162095, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5, 'avg_return': -0.018972, 'median_return': 0.00377, 'mean_absolute_return': 0.076243, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.5625}, '5d': {'sample_size': 80, 'hit_rate': 0.6}, '10d': {'sample_size': 80, 'hit_rate': 0.5375}, '20d': {'sample_size': 80, 'hit_rate': 0.6}, '60d': {'sample_size': 80, 'hit_rate': 0.6375}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.075, 'both_hit': 22, 'both_miss': 18}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.475, 'primary_minus_secondary': 0.125, 'both_hit': 23, 'both_miss': 17}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.3375, 'primary_minus_secondary': 0.2, 'both_hit': 15, 'both_miss': 25}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.15, 'both_hit': 22, 'both_miss': 18}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.6375, 'secondary_hit_rate': 0.3625, 'primary_minus_secondary': 0.275, 'both_hit': 20, 'both_miss': 20}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.002961, 'median_return': -0.003428, 'mean_absolute_return': 0.01442, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 40, 'hit_rate': 0.425, 'avg_return': -0.009583, 'median_return': -0.003585, 'mean_absolute_return': 0.02424, 'max_adverse_excursion': -0.070559, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 40, 'hit_rate': 0.35, 'avg_return': -0.015232, 'median_return': -0.015432, 'mean_absolute_return': 0.035724, 'max_adverse_excursion': -0.113292, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 40, 'hit_rate': 0.4, 'avg_return': -0.023925, 'median_return': -0.004315, 'mean_absolute_return': 0.059454, 'max_adverse_excursion': -0.162095, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': -0.025479, 'median_return': -0.02424, 'mean_absolute_return': 0.087435, 'max_adverse_excursion': -0.218462, 'max_favorable_excursion': 0.192595}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': -0.001838, 'median_return': 0.000766, 'mean_absolute_return': 0.014011, 'max_adverse_excursion': -0.038668, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': -0.002382, 'median_return': 0.001695, 'mean_absolute_return': 0.016187, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 40, 'hit_rate': 0.375, 'avg_return': -0.003892, 'median_return': -0.009882, 'mean_absolute_return': 0.021318, 'max_adverse_excursion': -0.06171, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.55, 'avg_return': -0.003854, 'median_return': 0.006421, 'mean_absolute_return': 0.03238, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': -0.015234, 'median_return': 0.00377, 'mean_absolute_return': 0.071981, 'max_adverse_excursion': -0.184479, 'max_favorable_excursion': 0.134409}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `-0.001838`, median `0.000766`, mae `0.014011`
- 5d: sample `40`, hit `0.575`, avg `-0.002382`, median `0.001695`, mae `0.016187`
- 10d: sample `40`, hit `0.375`, avg `-0.003892`, median `-0.009882`, mae `0.021318`
- 20d: sample `40`, hit `0.55`, avg `-0.003854`, median `0.006421`, mae `0.03238`
- 60d: sample `40`, hit `0.5`, avg `-0.015234`, median `0.00377`, mae `0.071981`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.425`, avg `-0.002961`, median `-0.003428`, mae `0.01442`
- 5d: sample `40`, hit `0.425`, avg `-0.009583`, median `-0.003585`, mae `0.02424`
- 10d: sample `40`, hit `0.35`, avg `-0.015232`, median `-0.015432`, mae `0.035724`
- 20d: sample `40`, hit `0.4`, avg `-0.023925`, median `-0.004315`, mae `0.059454`
- 60d: sample `40`, hit `0.475`, avg `-0.025479`, median `-0.02424`, mae `0.087435`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `-0.001838`, median `0.000766`, mae `0.014011`
- 5d: sample `40`, hit `0.575`, avg `-0.002382`, median `0.001695`, mae `0.016187`
- 10d: sample `40`, hit `0.375`, avg `-0.003892`, median `-0.009882`, mae `0.021318`
- 20d: sample `40`, hit `0.55`, avg `-0.003854`, median `0.006421`, mae `0.03238`
- 60d: sample `40`, hit `0.5`, avg `-0.015234`, median `0.00377`, mae `0.071981`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `0.000687`, median `0.002101`, mae `0.017185`
- 5d: sample `20`, hit `0.55`, avg `-0.003485`, median `0.001654`, mae `0.025284`
- 10d: sample `20`, hit `0.55`, avg `0.000664`, median `0.006604`, mae `0.036548`
- 20d: sample `20`, hit `0.55`, avg `0.008108`, median `0.010824`, mae `0.056496`
- 60d: sample `20`, hit `0.75`, avg `0.01692`, median `0.026715`, mae `0.081011`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `0.000687`, median `0.002101`, mae `0.017185`
- 5d: sample `20`, hit `0.55`, avg `-0.003485`, median `0.001654`, mae `0.025284`
- 10d: sample `20`, hit `0.55`, avg `0.000664`, median `0.006604`, mae `0.036548`
- 20d: sample `20`, hit `0.55`, avg `0.008108`, median `0.010824`, mae `0.056496`
- 60d: sample `20`, hit `0.75`, avg `0.01692`, median `0.026715`, mae `0.081011`

### bounce_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `-0.001838`, median `0.000766`, mae `0.014011`
- 5d: sample `40`, hit `0.575`, avg `-0.002382`, median `0.001695`, mae `0.016187`
- 10d: sample `40`, hit `0.375`, avg `-0.003892`, median `-0.009882`, mae `0.021318`
- 20d: sample `40`, hit `0.55`, avg `-0.003854`, median `0.006421`, mae `0.03238`
- 60d: sample `40`, hit `0.5`, avg `-0.015234`, median `0.00377`, mae `0.071981`

### bounce_without_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.5`, avg `0.000687`, median `0.002101`, mae `0.017185`
- 5d: sample `20`, hit `0.55`, avg `-0.003485`, median `0.001654`, mae `0.025284`
- 10d: sample `20`, hit `0.55`, avg `0.000664`, median `0.006604`, mae `0.036548`
- 20d: sample `20`, hit `0.55`, avg `0.008108`, median `0.010824`, mae `0.056496`
- 60d: sample `20`, hit `0.75`, avg `0.01692`, median `0.026715`, mae `0.081011`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `20`
- 3d: sample `20`, hit `0.35`, avg `-0.00661`, median `-0.003723`, mae `0.011654`
- 5d: sample `20`, hit `0.3`, avg `-0.01568`, median `-0.009549`, mae `0.023196`
- 10d: sample `20`, hit `0.15`, avg `-0.031127`, median `-0.028831`, mae `0.034899`
- 20d: sample `20`, hit `0.25`, avg `-0.055958`, median `-0.050985`, mae `0.062411`
- 60d: sample `20`, hit `0.2`, avg `-0.067877`, median `-0.075654`, mae `0.093859`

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
- 3d: sample `40`, hit `0.55`, avg `-0.001838`, median `0.000766`, mae `0.014011`
- 5d: sample `40`, hit `0.575`, avg `-0.002382`, median `0.001695`, mae `0.016187`
- 10d: sample `40`, hit `0.375`, avg `-0.003892`, median `-0.009882`, mae `0.021318`
- 20d: sample `40`, hit `0.55`, avg `-0.003854`, median `0.006421`, mae `0.03238`
- 60d: sample `40`, hit `0.5`, avg `-0.015234`, median `0.00377`, mae `0.071981`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.0024`, median `-0.0002`, mae `0.014215`
- 5d: sample `80`, hit `0.5`, avg `-0.005983`, median `0.000415`, mae `0.020213`
- 10d: sample `80`, hit `0.3625`, avg `-0.009562`, median `-0.01051`, mae `0.028521`
- 20d: sample `80`, hit `0.475`, avg `-0.013889`, median `-0.001203`, mae `0.045917`
- 60d: sample `80`, hit `0.4875`, avg `-0.020356`, median `-0.003049`, mae `0.079708`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `60`
- 3d: sample `60`, hit `0.5333`, avg `-0.000996`, median `0.000766`, mae `0.015069`
- 5d: sample `60`, hit `0.5667`, avg `-0.00275`, median `0.001654`, mae `0.019219`
- 10d: sample `60`, hit `0.4333`, avg `-0.002374`, median `-0.006389`, mae `0.026395`
- 20d: sample `60`, hit `0.55`, avg `0.000133`, median `0.006993`, mae `0.040419`
- 60d: sample `60`, hit `0.5833`, avg `-0.004516`, median `0.012092`, mae `0.074991`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.4875`, avg `-0.0024`, median `-0.0002`, mae `0.014215`
- 5d: sample `80`, hit `0.5`, avg `-0.005983`, median `0.000415`, mae `0.020213`
- 10d: sample `80`, hit `0.3625`, avg `-0.009562`, median `-0.01051`, mae `0.028521`
- 20d: sample `80`, hit `0.475`, avg `-0.013889`, median `-0.001203`, mae `0.045917`
- 60d: sample `80`, hit `0.4875`, avg `-0.020356`, median `-0.003049`, mae `0.079708`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `60`
- 3d: sample `60`, hit `0.5333`, avg `-0.000996`, median `0.000766`, mae `0.015069`
- 5d: sample `60`, hit `0.5667`, avg `-0.00275`, median `0.001654`, mae `0.019219`
- 10d: sample `60`, hit `0.4333`, avg `-0.002374`, median `-0.006389`, mae `0.026395`
- 20d: sample `60`, hit `0.55`, avg `0.000133`, median `0.006993`, mae `0.040419`
- 60d: sample `60`, hit `0.5833`, avg `-0.004516`, median `0.012092`, mae `0.074991`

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
