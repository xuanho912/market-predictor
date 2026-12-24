# High Confidence Edge Report

Generated at: `2026-12-24T01:58:25.351215+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `300`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `historical_proxy_supports_higher_confidence_but_forward_validation_required`

## Forward Sample Gates

- 3d: completed `300`, gate `stronger_evidence`
- 5d: completed `300`, gate `stronger_evidence`
- 10d: completed `300`, gate `stronger_evidence`
- 20d: completed `300`, gate `stronger_evidence`
- 60d: completed `300`, gate `stronger_evidence`

## By Edge Status

### STRONG_EDGE
- sample_size: `40`
- 3d: sample `40`, hit `0.8`, avg `0.00943`, median `0.012355`, mae `0.015666`
- 5d: sample `40`, hit `0.75`, avg `0.01244`, median `0.012953`, mae `0.01944`
- 10d: sample `40`, hit `0.775`, avg `0.015405`, median `0.013069`, mae `0.023207`
- 20d: sample `40`, hit `0.95`, avg `0.044021`, median `0.039296`, mae `0.044521`
- 60d: sample `40`, hit `0.975`, avg `0.091456`, median `0.095628`, mae `0.092496`

### MODERATE_EDGE
- sample_size: `40`
- 3d: sample `40`, hit `0.725`, avg `0.008663`, median `0.011482`, mae `0.02097`
- 5d: sample `40`, hit `0.575`, avg `0.009454`, median `0.009077`, mae `0.027742`
- 10d: sample `40`, hit `0.7`, avg `0.018467`, median `0.021169`, mae `0.046158`
- 20d: sample `40`, hit `0.7`, avg `0.038456`, median `0.046233`, mae `0.066643`
- 60d: sample `40`, hit `0.725`, avg `0.073334`, median `0.114354`, mae `0.110369`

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
- 3d: sample `8`, hit `0.875`, avg `0.015109`, median `0.022579`, mae `0.02339`
- 5d: sample `8`, hit `0.875`, avg `0.021191`, median `0.03199`, mae `0.027754`
- 10d: sample `8`, hit `0.875`, avg `0.027561`, median `0.041976`, mae `0.035183`
- 20d: sample `8`, hit `1.0`, avg `0.061801`, median `0.075995`, mae `0.061801`
- 60d: sample `8`, hit `1.0`, avg `0.097673`, median `0.097048`, mae `0.097673`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `1.0`, avg `0.013196`, median `0.011414`, mae `0.013196`
- 5d: sample `8`, hit `0.875`, avg `0.015921`, median `0.012953`, mae `0.017537`
- 10d: sample `8`, hit `0.75`, avg `0.020788`, median `0.023034`, mae `0.022714`
- 20d: sample `8`, hit `1.0`, avg `0.033716`, median `0.035222`, mae `0.033716`
- 60d: sample `8`, hit `0.875`, avg `0.076339`, median `0.090809`, mae `0.081542`

### confidence validation
- `{'strong_edge': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.8, 'avg_return': 0.00943, 'median_return': 0.012355, 'mean_absolute_return': 0.015666, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.75, 'avg_return': 0.01244, 'median_return': 0.012953, 'mean_absolute_return': 0.01944, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.053457}, '10d': {'sample_size': 40, 'hit_rate': 0.775, 'avg_return': 0.015405, 'median_return': 0.013069, 'mean_absolute_return': 0.023207, 'max_adverse_excursion': -0.055394, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.95, 'avg_return': 0.044021, 'median_return': 0.039296, 'mean_absolute_return': 0.044521, 'max_adverse_excursion': -0.005283, 'max_favorable_excursion': 0.097919}, '60d': {'sample_size': 40, 'hit_rate': 0.975, 'avg_return': 0.091456, 'median_return': 0.095628, 'mean_absolute_return': 0.092496, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.144029}}}, 'moderate_edge': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.008663, 'median_return': 0.011482, 'mean_absolute_return': 0.02097, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.009454, 'median_return': 0.009077, 'mean_absolute_return': 0.027742, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.018467, 'median_return': 0.021169, 'mean_absolute_return': 0.046158, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.038456, 'median_return': 0.046233, 'mean_absolute_return': 0.066643, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.073334, 'median_return': 0.114354, 'mean_absolute_return': 0.110369, 'max_adverse_excursion': -0.101583, 'max_favorable_excursion': 0.232234}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.013196, 'median_return': 0.011414, 'mean_absolute_return': 0.013196, 'max_adverse_excursion': 0.006198, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.015921, 'median_return': 0.012953, 'mean_absolute_return': 0.017537, 'max_adverse_excursion': -0.006464, 'max_favorable_excursion': 0.032907}, '10d': {'sample_size': 8, 'hit_rate': 0.75, 'avg_return': 0.020788, 'median_return': 0.023034, 'mean_absolute_return': 0.022714, 'max_adverse_excursion': -0.007491, 'max_favorable_excursion': 0.059044}, '20d': {'sample_size': 8, 'hit_rate': 1.0, 'avg_return': 0.033716, 'median_return': 0.035222, 'mean_absolute_return': 0.033716, 'max_adverse_excursion': 0.019193, 'max_favorable_excursion': 0.048825}, '60d': {'sample_size': 8, 'hit_rate': 0.875, 'avg_return': 0.076339, 'median_return': 0.090809, 'mean_absolute_return': 0.081542, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.119181}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.7361, 'avg_return': 0.008586, 'median_return': 0.012525, 'mean_absolute_return': 0.018887, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 72, 'hit_rate': 0.6389, 'avg_return': 0.010395, 'median_return': 0.010241, 'mean_absolute_return': 0.024263, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 72, 'hit_rate': 0.7361, 'avg_return': 0.016508, 'median_return': 0.013997, 'mean_absolute_return': 0.036012, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 72, 'hit_rate': 0.8056, 'avg_return': 0.042074, 'median_return': 0.046233, 'mean_absolute_return': 0.058011, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.8472, 'avg_return': 0.083068, 'median_return': 0.099719, 'mean_absolute_return': 0.103643, 'max_adverse_excursion': -0.101583, 'max_favorable_excursion': 0.232234}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.7625}, '5d': {'sample_size': 80, 'hit_rate': 0.6625}, '10d': {'sample_size': 80, 'hit_rate': 0.7375}, '20d': {'sample_size': 80, 'hit_rate': 0.825}, '60d': {'sample_size': 80, 'hit_rate': 0.85}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.7625, 'secondary_hit_rate': 0.7625, 'primary_minus_secondary': 0.0, 'both_hit': 61, 'both_miss': 19}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.6625, 'primary_minus_secondary': 0.0, 'both_hit': 53, 'both_miss': 27}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.7375, 'secondary_hit_rate': 0.7375, 'primary_minus_secondary': 0.0, 'both_hit': 59, 'both_miss': 21}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.825, 'secondary_hit_rate': 0.825, 'primary_minus_secondary': 0.0, 'both_hit': 66, 'both_miss': 14}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.85, 'secondary_hit_rate': 0.85, 'primary_minus_secondary': 0.0, 'both_hit': 68, 'both_miss': 12}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.008663, 'median_return': 0.011482, 'mean_absolute_return': 0.02097, 'max_adverse_excursion': -0.04969, 'max_favorable_excursion': 0.047995}, '5d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.009454, 'median_return': 0.009077, 'mean_absolute_return': 0.027742, 'max_adverse_excursion': -0.04207, 'max_favorable_excursion': 0.062217}, '10d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.018467, 'median_return': 0.021169, 'mean_absolute_return': 0.046158, 'max_adverse_excursion': -0.158305, 'max_favorable_excursion': 0.099048}, '20d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.038456, 'median_return': 0.046233, 'mean_absolute_return': 0.066643, 'max_adverse_excursion': -0.084015, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 40, 'hit_rate': 0.725, 'avg_return': 0.073334, 'median_return': 0.114354, 'mean_absolute_return': 0.110369, 'max_adverse_excursion': -0.101583, 'max_favorable_excursion': 0.232234}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.8, 'avg_return': 0.00943, 'median_return': 0.012355, 'mean_absolute_return': 0.015666, 'max_adverse_excursion': -0.033125, 'max_favorable_excursion': 0.032414}, '5d': {'sample_size': 40, 'hit_rate': 0.75, 'avg_return': 0.01244, 'median_return': 0.012953, 'mean_absolute_return': 0.01944, 'max_adverse_excursion': -0.026253, 'max_favorable_excursion': 0.053457}, '10d': {'sample_size': 40, 'hit_rate': 0.775, 'avg_return': 0.015405, 'median_return': 0.013069, 'mean_absolute_return': 0.023207, 'max_adverse_excursion': -0.055394, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 40, 'hit_rate': 0.95, 'avg_return': 0.044021, 'median_return': 0.039296, 'mean_absolute_return': 0.044521, 'max_adverse_excursion': -0.005283, 'max_favorable_excursion': 0.097919}, '60d': {'sample_size': 40, 'hit_rate': 0.975, 'avg_return': 0.091456, 'median_return': 0.095628, 'mean_absolute_return': 0.092496, 'max_adverse_excursion': -0.020815, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.8`, avg `0.00943`, median `0.012355`, mae `0.015666`
- 5d: sample `40`, hit `0.75`, avg `0.01244`, median `0.012953`, mae `0.01944`
- 10d: sample `40`, hit `0.775`, avg `0.015405`, median `0.013069`, mae `0.023207`
- 20d: sample `40`, hit `0.95`, avg `0.044021`, median `0.039296`, mae `0.044521`
- 60d: sample `40`, hit `0.975`, avg `0.091456`, median `0.095628`, mae `0.092496`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.017747`, median `0.022448`, mae `0.024341`
- 5d: sample `20`, hit `0.75`, avg `0.022211`, median `0.025024`, mae `0.030947`
- 10d: sample `20`, hit `0.85`, avg `0.034162`, median `0.046055`, mae `0.050045`
- 20d: sample `20`, hit `0.9`, avg `0.069931`, median `0.058246`, mae `0.078938`
- 60d: sample `20`, hit `0.85`, avg `0.114281`, median `0.147287`, mae `0.129757`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.8`, avg `0.00943`, median `0.012355`, mae `0.015666`
- 5d: sample `40`, hit `0.75`, avg `0.01244`, median `0.012953`, mae `0.01944`
- 10d: sample `40`, hit `0.775`, avg `0.015405`, median `0.013069`, mae `0.023207`
- 20d: sample `40`, hit `0.95`, avg `0.044021`, median `0.039296`, mae `0.044521`
- 60d: sample `40`, hit `0.975`, avg `0.091456`, median `0.095628`, mae `0.092496`

