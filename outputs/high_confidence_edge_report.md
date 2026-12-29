# High Confidence Edge Report

Generated at: `2026-12-29T20:01:44.863747+00:00`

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
- 3d: sample `60`, hit `0.5333`, avg `-0.001359`, median `0.000766`, mae `0.015918`
- 5d: sample `60`, hit `0.4833`, avg `-0.00514`, median `-0.002418`, mae `0.01702`
- 10d: sample `60`, hit `0.35`, avg `-0.003342`, median `-0.010456`, mae `0.024185`
- 20d: sample `60`, hit `0.5667`, avg `0.005354`, median `0.012117`, mae `0.040953`
- 60d: sample `60`, hit `0.6167`, avg `0.009083`, median `0.028986`, mae `0.072029`

### WEAK_EDGE
- sample_size: `20`
- 3d: sample `20`, hit `0.55`, avg `-0.002171`, median `0.000744`, mae `0.009282`
- 5d: sample `20`, hit `0.35`, avg `-0.007659`, median `-0.003585`, mae `0.017077`
- 10d: sample `20`, hit `0.15`, avg `-0.024175`, median `-0.027945`, mae `0.027948`
- 20d: sample `20`, hit `0.25`, avg `-0.042658`, median `-0.047612`, mae `0.056075`
- 60d: sample `20`, hit `0.3`, avg `-0.051755`, median `-0.068773`, mae `0.088426`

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
- 3d: sample `8`, hit `0.5`, avg `-0.004613`, median `0.001558`, mae `0.013381`
- 5d: sample `8`, hit `0.375`, avg `-0.009485`, median `-0.004438`, mae `0.012379`
- 10d: sample `8`, hit `0.25`, avg `-0.008571`, median `-0.011432`, mae `0.015279`
- 20d: sample `8`, hit `0.5`, avg `0.004735`, median `0.012958`, mae `0.03337`
- 60d: sample `8`, hit `0.625`, avg `0.016515`, median `0.037425`, mae `0.07316`

### confidence_score top 10%
- sample_size: `8`
- 3d: sample `8`, hit `0.5`, avg `-0.004613`, median `0.001558`, mae `0.013381`
- 5d: sample `8`, hit `0.375`, avg `-0.009485`, median `-0.004438`, mae `0.012379`
- 10d: sample `8`, hit `0.25`, avg `-0.008571`, median `-0.011432`, mae `0.015279`
- 20d: sample `8`, hit `0.5`, avg `0.004735`, median `0.012958`, mae `0.03337`
- 60d: sample `8`, hit `0.625`, avg `0.016515`, median `0.037425`, mae `0.07316`

