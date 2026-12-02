# High Confidence Edge Report

Generated at: `2026-12-02T17:02:52.741205+00:00`

Status: `historical_proxy_and_forward_pending`
Sample size: `80`
Forward completed sample size: `240`
Forward validation notice: `Forward samples have started to mature, but alpha status remains research-only until stability is proven.`
Conclusion: `not_enough_strong_edge_samples`

## Forward Sample Gates

- 3d: completed `240`, gate `stronger_evidence`
- 5d: completed `240`, gate `stronger_evidence`
- 10d: completed `240`, gate `stronger_evidence`
- 20d: completed `240`, gate `stronger_evidence`
- 60d: completed `240`, gate `stronger_evidence`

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
- sample_size: `20`
- 3d: sample `20`, hit `0.3`, avg `-0.008449`, median `-0.009383`, mae `0.019296`
- 5d: sample `20`, hit `0.35`, avg `-0.012977`, median `-0.013034`, mae `0.022934`
- 10d: sample `20`, hit `0.15`, avg `-0.011794`, median `-0.015123`, mae `0.023368`
- 20d: sample `20`, hit `0.5`, avg `0.003516`, median `0.012958`, mae `0.041847`
- 60d: sample `20`, hit `0.55`, avg `0.014489`, median `0.037425`, mae `0.082674`

### NO_EDGE
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### RISK_WARNING
- sample_size: `60`
- 3d: sample `60`, hit `0.45`, avg `0.003159`, median `-0.002654`, mae `0.020254`
- 5d: sample `60`, hit `0.5167`, avg `0.002608`, median `0.003026`, mae `0.024502`
- 10d: sample `60`, hit `0.4`, avg `0.001467`, median `-0.011099`, mae `0.034146`
- 20d: sample `60`, hit `0.5167`, avg `0.014716`, median `0.01011`, mae `0.050654`
- 60d: sample `60`, hit `0.5167`, avg `0.008181`, median `0.003374`, mae `0.094317`

## Top Confirmation / Confidence Buckets