### breadth_conflicted_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.017747`, median `0.022448`, mae `0.024341`
- 5d: sample `20`, hit `0.75`, avg `0.022211`, median `0.025024`, mae `0.030947`
- 10d: sample `20`, hit `0.85`, avg `0.034162`, median `0.046055`, mae `0.050045`
- 20d: sample `20`, hit `0.9`, avg `0.069931`, median `0.058246`, mae `0.078938`
- 60d: sample `20`, hit `0.85`, avg `0.114281`, median `0.147287`, mae `0.129757`

### breadth_confirmed_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_conflicted_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.9`, avg `0.017747`, median `0.022448`, mae `0.024341`
- 5d: sample `20`, hit `0.75`, avg `0.022211`, median `0.025024`, mae `0.030947`
- 10d: sample `20`, hit `0.85`, avg `0.034162`, median `0.046055`, mae `0.050045`
- 20d: sample `20`, hit `0.9`, avg `0.069931`, median `0.058246`, mae `0.078938`
- 60d: sample `20`, hit `0.85`, avg `0.114281`, median `0.147287`, mae `0.129757`

### bounce_with_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.8`, avg `0.00943`, median `0.012355`, mae `0.015666`
- 5d: sample `40`, hit `0.75`, avg `0.01244`, median `0.012953`, mae `0.01944`
- 10d: sample `40`, hit `0.775`, avg `0.015405`, median `0.013069`, mae `0.023207`
- 20d: sample `40`, hit `0.95`, avg `0.044021`, median `0.039296`, mae `0.044521`
- 60d: sample `40`, hit `0.975`, avg `0.091456`, median `0.095628`, mae `0.092496`