### confidence validation
- `{'strong_edge': {'sample_size': 0, 'by_horizon': {'3d': {'sample_size': 0}, '5d': {'sample_size': 0}, '10d': {'sample_size': 0}, '20d': {'sample_size': 0}, '60d': {'sample_size': 0}}}, 'moderate_edge': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': -0.001359, 'median_return': 0.000766, 'mean_absolute_return': 0.015918, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 60, 'hit_rate': 0.4833, 'avg_return': -0.00514, 'median_return': -0.002418, 'mean_absolute_return': 0.01702, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 60, 'hit_rate': 0.35, 'avg_return': -0.003342, 'median_return': -0.010456, 'mean_absolute_return': 0.024185, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 60, 'hit_rate': 0.5667, 'avg_return': 0.005354, 'median_return': 0.012117, 'mean_absolute_return': 0.040953, 'max_adverse_excursion': -0.118842, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 60, 'hit_rate': 0.6167, 'avg_return': 0.009083, 'median_return': 0.028986, 'mean_absolute_return': 0.072029, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.192595}}}, 'confidence_top_10': {'sample_size': 8, 'by_horizon': {'3d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': -0.004613, 'median_return': 0.001558, 'mean_absolute_return': 0.013381, 'max_adverse_excursion': -0.030499, 'max_favorable_excursion': 0.020012}, '5d': {'sample_size': 8, 'hit_rate': 0.375, 'avg_return': -0.009485, 'median_return': -0.004438, 'mean_absolute_return': 0.012379, 'max_adverse_excursion': -0.031628, 'max_favorable_excursion': 0.00609}, '10d': {'sample_size': 8, 'hit_rate': 0.25, 'avg_return': -0.008571, 'median_return': -0.011432, 'mean_absolute_return': 0.015279, 'max_adverse_excursion': -0.023505, 'max_favorable_excursion': 0.019233}, '20d': {'sample_size': 8, 'hit_rate': 0.5, 'avg_return': 0.004735, 'median_return': 0.012958, 'mean_absolute_return': 0.03337, 'max_adverse_excursion': -0.047316, 'max_favorable_excursion': 0.076296}, '60d': {'sample_size': 8, 'hit_rate': 0.625, 'avg_return': 0.016515, 'median_return': 0.037425, 'mean_absolute_return': 0.07316, 'max_adverse_excursion': -0.099158, 'max_favorable_excursion': 0.144029}}}, 'ordinary_confidence': {'sample_size': 72, 'by_horizon': {'3d': {'sample_size': 72, 'hit_rate': 0.5417, 'avg_return': -0.001223, 'median_return': 0.000744, 'mean_absolute_return': 0.014357, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 72, 'hit_rate': 0.4583, 'avg_return': -0.005357, 'median_return': -0.00244, 'mean_absolute_return': 0.017552, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 72, 'hit_rate': 0.3056, 'avg_return': -0.008548, 'median_return': -0.013317, 'mean_absolute_return': 0.026219, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 72, 'hit_rate': 0.4861, 'avg_return': -0.007914, 'median_return': -0.000786, 'mean_absolute_return': 0.045996, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 72, 'hit_rate': 0.5278, 'avg_return': -0.008642, 'median_return': 0.004743, 'mean_absolute_return': 0.076458, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.192595}}}, 'validation_question': 'Does high confidence beat ordinary confidence in hit rate, average return, and lower mean absolute error?', 'status': 'forward_validation_required'}`

## Scenario Checks

- primary_scenario_hit_rate: `{'3d': {'sample_size': 80, 'hit_rate': 0.4875}, '5d': {'sample_size': 80, 'hit_rate': 0.525}, '10d': {'sample_size': 80, 'hit_rate': 0.45}, '20d': {'sample_size': 80, 'hit_rate': 0.5375}, '60d': {'sample_size': 80, 'hit_rate': 0.5125}}`
- primary_vs_secondary: `{'status': 'forward_ready', 'by_horizon': {'3d': {'sample_size': 80, 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': -0.025, 'both_hit': 10, 'both_miss': 10}, '5d': {'sample_size': 80, 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.425, 'primary_minus_secondary': 0.1, 'both_hit': 8, 'both_miss': 12}, '10d': {'sample_size': 80, 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.425, 'primary_minus_secondary': 0.025, 'both_hit': 5, 'both_miss': 15}, '20d': {'sample_size': 80, 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.5125, 'primary_minus_secondary': 0.025, 'both_hit': 12, 'both_miss': 8}, '60d': {'sample_size': 80, 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_minus_secondary': 0.025, 'both_hit': 10, 'both_miss': 10}}, 'note': 'Forward sample gate has opened, but alpha status still requires stable performance over time.'}`
- close_call_samples: `{'close_call_sample_size': 20, 'non_close_call_sample_size': 60, 'close_call_metrics': {'sample_size': 20, 'by_horizon': {'3d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.002397, 'median_return': 0.00558, 'mean_absolute_return': 0.017439, 'max_adverse_excursion': -0.052683, 'max_favorable_excursion': 0.043088}, '5d': {'sample_size': 20, 'hit_rate': 0.5, 'avg_return': -0.00168, 'median_return': 0.000863, 'mean_absolute_return': 0.022483, 'max_adverse_excursion': -0.059118, 'max_favorable_excursion': 0.061826}, '10d': {'sample_size': 20, 'hit_rate': 0.55, 'avg_return': 0.005581, 'median_return': 0.006604, 'mean_absolute_return': 0.031649, 'max_adverse_excursion': -0.086627, 'max_favorable_excursion': 0.086422}, '20d': {'sample_size': 20, 'hit_rate': 0.65, 'avg_return': 0.016081, 'median_return': 0.014295, 'mean_absolute_return': 0.054276, 'max_adverse_excursion': -0.106459, 'max_favorable_excursion': 0.163909}, '60d': {'sample_size': 20, 'hit_rate': 0.75, 'avg_return': 0.013687, 'median_return': 0.035245, 'mean_absolute_return': 0.092065, 'max_adverse_excursion': -0.288957, 'max_favorable_excursion': 0.192595}}}, 'non_close_call_metrics': {'sample_size': 60, 'by_horizon': {'3d': {'sample_size': 60, 'hit_rate': 0.5333, 'avg_return': -0.002882, 'median_return': 0.000707, 'mean_absolute_return': 0.013199, 'max_adverse_excursion': -0.040531, 'max_favorable_excursion': 0.031839}, '5d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': -0.007133, 'median_return': -0.003452, 'mean_absolute_return': 0.015218, 'max_adverse_excursion': -0.061703, 'max_favorable_excursion': 0.041233}, '10d': {'sample_size': 60, 'hit_rate': 0.2167, 'avg_return': -0.013261, 'median_return': -0.015123, 'mean_absolute_return': 0.022951, 'max_adverse_excursion': -0.073108, 'max_favorable_excursion': 0.075562}, '20d': {'sample_size': 60, 'hit_rate': 0.4333, 'avg_return': -0.014225, 'median_return': -0.003522, 'mean_absolute_return': 0.041552, 'max_adverse_excursion': -0.141127, 'max_favorable_excursion': 0.089661}, '60d': {'sample_size': 60, 'hit_rate': 0.4667, 'avg_return': -0.012731, 'median_return': -0.004982, 'mean_absolute_return': 0.070817, 'max_adverse_excursion': -0.203511, 'max_favorable_excursion': 0.144029}}}, 'note': 'close_call rows are tracked separately because path probabilities differ by less than eight percentage points.'}`