### signal_confirmation_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.375`, avg `-0.002751`, median `-0.003823`, mae `0.017129`
- 5d: sample `8`, hit `0.25`, avg `-0.000966`, median `-0.004858`, mae `0.021055`
- 10d: sample `8`, hit `0.375`, avg `-0.007901`, median `-0.027071`, mae `0.034915`
- 20d: sample `8`, hit `0.5`, avg `0.002467`, median `0.013823`, mae `0.047001`
- 60d: sample `8`, hit `0.375`, avg `-0.030667`, median `-0.036478`, mae `0.091055`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.125`, avg `-0.016327`, median `-0.010094`, mae `0.02133`
- 5d: sample `8`, hit `0.125`, avg `-0.02281`, median `-0.022865`, mae `0.024078`
- 10d: sample `8`, hit `0.0`, avg `-0.014143`, median `-0.011432`, mae `0.014143`
- 20d: sample `8`, hit `0.375`, avg `0.008895`, median `-0.001666`, mae `0.028334`
- 60d: sample `8`, hit `0.5`, avg `0.017117`, median `0.037425`, mae `0.064739`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.016327, 'median_return': -0.010094, 'mean_absolute_return': 0.02133, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.020012}, '5d': {'sample_size': 8, 'hit_rate': 0.125, 'avg_return': -0.02281, 'median_return': -0.022865, 'mean_absolute_return': 0.024078, 'max_adverse_excursion': -0.040544, 'max_favorable_excursion': 0.005072}, '10d': {'sample_size': 8, 'hit_rate': 0.0, 'avg_return': -0.014143, 'median_return': -0.011432, 'mean_absolute_return': 0.014143, 'max_adverse_excursion': -0.030486, 'max_favorable_excursion': -0.005891}, '20d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': 0.008895, 'median_return': -0.001666, 'mean_absolute_return': 0.028334, 'max_adverse_excursion': -0.033249, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.017117, 'median_return': 0.037425, 'mean_absolute_return': 0.064739, 'max_adverse_excursion': -0.055789, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.4444, 'avg_return': 0.0021, 'median_return': -0.001658, 'mean_absolute_return': 0.019869, 'max_adverse_excursion': -0.036428, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 72, 'hit_rate': 0.5139, 'avg_return': 0.001103, 'median_return': 0.001695, 'mean_absolute_return': 0.024114, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 72, 'hit_rate': 0.375, 'avg_return': -0.000482, 'median_return': -0.013558, 'mean_absolute_return': 0.033375, 'max_adverse_excursion': -0.065085, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.012252, 'median_return': 0.012291, 'mean_absolute_return': 0.050687, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': 0.008941, 'median_return': 0.004409, 'mean_absolute_return': 0.09437, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4875}, '5d': {'sample_size': 80, 'hit_rate': 0.45}, '10d': {'sample_size': 80, 'hit_rate': 0.4875}, '20d': {'sample_size': 80, 'hit_rate': 0.4875}, '60d': {'sample_size': 80, 'hit_rate': 0.5}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 0, 'both_miss': 0}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_minus_secondary': -0.1, 'both_hit': 0, 'both_miss': 0}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 0, 'both_miss': 0}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 0, 'both_miss': 0}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_minus_secondary': 0.0, 'both_hit': 0, 'both_miss': 0}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 60, 'non_close_call_sample_size': 20, 'close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.3, 'avg_return': -0.005655, 'median_return': -0.007357, 'mean_absolute_return': 0.017344, 'max_adverse_excursion': -0.039566, 'max_favorable_excursion': 0.049303}, '5d': {'sample_size': 60, 'hit_rate': 0.3833, 'avg_return': -0.008869, 'median_return': -0.013034, 'mean_absolute_return': 0.020651, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061998}, '10d': {'sample_size': 60, 'hit_rate': 0.25, 'avg_return': -0.011157, 'median_return': -0.015783, 'mean_absolute_return': 0.025197, 'max_adverse_excursion': -0.062837, 'max_favorable_excursion': 0.099025}, '20d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': 0.004556, 'median_return': 0.000245, 'mean_absolute_return': 0.041979, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.105019}, '60d': {'sample_size': 60, 'hit_rate': 0.5, 'avg_return': 0.003639, 'median_return': 0.002294, 'mean_absolute_return': 0.076075, 'max_adverse_excursion': -0.182805, 'max_favorable_excursion': 0.186083}}}, 'non_close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.017993, 'median_return': 0.032552, 'mean_absolute_return': 0.028026, 'max_adverse_excursion': -0.035222, 'max_favorable_excursion': 0.047314}, '5d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.021455, 'median_return': 0.039789, 'mean_absolute_return': 0.034487, 'max_adverse_excursion': -0.032427, 'max_favorable_excursion': 0.067976}, '10d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.026077, 'median_return': 0.039397, 'mean_absolute_return': 0.050214, 'max_adverse_excursion': -0.065085, 'max_favorable_excursion': 0.109183}, '20d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.033998, 'median_return': 0.017719, 'mean_absolute_return': 0.067872, 'max_adverse_excursion': -0.090818, 'max_favorable_excursion': 0.158039}, '60d': {'sample_size': 20, 'hit_rate': 0.6, 'avg_return': 0.028116, 'median_return': 0.055167, 'mean_absolute_return': 0.1374, 'max_adverse_excursion': -0.215027, 'max_favorable_excursion': 0.258847}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `60`
- 3d: sample `60`, hit `0.3`, avg `-0.005655`, median `-0.007357`, mae `0.017344`
- 5d: sample `60`, hit `0.3833`, avg `-0.008869`, median `-0.013034`, mae `0.020651`
- 10d: sample `60`, hit `0.25`, avg `-0.011157`, median `-0.015783`, mae `0.025197`
- 20d: sample `60`, hit `0.5`, avg `0.004556`, median `0.000245`, mae `0.041979`
- 60d: sample `60`, hit `0.5`, avg `0.003639`, median `0.002294`, mae `0.076075`

### breadth_conflicted_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.75`, avg `0.017993`, median `0.032552`, mae `0.028026`
- 5d: sample `20`, hit `0.75`, avg `0.021455`, median `0.039789`, mae `0.034487`
- 10d: sample `20`, hit `0.6`, avg `0.026077`, median `0.039397`, mae `0.050214`
- 20d: sample `20`, hit `0.55`, avg `0.033998`, median `0.017719`, mae `0.067872`
- 60d: sample `20`, hit `0.6`, avg `0.028116`, median `0.055167`, mae `0.1374`

