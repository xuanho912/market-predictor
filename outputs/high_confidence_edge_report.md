# High Confidence Edge Report

Generated at: `2026-12-08T14:55:55.967187+00:00`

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
- 3d: sample `80`, hit `0.3625`, avg `-0.005917`, median `-0.006846`, mae `0.019188`
- 5d: sample `80`, hit `0.475`, avg `-0.004439`, median `-0.004348`, mae `0.021044`
- 10d: sample `80`, hit `0.4875`, avg `0.002138`, median `-0.0004`, mae `0.028736`
- 20d: sample `80`, hit `0.575`, avg `0.01407`, median `0.028063`, mae `0.050066`
- 60d: sample `80`, hit `0.6375`, avg `0.036337`, median `0.059104`, mae `0.093643`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.25`, avg `-0.007401`, median `-0.007311`, mae `0.013601`
- 5d: sample `8`, hit `0.375`, avg `-0.012336`, median `-0.017712`, mae `0.017581`
- 10d: sample `8`, hit `0.25`, avg `-0.013411`, median `-0.013412`, mae `0.019134`
- 20d: sample `8`, hit `0.75`, avg `0.021413`, median `0.032299`, mae `0.026668`
- 60d: sample `8`, hit `0.875`, avg `0.048252`, median `0.063683`, mae `0.05417`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.125`, avg `-0.017179`, median `-0.010094`, mae `0.020359`
- 5d: sample `8`, hit `0.0`, avg `-0.025266`, median `-0.022326`, mae `0.025266`
- 10d: sample `8`, hit `0.25`, avg `-0.007062`, median `-0.006017`, mae `0.012435`
- 20d: sample `8`, hit `0.5`, avg `0.024474`, median `0.043456`, mae `0.043855`
- 60d: sample `8`, hit `0.5`, avg `0.04349`, median `0.099838`, mae `0.087059`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.017179, 'median_return': -0.010094, 'mean_absolute_return': 0.020359, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.01272}, '5d': {'sample_size': 8, 'hit_rate': 0.0, 'avg_return': -0.025266, 'median_return': -0.022326, 'mean_absolute_return': 0.025266, 'max_adverse_excursion': -0.040544, 'max_favorable_excursion': -0.00697}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.007062, 'median_return': -0.006017, 'mean_absolute_return': 0.012435, 'max_adverse_excursion': -0.030486, 'max_favorable_excursion': 0.015974}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.024474, 'median_return': 0.043456, 'mean_absolute_return': 0.043855, 'max_adverse_excursion': -0.034684, 'max_favorable_excursion': 0.092742}, '60d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.04349, 'median_return': 0.099838, 'mean_absolute_return': 0.087059, 'max_adverse_excursion': -0.055789, 'max_favorable_excursion': 0.156899}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.3889, 'avg_return': -0.004665, 'median_return': -0.005064, 'mean_absolute_return': 0.019058, 'max_adverse_excursion': -0.055386, 'max_favorable_excursion': 0.04966}, '5d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': -0.002125, 'median_return': 0.001087, 'mean_absolute_return': 0.020575, 'max_adverse_excursion': -0.059627, 'max_favorable_excursion': 0.047751}, '10d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': 0.00316, 'median_return': 0.000397, 'mean_absolute_return': 0.030547, 'max_adverse_excursion': -0.087598, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.5833, 'avg_return': 0.012914, 'median_return': 0.028063, 'mean_absolute_return': 0.050757, 'max_adverse_excursion': -0.179965, 'max_favorable_excursion': 0.152433}, '60d': {'sample_size': 72, 'hit_rate': 0.6528, 'avg_return': 0.035542, 'median_return': 0.059104, 'mean_absolute_return': 0.094374, 'max_adverse_excursion': -0.386383, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.6375}, '5d': {'sample_size': 80, 'hit_rate': 0.525}, '10d': {'sample_size': 80, 'hit_rate': 0.5125}, '20d': {'sample_size': 80, 'hit_rate': 0.425}, '60d': {'sample_size': 80, 'hit_rate': 0.3625}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.6375, 'secondary_hit_rate': 0.3625, 'primary_minus_secondary': 0.275, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_minus_secondary': 0.05, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_minus_secondary': -0.15, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_minus_secondary': -0.275, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 40, 'non_close_call_sample_size': 40, 'close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.4, 'avg_return': -0.004294, 'median_return': -0.002755, 'mean_absolute_return': 0.014354, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.023395}, '5d': {'sample_size': 40, 'hit_rate': 0.45, 'avg_return': -0.006735, 'median_return': -0.00697, 'mean_absolute_return': 0.018065, 'max_adverse_excursion': -0.049407, 'max_favorable_excursion': 0.047751}, '10d': {'sample_size': 40, 'hit_rate': 0.475, 'avg_return': -0.00194, 'median_return': -0.0004, 'mean_absolute_return': 0.020785, 'max_adverse_excursion': -0.062837, 'max_favorable_excursion': 0.059136}, '20d': {'sample_size': 40, 'hit_rate': 0.65, 'avg_return': 0.023669, 'median_return': 0.032299, 'mean_absolute_return': 0.03647, 'max_adverse_excursion': -0.065343, 'max_favorable_excursion': 0.092742}, '60d': {'sample_size': 40, 'hit_rate': 0.7, 'avg_return': 0.047972, 'median_return': 0.063683, 'mean_absolute_return': 0.075159, 'max_adverse_excursion': -0.089779, 'max_favorable_excursion': 0.156899}}}, 'non_close_call_metrics': {'sample_size': 40, 'by_horizon': {'3d': {'sample_size': 40, 'hit_rate': 0.325, 'avg_return': -0.00754, 'median_return': -0.009418, 'mean_absolute_return': 0.024023, 'max_adverse_excursion': -0.055386, 'max_favorable_excursion': 0.04966}, '5d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': -0.002144, 'median_return': 0.000591, 'mean_absolute_return': 0.024024, 'max_adverse_excursion': -0.059627, 'max_favorable_excursion': 0.0446}, '10d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': 0.006215, 'median_return': 0.00078, 'mean_absolute_return': 0.036687, 'max_adverse_excursion': -0.087598, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 40, 'hit_rate': 0.5, 'avg_return': 0.00447, 'median_return': 0.017719, 'mean_absolute_return': 0.063663, 'max_adverse_excursion': -0.179965, 'max_favorable_excursion': 0.152433}, '60d': {'sample_size': 40, 'hit_rate': 0.575, 'avg_return': 0.024701, 'median_return': 0.059007, 'mean_absolute_return': 0.112126, 'max_adverse_excursion': -0.386383, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.4`, avg `-0.004294`, median `-0.002755`, mae `0.014354`
- 5d: sample `40`, hit `0.45`, avg `-0.006735`, median `-0.00697`, mae `0.018065`
- 10d: sample `40`, hit `0.475`, avg `-0.00194`, median `-0.0004`, mae `0.020785`
- 20d: sample `40`, hit `0.65`, avg `0.023669`, median `0.032299`, mae `0.03647`
- 60d: sample `40`, hit `0.7`, avg `0.047972`, median `0.063683`, mae `0.075159`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.325`, avg `-0.00754`, median `-0.009418`, mae `0.024023`
- 5d: sample `40`, hit `0.5`, avg `-0.002144`, median `0.000591`, mae `0.024024`
- 10d: sample `40`, hit `0.5`, avg `0.006215`, median `0.00078`, mae `0.036687`
- 20d: sample `40`, hit `0.5`, avg `0.00447`, median `0.017719`, mae `0.063663`
- 60d: sample `40`, hit `0.575`, avg `0.024701`, median `0.059007`, mae `0.112126`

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
- 3d: sample `40`, hit `0.325`, avg `-0.00754`, median `-0.009418`, mae `0.024023`
- 5d: sample `40`, hit `0.5`, avg `-0.002144`, median `0.000591`, mae `0.024024`
- 10d: sample `40`, hit `0.5`, avg `0.006215`, median `0.00078`, mae `0.036687`
- 20d: sample `40`, hit `0.5`, avg `0.00447`, median `0.017719`, mae `0.063663`
- 60d: sample `40`, hit `0.575`, avg `0.024701`, median `0.059007`, mae `0.112126`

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
- 3d: sample `40`, hit `0.4`, avg `-0.004294`, median `-0.002755`, mae `0.014354`
- 5d: sample `40`, hit `0.45`, avg `-0.006735`, median `-0.00697`, mae `0.018065`
- 10d: sample `40`, hit `0.475`, avg `-0.00194`, median `-0.0004`, mae `0.020785`
- 20d: sample `40`, hit `0.65`, avg `0.023669`, median `0.032299`, mae `0.03647`
- 60d: sample `40`, hit `0.7`, avg `0.047972`, median `0.063683`, mae `0.075159`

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
