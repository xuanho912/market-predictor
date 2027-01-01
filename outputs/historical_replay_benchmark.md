# Historical Replay Benchmark

Generated at: `2027-01-01T03:46:24.665770+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `WEAK`
Overfit warning: `{'level': 'medium', 'reasons': ['primary path is not closer than secondary path on most horizons'], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

> Historical replay is only a research benchmark. It is not forward validation and does not confirm alpha.

## Core Questions

- primary_scenario_beats_secondary: `not_proven_or_mixed`
- moderate_or_strong_edge_beats_no_edge: `insufficient_comparison_samples`
- signal_confirmation_high_samples_more_accurate: `historical_replay_supportive_but_not_forward_validated`
- data_enhancement_improves_prediction_quality: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
- forward_validation_required: `yes_daily_forward_validation_remains_decisive`

## Primary vs Secondary Scenario

### 3d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.018682`
- secondary_mean_absolute_error: `0.016702`
- primary_error_advantage: `-0.00198`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.45`
- primary_vs_secondary_accuracy_spread: `0.1`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.02266`
- secondary_mean_absolute_error: `0.018501`
- primary_error_advantage: `-0.004159`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.675`
- secondary_hit_rate: `0.325`
- primary_vs_secondary_accuracy_spread: `0.35`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.037619`
- secondary_mean_absolute_error: `0.028094`
- primary_error_advantage: `-0.009525`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.069751`
- secondary_mean_absolute_error: `0.051977`
- primary_error_advantage: `-0.017774`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.112592`
- secondary_mean_absolute_error: `0.097148`
- primary_error_advantage: `-0.015444`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.016606`, as_primary `0`, as_primary_hit `None`, avg `-0.000474`, median `-0.000242`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.018405`, as_primary `0`, as_primary_hit `None`, avg `-0.005304`, median `-0.003237`
- 10d: sample `80`, direction_hit `0.325`, path_mae `0.026303`, as_primary `0`, as_primary_hit `None`, avg `-0.008469`, median `-0.014307`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.043554`, as_primary `0`, as_primary_hit `None`, avg `0.000896`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.088001`, as_primary `0`, as_primary_hit `None`, avg `0.005096`, median `0.008251`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.018821`, as_primary `0`, as_primary_hit `None`, avg `-0.000474`, median `-0.000242`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.022286`, as_primary `0`, as_primary_hit `None`, avg `-0.005304`, median `-0.003237`
- 10d: sample `80`, direction_hit `0.325`, path_mae `0.0346`, as_primary `0`, as_primary_hit `None`, avg `-0.008469`, median `-0.014307`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.071167`, as_primary `0`, as_primary_hit `None`, avg `0.000896`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.115043`, as_primary `0`, as_primary_hit `None`, avg `0.005096`, median `0.008251`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.018682`, as_primary `80`, as_primary_hit `0.4875`, avg `-0.000474`, median `-0.000242`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.02266`, as_primary `80`, as_primary_hit `0.45`, avg `-0.005304`, median `-0.003237`
- 10d: sample `80`, direction_hit `0.675`, path_mae `0.037619`, as_primary `80`, as_primary_hit `0.325`, avg `-0.008469`, median `-0.014307`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.069751`, as_primary `80`, as_primary_hit `0.4875`, avg `0.000896`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.112592`, as_primary `80`, as_primary_hit `0.5125`, avg `0.005096`, median `0.008251`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.015977`, as_primary `0`, as_primary_hit `None`, avg `-0.000474`, median `-0.000242`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.018327`, as_primary `0`, as_primary_hit `None`, avg `-0.005304`, median `-0.003237`
- 10d: sample `80`, direction_hit `0.325`, path_mae `0.026351`, as_primary `0`, as_primary_hit `None`, avg `-0.008469`, median `-0.014307`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.042176`, as_primary `0`, as_primary_hit `None`, avg `0.000896`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.087224`, as_primary `0`, as_primary_hit `None`, avg `0.005096`, median `0.008251`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5125`, primary_closer `0.4375`, primary_mae `0.018682`, avg `-0.000474`, median `-0.000242`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.425`, primary_mae `0.02266`, avg `-0.005304`, median `-0.003237`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.4`, primary_mae `0.037619`, avg `-0.008469`, median `-0.014307`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4125`, primary_mae `0.069751`, avg `0.000896`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.112592`, avg `0.005096`, median `0.008251`

## Predictor Performance

### bounce_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### downside_continuation_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5333`, primary_closer `0.4667`, primary_mae `0.017176`, avg `-0.002116`, median `-0.00152`
- 5d: sample `60`, primary_hit `0.5833`, primary_closer `0.45`, primary_mae `0.018531`, avg `-0.006724`, median `-0.005164`
- 10d: sample `60`, primary_hit `0.7333`, primary_closer `0.4667`, primary_mae `0.026092`, avg `-0.010764`, median `-0.015002`
- 20d: sample `60`, primary_hit `0.5667`, primary_closer `0.4667`, primary_mae `0.058007`, avg `-0.003193`, median `-0.005976`
- 60d: sample `60`, primary_hit `0.5167`, primary_closer `0.4667`, primary_mae `0.099307`, avg `0.005489`, median `-0.012899`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.023201`, avg `0.004452`, median `0.002989`
- 5d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.035046`, avg `-0.001042`, median `0.003117`
- 10d: sample `20`, primary_hit `0.5`, primary_closer `0.2`, primary_mae `0.0722`, avg `-0.001584`, median `0.001379`
- 20d: sample `20`, primary_hit `0.35`, primary_closer `0.25`, primary_mae `0.104984`, avg `0.01316`, median `0.02507`
- 60d: sample `20`, primary_hit `0.4`, primary_closer `0.25`, primary_mae `0.152448`, avg `0.00392`, median `0.039338`

## Best Predictor By Horizon

- 3d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5333, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.017176, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5833, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.018531, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7333, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.026092, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5667, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.058007, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5167, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.099307, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.015977, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018821, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5333, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.017176, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_vs_secondary_accuracy_spread': 0.1, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018327, 'direction_hit_rate': 0.45}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02266, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5833, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.018531, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.675, 'secondary_hit_rate': 0.325, 'primary_vs_secondary_accuracy_spread': 0.35, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026303, 'direction_hit_rate': 0.325}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037619, 'direction_hit_rate': 0.675}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7333, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.026092, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.042176, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.071167, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5667, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.058007, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.087224, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.115043, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5167, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.099307, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.0154`, avg `-0.010971`, median `-0.010064`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.019339`, avg `-0.018767`, median `-0.02258`
- 10d: sample `8`, primary_hit `1.0`, primary_closer `0.5`, primary_mae `0.010286`, avg `-0.013003`, median `-0.013277`
- 20d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.043906`, avg `-0.000576`, median `-0.010675`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.069879`, avg `-0.004353`, median `-0.039599`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.625`, primary_mae `0.017457`, avg `-0.005766`, median `-0.009708`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.016148`, avg `-0.007851`, median `-0.001055`
- 10d: sample `16`, primary_hit `0.875`, primary_closer `0.5`, primary_mae `0.016323`, avg `-0.009782`, median `-0.012632`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.5625`, primary_mae `0.052096`, avg `0.00726`, median `-0.000101`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.082738`, avg `-0.003668`, median `-0.018036`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.6875`, primary_closer `0.3125`, primary_mae `0.017905`, avg `-0.00358`, median `-0.008726`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.375`, primary_mae `0.030709`, avg `-0.006392`, median `-0.007992`
- 10d: sample `16`, primary_hit `0.6875`, primary_closer `0.375`, primary_mae `0.036886`, avg `-0.011954`, median `-0.020769`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.3125`, primary_mae `0.069648`, avg `-0.014183`, median `-0.03434`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.145043`, avg `-0.002844`, median `-0.044646`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5125`, primary_closer `0.4375`, primary_mae `0.018682`, avg `-0.000474`, median `-0.000242`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.425`, primary_mae `0.02266`, avg `-0.005304`, median `-0.003237`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.4`, primary_mae `0.037619`, avg `-0.008469`, median `-0.014307`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4125`, primary_mae `0.069751`, avg `0.000896`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.112592`, avg `0.005096`, median `0.008251`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5125`, primary_closer `0.4375`, primary_mae `0.018682`, avg `-0.000474`, median `-0.000242`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.425`, primary_mae `0.02266`, avg `-0.005304`, median `-0.003237`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.4`, primary_mae `0.037619`, avg `-0.008469`, median `-0.014307`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4125`, primary_mae `0.069751`, avg `0.000896`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.112592`, avg `0.005096`, median `0.008251`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.525`, primary_closer `0.575`, primary_mae `0.014785`, avg `-0.003665`, median `-0.00152`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.525`, primary_mae `0.012273`, avg `-0.007601`, median `-0.003481`
- 10d: sample `40`, primary_hit `0.775`, primary_closer `0.5`, primary_mae `0.01959`, avg `-0.011894`, median `-0.014307`
- 20d: sample `40`, primary_hit `0.575`, primary_closer `0.55`, primary_mae `0.049022`, avg `-0.001639`, median `-0.004403`
- 60d: sample `40`, primary_hit `0.525`, primary_closer `0.525`, primary_mae `0.070563`, avg `0.002096`, median `-0.012899`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.5`, primary_closer `0.3`, primary_mae `0.022579`, avg `0.002718`, median `0.000272`
- 5d: sample `40`, primary_hit `0.525`, primary_closer `0.325`, primary_mae `0.033047`, avg `-0.003007`, median `-0.002181`
- 10d: sample `40`, primary_hit `0.575`, primary_closer `0.3`, primary_mae `0.055648`, avg `-0.005044`, median `-0.01299`
- 20d: sample `40`, primary_hit `0.45`, primary_closer `0.275`, primary_mae `0.090481`, avg `0.00343`, median `0.015856`
- 60d: sample `40`, primary_hit `0.45`, primary_closer `0.3`, primary_mae `0.154621`, avg `0.008097`, median `0.036977`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5125`, primary_closer `0.4375`, primary_mae `0.018682`, avg `-0.000474`, median `-0.000242`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.425`, primary_mae `0.02266`, avg `-0.005304`, median `-0.003237`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.4`, primary_mae `0.037619`, avg `-0.008469`, median `-0.014307`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4125`, primary_mae `0.069751`, avg `0.000896`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.112592`, avg `0.005096`, median `0.008251`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

- data_enhancement_question: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
## Guardrails

- Historical replay is research evaluation only and cannot replace daily forward validation.
- Historical replay results must not be described as confirmed alpha.
- Forecast Accuracy Ledger remains immutable; this benchmark does not rewrite forecast_records.csv.
- No buy/sell, entry/exit, PnL, paper trading, or execution recommendation is produced.
- Alpha v1 threshold remains frozen at 0.32534311.