### breadth_confirmed_bounce_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.3`, avg `-0.008449`, median `-0.009383`, mae `0.019296`
- 5d: sample `20`, hit `0.35`, avg `-0.012977`, median `-0.013034`, mae `0.022934`
- 10d: sample `20`, hit `0.15`, avg `-0.011794`, median `-0.015123`, mae `0.023368`
- 20d: sample `20`, hit `0.5`, avg `0.003516`, median `0.012958`, mae `0.041847`
- 60d: sample `20`, hit `0.55`, avg `0.014489`, median `0.037425`, mae `0.082674`

### breadth_conflicted_bounce_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### breadth_confirmed_reversal_signals
- sample_size: `20`
- 3d: sample `20`, hit `0.3`, avg `-0.008449`, median `-0.009383`, mae `0.019296`
- 5d: sample `20`, hit `0.35`, avg `-0.012977`, median `-0.013034`, mae `0.022934`
- 10d: sample `20`, hit `0.15`, avg `-0.011794`, median `-0.015123`, mae `0.023368`
- 20d: sample `20`, hit `0.5`, avg `0.003516`, median `0.012958`, mae `0.041847`
- 60d: sample `20`, hit `0.55`, avg `0.014489`, median `0.037425`, mae `0.082674`

### breadth_conflicted_reversal_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.3`, avg `-0.008449`, median `-0.009383`, mae `0.019296`
- 5d: sample `20`, hit `0.35`, avg `-0.012977`, median `-0.013034`, mae `0.022934`
- 10d: sample `20`, hit `0.15`, avg `-0.011794`, median `-0.015123`, mae `0.023368`
- 20d: sample `20`, hit `0.5`, avg `0.003516`, median `0.012958`, mae `0.041847`
- 60d: sample `20`, hit `0.55`, avg `0.014489`, median `0.037425`, mae `0.082674`

### bounce_without_breadth_support
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### trend_reversal_with_breadth_support
- sample_size: `20`
- 3d: sample `20`, hit `0.3`, avg `-0.008449`, median `-0.009383`, mae `0.019296`
- 5d: sample `20`, hit `0.35`, avg `-0.012977`, median `-0.013034`, mae `0.022934`
- 10d: sample `20`, hit `0.15`, avg `-0.011794`, median `-0.015123`, mae `0.023368`
- 20d: sample `20`, hit `0.5`, avg `0.003516`, median `0.012958`, mae `0.041847`
- 60d: sample `20`, hit `0.55`, avg `0.014489`, median `0.037425`, mae `0.082674`

### failed_bounce_risk_with_breadth_conflict
- sample_size: `20`
- 3d: sample `20`, hit `0.75`, avg `0.017993`, median `0.032552`, mae `0.028026`
- 5d: sample `20`, hit `0.75`, avg `0.021455`, median `0.039789`, mae `0.034487`
- 10d: sample `20`, hit `0.6`, avg `0.026077`, median `0.039397`, mae `0.050214`
- 20d: sample `20`, hit `0.55`, avg `0.033998`, median `0.017719`, mae `0.067872`
- 60d: sample `20`, hit `0.6`, avg `0.028116`, median `0.055167`, mae `0.1374`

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
- sample_size: `60`
- 3d: sample `60`, hit `0.3`, avg `-0.005655`, median `-0.007357`, mae `0.017344`
- 5d: sample `60`, hit `0.3833`, avg `-0.008869`, median `-0.013034`, mae `0.020651`
- 10d: sample `60`, hit `0.25`, avg `-0.011157`, median `-0.015783`, mae `0.025197`
- 20d: sample `60`, hit `0.5`, avg `0.004556`, median `0.000245`, mae `0.041979`
- 60d: sample `60`, hit `0.5`, avg `0.003639`, median `0.002294`, mae `0.076075`

### surface_only_strength
- sample_size: `20`
- 3d: sample `20`, hit `0.75`, avg `0.017993`, median `0.032552`, mae `0.028026`
- 5d: sample `20`, hit `0.75`, avg `0.021455`, median `0.039789`, mae `0.034487`
- 10d: sample `20`, hit `0.6`, avg `0.026077`, median `0.039397`, mae `0.050214`
- 20d: sample `20`, hit `0.55`, avg `0.033998`, median `0.017719`, mae `0.067872`
- 60d: sample `20`, hit `0.6`, avg `0.028116`, median `0.055167`, mae `0.1374`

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