## Breadth Forward Validation

- status: `forward_ready`
- evidence_note: `Forward-only sample gate has opened; compare breadth-supported buckets against conflicted buckets before raising confidence.`

### breadth_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `-0.003238`, median `0.000603`, mae `0.015158`
- 5d: sample `40`, hit `0.475`, avg `-0.006871`, median `-0.00244`, mae `0.014289`
- 10d: sample `40`, hit `0.25`, avg `-0.007804`, median `-0.013317`, mae `0.020453`
- 20d: sample `40`, hit `0.525`, avg `-9e-06`, median `0.006421`, mae `0.034291`
- 60d: sample `40`, hit `0.55`, avg `0.006781`, median `0.006294`, mae `0.062012`

### breadth_conflicted_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.55`, avg `0.000113`, median `0.002101`, mae `0.01336`
- 5d: sample `40`, hit `0.425`, avg `-0.004669`, median `-0.003452`, mae `0.01978`
- 10d: sample `40`, hit `0.35`, avg `-0.009297`, median `-0.012743`, mae `0.029798`
- 20d: sample `40`, hit `0.45`, avg `-0.013289`, median `-0.002251`, mae `0.055175`
- 60d: sample `40`, hit `0.525`, avg `-0.019034`, median `0.019812`, mae `0.090245`

