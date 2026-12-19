# High Confidence Edge Report

Generated at: `2026-12-19T01:58:50.549854+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `288`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `historical_proxy_supports_higher_confidence_but_forward_validation_required`

## Forward Sample Gates

- 3d: completed `288`, gate `stronger_evidence`
- 5d: completed `288`, gate `stronger_evidence`
- 10d: completed `288`, gate `stronger_evidence`
- 20d: completed `288`, gate `stronger_evidence`
- 60d: completed `288`, gate `stronger_evidence`

## By Edge Status

### STRONG_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.45`, avg `-0.00402`, median `-0.007673`, mae `0.025042`
- 5d: sample `20`, hit `0.4`, avg `-0.004653`, median `-0.007497`, mae `0.026208`
- 10d: sample `20`, hit `0.55`, avg `0.005043`, median `0.020503`, mae `0.035457`
- 20d: sample `20`, hit `0.6`, avg `0.012184`, median `0.009812`, mae `0.048006`
- 60d: sample `20`, hit `0.75`, avg `0.04441`, median `0.069875`, mae `0.100099`

### MODERATE_EDGE
- sample_size: `60`
- 3d: sample `60`, hit `0.7333`, avg `0.010965`, median `0.012813`, mae `0.019697`
- 5d: sample `60`, hit `0.7167`, avg `0.013254`, median `0.013852`, mae `0.024884`
- 10d: sample `60`, hit `0.65`, avg `0.013322`, median `0.021169`, mae `0.041736`
- 20d: sample `60`, hit `0.8`, avg `0.038074`, median `0.03791`, mae `0.060005`
- 60d: sample `60`, hit `0.95`, avg `0.096733`, median `0.097048`, mae `0.098957`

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
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.75`, avg `0.012287`, median `0.022579`, mae `0.023076`
- 5d: sample `8`, hit `0.75`, avg `0.017124`, median `0.03199`, mae `0.029261`
- 10d: sample `8`, hit `0.75`, avg `0.02662`, median `0.041976`, mae `0.035746`
- 20d: sample `8`, hit `1.0`, avg `0.068245`, median `0.076296`, mae `0.068245`
- 60d: sample `8`, hit `1.0`, avg `0.104954`, median `0.099719`, mae `0.104954`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `0.004301`, median `0.010773`, mae `0.020343`
- 5d: sample `8`, hit `0.375`, avg `-0.005885`, median `-0.012276`, mae `0.021374`
- 10d: sample `8`, hit `0.5`, avg `0.004538`, median `9.9e-05`, mae `0.033737`
- 20d: sample `8`, hit `0.625`, avg `0.020502`, median `0.05004`, mae `0.05411`
- 60d: sample `8`, hit `0.875`, avg `0.067784`, median `0.104804`, mae `0.093179`

### confidence validation
- `{'strong_edge': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.45, 'avg_return': -0.00402, 'median_return': -0.007673, 'mean_absolute_return': 0.025042, 'max_adverse_excursion': -0.062191, 'max_favorable_excursion': 0.049473}, '5d': {'sample_size': 20, 'hit_rate': 0.4, 'avg_return': -0.004653, 'median_return': -0.007497, 'mean_absolute_return': 0.026208, 'max_adverse_excursion': -0.055579, 'max_favorable_excursion': 0.055415}, '10d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.005043, 'median_return': 0.020503, 'mean_absolute_return': 0.035457, 'max_adverse_excursion': -0.058014, 'max_favorable_excursion': 0.065859}, '20d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.012184, 'median_return': 0.009812, 'mean_absolute_return': 0.048006, 'max_adverse_excursion': -0.070246, 'max_favorable_excursion': 0.088538}, '60d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.04441, 'median_return': 0.069875, 'mean_absolute_return': 0.100099, 'max_adverse_excursion': -0.129489, 'max_favorable_excursion': 0.139575}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.7333, 'avg_return': 0.010965, 'median_return': 0.012813, 'mean_absolute_return': 0.019697, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 60, 'hit_rate': 0.7167, 'avg_return': 0.013254, 'median_return': 0.013852, 'mean_absolute_return': 0.024884, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 60, 'hit_rate': 0.65, 'avg_return': 0.013322, 'median_return': 0.021169, 'mean_absolute_return': 0.041736, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 60, 'hit_rate': 0.8, 'avg_return': 0.038074, 'median_return': 0.03791, 'mean_absolute_return': 0.060005, 'max_adverse_excursion': -0.090558, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.95, 'avg_return': 0.096733, 'median_return': 0.097048, 'mean_absolute_return': 0.098957, 'max_adverse_excursion': -0.035732, 'max_favorable_excursion': 0.258847}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.004301, 'median_return': 0.010773, 'mean_absolute_return': 0.020343, 'max_adverse_excursion': -0.027576, 'max_favorable_excursion': 0.049473}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.005885, 'median_return': -0.012276, 'mean_absolute_return': 0.021374, 'max_adverse_excursion': -0.040291, 'max_favorable_excursion': 0.03091}, '10d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.004538, 'median_return': 9.9e-05, 'mean_absolute_return': 0.033737, 'max_adverse_excursion': -0.058014, 'max_favorable_excursion': 0.065859}, '20d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.020502, 'median_return': 0.05004, 'mean_absolute_return': 0.05411, 'max_adverse_excursion': -0.050073, 'max_favorable_excursion': 0.088538}, '60d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.067784, 'median_return': 0.104804, 'mean_absolute_return': 0.093179, 'max_adverse_excursion': -0.101583, 'max_favorable_excursion': 0.135457}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.6806, 'avg_return': 0.007543, 'median_return': 0.012272, 'mean_absolute_return': 0.02111, 'max_adverse_excursion': -0.062191, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.6667, 'avg_return': 0.010406, 'median_return': 0.012091, 'mean_absolute_return': 0.025642, 'max_adverse_excursion': -0.055579, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.6389, 'avg_return': 0.011999, 'median_return': 0.021169, 'mean_absolute_return': 0.04088, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.7639, 'avg_return': 0.032834, 'median_return': 0.035222, 'mean_absolute_return': 0.057327, 'max_adverse_excursion': -0.090558, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.9028, 'avg_return': 0.085416, 'median_return': 0.095628, 'mean_absolute_return': 0.099916, 'max_adverse_excursion': -0.129489, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.6625}, '5d': {'sample_size': 80, 'hit_rate': 0.6375}, '10d': {'sample_size': 80, 'hit_rate': 0.625}, '20d': {'sample_size': 80, 'hit_rate': 0.75}, '60d': {'sample_size': 80, 'hit_rate': 0.9}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.4375, 'primary_minus_secondary': 0.225, 'both_hit': 24, 'both_miss': 16}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.6375, 'secondary_hit_rate': 0.4125, 'primary_minus_secondary': 0.225, 'both_hit': 22, 'both_miss': 18}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.625, 'secondary_hit_rate': 0.475, 'primary_minus_secondary': 0.15, 'both_hit': 24, 'both_miss': 16}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.75, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.3, 'both_hit': 28, 'both_miss': 12}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.9, 'secondary_hit_rate': 0.45, 'primary_minus_secondary': 0.45, 'both_hit': 34, 'both_miss': 6}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 80, 'non_close_call_sample_size': 0, 'close_call_metrics': {'sample_size': 80, 'by_horizon': {'3d': {'sample_size': 80, 'hit_rate': 0.6625, 'avg_return': 0.007219, 'median_return': 0.011957, 'mean_absolute_return': 0.021034, 'max_adverse_excursion': -0.062191, 'max_favorable_excursion': 0.049473}, '5d': {'sample_size': 80, 'hit_rate': 0.6375, 'avg_return': 0.008777, 'median_return': 0.010241, 'mean_absolute_return': 0.025215, 'max_adverse_excursion': -0.055579, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 80, 'hit_rate': 0.625, 'avg_return': 0.011253, 'median_return': 0.020503, 'mean_absolute_return': 0.040166, 'max_adverse_excursion': -0.156852, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 80, 'hit_rate': 0.75, 'avg_return': 0.031601, 'median_return': 0.035222, 'mean_absolute_return': 0.057005, 'max_adverse_excursion': -0.090558, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 80, 'hit_rate': 0.9, 'avg_return': 0.083653, 'median_return': 0.095628, 'mean_absolute_return': 0.099242, 'max_adverse_excursion': -0.129489, 'max_favorable_excursion': 0.258847}}}, 'non_close_call_metrics': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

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
- 3d: sample `60`, hit `0.7333`, avg `0.010965`, median `0.012813`, mae `0.019697`
- 5d: sample `60`, hit `0.7167`, avg `0.013254`, median `0.013852`, mae `0.024884`
- 10d: sample `60`, hit `0.65`, avg `0.013322`, median `0.021169`, mae `0.041736`
- 20d: sample `60`, hit `0.8`, avg `0.038074`, median `0.03791`, mae `0.060005`
- 60d: sample `60`, hit `0.95`, avg `0.096733`, median `0.097048`, mae `0.098957`