### bounce_without_breadth_support
- sample_size: `40`
- 3d: sample `40`, hit `0.725`, avg `0.008663`, median `0.011482`, mae `0.02097`
- 5d: sample `40`, hit `0.575`, avg `0.009454`, median `0.009077`, mae `0.027742`
- 10d: sample `40`, hit `0.7`, avg `0.018467`, median `0.021169`, mae `0.046158`
- 20d: sample `40`, hit `0.7`, avg `0.038456`, median `0.046233`, mae `0.066643`
- 60d: sample `40`, hit `0.725`, avg `0.073334`, median `0.114354`, mae `0.110369`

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
- sample_size: `40`
- 3d: sample `40`, hit `0.8`, avg `0.00943`, median `0.012355`, mae `0.015666`
- 5d: sample `40`, hit `0.75`, avg `0.01244`, median `0.012953`, mae `0.01944`
- 10d: sample `40`, hit `0.775`, avg `0.015405`, median `0.013069`, mae `0.023207`
- 20d: sample `40`, hit `0.95`, avg `0.044021`, median `0.039296`, mae `0.044521`
- 60d: sample `40`, hit `0.975`, avg `0.091456`, median `0.095628`, mae `0.092496`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.7625`, avg `0.009047`, median `0.012272`, mae `0.018318`
- 5d: sample `80`, hit `0.6625`, avg `0.010947`, median `0.011604`, mae `0.023591`
- 10d: sample `80`, hit `0.7375`, avg `0.016936`, median `0.01704`, mae `0.034683`
- 20d: sample `80`, hit `0.825`, avg `0.041238`, median `0.039296`, mae `0.055582`
- 60d: sample `80`, hit `0.85`, avg `0.082395`, median `0.097048`, mae `0.101433`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `80`
- 3d: sample `80`, hit `0.7625`, avg `0.009047`, median `0.012272`, mae `0.018318`
- 5d: sample `80`, hit `0.6625`, avg `0.010947`, median `0.011604`, mae `0.023591`
- 10d: sample `80`, hit `0.7375`, avg `0.016936`, median `0.01704`, mae `0.034683`
- 20d: sample `80`, hit `0.825`, avg `0.041238`, median `0.039296`, mae `0.055582`
- 60d: sample `80`, hit `0.85`, avg `0.082395`, median `0.097048`, mae `0.101433`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `80`
- 3d: sample `80`, hit `0.7625`, avg `0.009047`, median `0.012272`, mae `0.018318`
- 5d: sample `80`, hit `0.6625`, avg `0.010947`, median `0.011604`, mae `0.023591`
- 10d: sample `80`, hit `0.7375`, avg `0.016936`, median `0.01704`, mae `0.034683`
- 20d: sample `80`, hit `0.825`, avg `0.041238`, median `0.039296`, mae `0.055582`
- 60d: sample `80`, hit `0.85`, avg `0.082395`, median `0.097048`, mae `0.101433`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `80`
- 3d: sample `80`, hit `0.7625`, avg `0.009047`, median `0.012272`, mae `0.018318`
- 5d: sample `80`, hit `0.6625`, avg `0.010947`, median `0.011604`, mae `0.023591`
- 10d: sample `80`, hit `0.7375`, avg `0.016936`, median `0.01704`, mae `0.034683`
- 20d: sample `80`, hit `0.825`, avg `0.041238`, median `0.039296`, mae `0.055582`
- 60d: sample `80`, hit `0.85`, avg `0.082395`, median `0.097048`, mae `0.101433`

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