### breadth_confirmed_bounce_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `-0.003238`, median `0.000603`, mae `0.015158`
- 5d: sample `40`, hit `0.475`, avg `-0.006871`, median `-0.00244`, mae `0.014289`
- 10d: sample `40`, hit `0.25`, avg `-0.007804`, median `-0.013317`, mae `0.020453`
- 20d: sample `40`, hit `0.525`, avg `-9e-06`, median `0.006421`, mae `0.034291`
- 60d: sample `40`, hit `0.55`, avg `0.006781`, median `0.006294`, mae `0.062012`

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
- 3d: sample `40`, hit `0.525`, avg `-0.003238`, median `0.000603`, mae `0.015158`
- 5d: sample `40`, hit `0.475`, avg `-0.006871`, median `-0.00244`, mae `0.014289`
- 10d: sample `40`, hit `0.25`, avg `-0.007804`, median `-0.013317`, mae `0.020453`
- 20d: sample `40`, hit `0.525`, avg `-9e-06`, median `0.006421`, mae `0.034291`
- 60d: sample `40`, hit `0.55`, avg `0.006781`, median `0.006294`, mae `0.062012`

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
- 3d: sample `40`, hit `0.55`, avg `0.000113`, median `0.002101`, mae `0.01336`
- 5d: sample `40`, hit `0.425`, avg `-0.004669`, median `-0.003452`, mae `0.01978`
- 10d: sample `40`, hit `0.35`, avg `-0.009297`, median `-0.012743`, mae `0.029798`
- 20d: sample `40`, hit `0.45`, avg `-0.013289`, median `-0.002251`, mae `0.055175`
- 60d: sample `40`, hit `0.525`, avg `-0.019034`, median `0.019812`, mae `0.090245`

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
- 3d: sample `40`, hit `0.525`, avg `-0.003238`, median `0.000603`, mae `0.015158`
- 5d: sample `40`, hit `0.475`, avg `-0.006871`, median `-0.00244`, mae `0.014289`
- 10d: sample `40`, hit `0.25`, avg `-0.007804`, median `-0.013317`, mae `0.020453`
- 20d: sample `40`, hit `0.525`, avg `-9e-06`, median `0.006421`, mae `0.034291`
- 60d: sample `40`, hit `0.55`, avg `0.006781`, median `0.006294`, mae `0.062012`

### surface_only_strength
- sample_size: `80`
- 3d: sample `80`, hit `0.5375`, avg `-0.001562`, median `0.000744`, mae `0.014259`
- 5d: sample `80`, hit `0.45`, avg `-0.00577`, median `-0.002525`, mae `0.017034`
- 10d: sample `80`, hit `0.3`, avg `-0.008551`, median `-0.013317`, mae `0.025125`
- 20d: sample `80`, hit `0.4875`, avg `-0.006649`, median `-0.000786`, mae `0.044733`
- 60d: sample `80`, hit `0.5375`, avg `-0.006126`, median `0.006294`, mae `0.076129`

### bounce_with_internal_resonance
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_surface_only
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `-0.003238`, median `0.000603`, mae `0.015158`
- 5d: sample `40`, hit `0.475`, avg `-0.006871`, median `-0.00244`, mae `0.014289`
- 10d: sample `40`, hit `0.25`, avg `-0.007804`, median `-0.013317`, mae `0.020453`
- 20d: sample `40`, hit `0.525`, avg `-9e-06`, median `0.006421`, mae `0.034291`
- 60d: sample `40`, hit `0.55`, avg `0.006781`, median `0.006294`, mae `0.062012`

## Flow / Positioning Proxy Forward Validation

- status: `forward_ready`
- evidence_note: `Forward sample gate has opened; compare flow-confirmed and flow-conflicted buckets before raising confidence.`

### flow_confirmed_signals
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `-0.003238`, median `0.000603`, mae `0.015158`
- 5d: sample `40`, hit `0.475`, avg `-0.006871`, median `-0.00244`, mae `0.014289`
- 10d: sample `40`, hit `0.25`, avg `-0.007804`, median `-0.013317`, mae `0.020453`
- 20d: sample `40`, hit `0.525`, avg `-9e-06`, median `0.006421`, mae `0.034291`
- 60d: sample `40`, hit `0.55`, avg `0.006781`, median `0.006294`, mae `0.062012`

### flow_conflicted_signals
- sample_size: `0`
- 3d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 5d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 10d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 20d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`
- 60d: sample `0`, hit `None`, avg `None`, median `None`, mae `None`

### bounce_with_flow_support
- sample_size: `40`
- 3d: sample `40`, hit `0.525`, avg `-0.003238`, median `0.000603`, mae `0.015158`
- 5d: sample `40`, hit `0.475`, avg `-0.006871`, median `-0.00244`, mae `0.014289`
- 10d: sample `40`, hit `0.25`, avg `-0.007804`, median `-0.013317`, mae `0.020453`
- 20d: sample `40`, hit `0.525`, avg `-9e-06`, median `0.006421`, mae `0.034291`
- 60d: sample `40`, hit `0.55`, avg `0.006781`, median `0.006294`, mae `0.062012`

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