### breadth_confirmed_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_bounce_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.7333`, avg `0.010965`, median `0.012813`, mae `0.019697`
- 5d: sample `60`, hit `0.7167`, avg `0.013254`, median `0.013852`, mae `0.024884`
- 10d: sample `60`, hit `0.65`, avg `0.013322`, median `0.021169`, mae `0.041736`
- 20d: sample `60`, hit `0.8`, avg `0.038074`, median `0.03791`, mae `0.060005`
- 60d: sample `60`, hit `0.95`, avg `0.096733`, median `0.097048`, mae `0.098957`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.8`, avg `0.017229`, median `0.025479`, mae `0.025995`
- 5d: sample `20`, hit `0.85`, avg `0.023008`, median `0.029045`, mae `0.032174`
- 10d: sample `20`, hit `0.85`, avg `0.037766`, median `0.049849`, mae `0.055558`
- 20d: sample `20`, hit `0.9`, avg `0.073027`, median `0.066803`, mae `0.081231`
- 60d: sample `20`, hit `1.0`, avg `0.13932`, median `0.147287`, mae `0.13932`

### bounce_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_without_breadth_support
- sample_size: `80`
- 3d: sample `80`, hit `0.6625`, avg `0.007219`, median `0.011957`, mae `0.021034`
- 5d: sample `80`, hit `0.6375`, avg `0.008777`, median `0.010241`, mae `0.025215`
- 10d: sample `80`, hit `0.625`, avg `0.011253`, median `0.020503`, mae `0.040166`
- 20d: sample `80`, hit `0.75`, avg `0.031601`, median `0.035222`, mae `0.057005`
- 60d: sample `80`, hit `0.9`, avg `0.083653`, median `0.095628`, mae `0.099242`

### trend_reversal_with_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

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
- sample_size: `60`
- 3d: sample `60`, hit `0.7333`, avg `0.010965`, median `0.012813`, mae `0.019697`
- 5d: sample `60`, hit `0.7167`, avg `0.013254`, median `0.013852`, mae `0.024884`
- 10d: sample `60`, hit `0.65`, avg `0.013322`, median `0.021169`, mae `0.041736`
- 20d: sample `60`, hit `0.8`, avg `0.038074`, median `0.03791`, mae `0.060005`
- 60d: sample `60`, hit `0.95`, avg `0.096733`, median `0.097048`, mae `0.098957`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `60`
- 3d: sample `60`, hit `0.7333`, avg `0.010965`, median `0.012813`, mae `0.019697`
- 5d: sample `60`, hit `0.7167`, avg `0.013254`, median `0.013852`, mae `0.024884`
- 10d: sample `60`, hit `0.65`, avg `0.013322`, median `0.021169`, mae `0.041736`
- 20d: sample `60`, hit `0.8`, avg `0.038074`, median `0.03791`, mae `0.060005`
- 60d: sample `60`, hit `0.95`, avg `0.096733`, median `0.097048`, mae `0.098957`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.6625`, avg `0.007219`, median `0.011957`, mae `0.021034`
- 5d: sample `80`, hit `0.6375`, avg `0.008777`, median `0.010241`, mae `0.025215`
- 10d: sample `80`, hit `0.625`, avg `0.011253`, median `0.020503`, mae `0.040166`
- 20d: sample `80`, hit `0.75`, avg `0.031601`, median `0.035222`, mae `0.057005`
- 60d: sample `80`, hit `0.9`, avg `0.083653`, median `0.095628`, mae `0.099242`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.6625`, avg `0.007219`, median `0.011957`, mae `0.021034`
- 5d: sample `80`, hit `0.6375`, avg `0.008777`, median `0.010241`, mae `0.025215`
- 10d: sample `80`, hit `0.625`, avg `0.011253`, median `0.020503`, mae `0.040166`
- 20d: sample `80`, hit `0.75`, avg `0.031601`, median `0.035222`, mae `0.057005`
- 60d: sample `80`, hit `0.9`, avg `0.083653`, median `0.095628`, mae `0.099242`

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
