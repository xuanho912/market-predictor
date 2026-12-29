# Historical Replay Benchmark

Generated at: `2026-12-29T08:24:31.043994+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `PROMISING`
Overfit warning: `{'level': 'low', 'reasons': [], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

> Historical replay is only a research benchmark. It is not forward validation and does not confirm alpha.

## Core Questions

- primary_scenario_beats_secondary: `yes_historical_replay`
- moderate_or_strong_edge_beats_no_edge: `insufficient_comparison_samples`
- signal_confirmation_high_samples_more_accurate: `historical_replay_supportive_but_not_forward_validated`
- data_enhancement_improves_prediction_quality: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
- forward_validation_required: `yes_daily_forward_validation_remains_decisive`

## Primary vs Secondary Scenario

### 3d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.015483`
- secondary_mean_absolute_error: `0.017149`
- primary_error_advantage: `0.001666`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.625`
- secondary_hit_rate: `0.375`
- primary_vs_secondary_accuracy_spread: `0.25`
- primary_closer_than_secondary_rate: `0.575`
- primary_mean_absolute_error: `0.019416`
- secondary_mean_absolute_error: `0.026794`
- primary_error_advantage: `0.007378`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5`
- secondary_hit_rate: `0.5`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.034063`
- secondary_mean_absolute_error: `0.034444`
- primary_error_advantage: `0.000381`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.325`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.45`
- primary_vs_secondary_accuracy_spread: `0.1`
- primary_closer_than_secondary_rate: `0.625`
- primary_mean_absolute_error: `0.067008`
- secondary_mean_absolute_error: `0.080289`
- primary_error_advantage: `0.013281`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.625`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.103745`
- secondary_mean_absolute_error: `0.101064`
- primary_error_advantage: `-0.002681`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.014788`, as_primary `0`, as_primary_hit `None`, avg `-0.002169`, median `-0.000773`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.020071`, as_primary `0`, as_primary_hit `None`, avg `-0.006044`, median `-0.003767`
- 10d: sample `80`, direction_hit `0.3`, path_mae `0.024928`, as_primary `0`, as_primary_hit `None`, avg `-0.009086`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.042651`, as_primary `0`, as_primary_hit `None`, avg `-0.008261`, median `-0.001434`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.067507`, as_primary `0`, as_primary_hit `None`, avg `-0.003324`, median `0.00409`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.01618`, as_primary `40`, as_primary_hit `0.55`, avg `-0.002169`, median `-0.000773`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.026509`, as_primary `40`, as_primary_hit `0.55`, avg `-0.006044`, median `-0.003767`
- 10d: sample `80`, direction_hit `0.3`, path_mae `0.036731`, as_primary `40`, as_primary_hit `0.3`, avg `-0.009086`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.072564`, as_primary `40`, as_primary_hit `0.525`, avg `-0.008261`, median `-0.001434`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.101038`, as_primary `40`, as_primary_hit `0.55`, avg `-0.003324`, median `0.00409`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.016452`, as_primary `40`, as_primary_hit `0.425`, avg `-0.002169`, median `-0.000773`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.019701`, as_primary `40`, as_primary_hit `0.3`, avg `-0.006044`, median `-0.003767`
- 10d: sample `80`, direction_hit `0.7`, path_mae `0.031776`, as_primary `40`, as_primary_hit `0.3`, avg `-0.009086`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.074733`, as_primary `40`, as_primary_hit `0.425`, avg `-0.008261`, median `-0.001434`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.103771`, as_primary `40`, as_primary_hit `0.475`, avg `-0.003324`, median `0.00409`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.014567`, as_primary `0`, as_primary_hit `None`, avg `-0.002169`, median `-0.000773`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.01775`, as_primary `0`, as_primary_hit `None`, avg `-0.006044`, median `-0.003767`
- 10d: sample `80`, direction_hit `0.3`, path_mae `0.022826`, as_primary `0`, as_primary_hit `None`, avg `-0.009086`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.040242`, as_primary `0`, as_primary_hit `None`, avg `-0.008261`, median `-0.001434`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.065336`, as_primary `0`, as_primary_hit `None`, avg `-0.003324`, median `0.00409`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4625`, primary_mae `0.015483`, avg `-0.002169`, median `-0.000773`
- 5d: sample `80`, primary_hit `0.625`, primary_closer `0.575`, primary_mae `0.019416`, avg `-0.006044`, median `-0.003767`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.4875`, primary_mae `0.034063`, avg `-0.009086`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.625`, primary_mae `0.067008`, avg `-0.008261`, median `-0.001434`
- 60d: sample `80`, primary_hit `0.5375`, primary_closer `0.55`, primary_mae `0.103745`, avg `-0.003324`, median `0.00409`

## Predictor Performance

### bounce_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.55`, primary_closer `0.475`, primary_mae `0.014483`, avg `-0.000987`, median `0.000684`
- 5d: sample `40`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.015909`, avg `-0.001897`, median `0.000725`
- 10d: sample `40`, primary_hit `0.3`, primary_closer `0.325`, primary_mae `0.030057`, avg `-0.004362`, median `-0.011907`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.625`, primary_mae `0.052687`, avg `0.000556`, median `0.003942`
- 60d: sample `40`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.088611`, avg `0.005599`, median `0.005352`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.6`, primary_closer `0.35`, primary_mae `0.012456`, avg `-0.004422`, median `-0.002535`
- 5d: sample `20`, primary_hit `0.7`, primary_closer `0.55`, primary_mae `0.017665`, avg `-0.010194`, median `-0.008007`
- 10d: sample `20`, primary_hit `0.85`, primary_closer `0.75`, primary_mae `0.021344`, avg `-0.026866`, median `-0.029544`
- 20d: sample `20`, primary_hit `0.75`, primary_closer `0.65`, primary_mae `0.070463`, avg `-0.049867`, median `-0.050417`
- 60d: sample `20`, primary_hit `0.8`, primary_closer `0.8`, primary_mae `0.085386`, avg `-0.056453`, median `-0.074396`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.020511`, avg `-0.00228`, median `-0.003501`
- 5d: sample `20`, primary_hit `0.7`, primary_closer `0.75`, primary_mae `0.02818`, avg `-0.010188`, median `-0.013457`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.054795`, avg `-0.000753`, median `-0.004046`
- 20d: sample `20`, primary_hit `0.4`, primary_closer `0.6`, primary_mae `0.092196`, avg `0.015712`, median `0.011628`
- 60d: sample `20`, primary_hit `0.25`, primary_closer `0.3`, primary_mae `0.152374`, avg `0.031956`, median `0.055291`

## Best Predictor By Horizon

- 3d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.012456, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.015909, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.85, 'primary_closer_than_secondary_rate': 0.75, 'primary_mean_absolute_error': 0.021344, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.052687, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.8, 'primary_mean_absolute_error': 0.085386, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.014567, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.016452, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.012456, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.625, 'secondary_hit_rate': 0.375, 'primary_vs_secondary_accuracy_spread': 0.25, 'primary_closer_than_secondary_rate': 0.575, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01775, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026509, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.015909, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.022826, 'direction_hit_rate': 0.3}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.036731, 'direction_hit_rate': 0.3}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.85, 'primary_closer_than_secondary_rate': 0.75, 'primary_mean_absolute_error': 0.021344, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_vs_secondary_accuracy_spread': 0.1, 'primary_closer_than_secondary_rate': 0.625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.040242, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.074733, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.052687, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.065336, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.103771, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.8, 'primary_mean_absolute_error': 0.085386, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.017797`, avg `-0.006312`, median `-0.010725`
- 5d: sample `8`, primary_hit `0.375`, primary_closer `0.75`, primary_mae `0.017018`, avg `0.00028`, median `-0.003481`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.032219`, avg `0.003541`, median `-0.009097`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.057836`, avg `0.012936`, median `0.017805`
- 60d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.125144`, avg `-0.002627`, median `-0.017896`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5625`, primary_mae `0.015165`, avg `-0.002595`, median `-3.1e-05`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.6875`, primary_mae `0.019377`, avg `-0.000827`, median `-0.001055`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.5625`, primary_mae `0.026782`, avg `0.006577`, median `0.002264`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.058956`, avg `0.010145`, median `0.017805`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.130475`, avg `-0.004554`, median `-0.017896`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.3125`, primary_mae `0.014046`, avg `-0.003314`, median `-0.000301`
- 5d: sample `16`, primary_hit `0.75`, primary_closer `0.5625`, primary_mae `0.017413`, avg `-0.011588`, median `-0.008007`
- 10d: sample `16`, primary_hit `0.875`, primary_closer `0.8125`, primary_mae `0.018175`, avg `-0.027572`, median `-0.029544`
- 20d: sample `16`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.074535`, avg `-0.046392`, median `-0.049186`
- 60d: sample `16`, primary_hit `0.8125`, primary_closer `0.8125`, primary_mae `0.083595`, avg `-0.052301`, median `-0.070956`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4625`, primary_mae `0.015483`, avg `-0.002169`, median `-0.000773`
- 5d: sample `80`, primary_hit `0.625`, primary_closer `0.575`, primary_mae `0.019416`, avg `-0.006044`, median `-0.003767`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.4875`, primary_mae `0.034063`, avg `-0.009086`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.625`, primary_mae `0.067008`, avg `-0.008261`, median `-0.001434`
- 60d: sample `80`, primary_hit `0.5375`, primary_closer `0.55`, primary_mae `0.103745`, avg `-0.003324`, median `0.00409`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4625`, primary_mae `0.015483`, avg `-0.002169`, median `-0.000773`
- 5d: sample `80`, primary_hit `0.625`, primary_closer `0.575`, primary_mae `0.019416`, avg `-0.006044`, median `-0.003767`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.4875`, primary_mae `0.034063`, avg `-0.009086`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.625`, primary_mae `0.067008`, avg `-0.008261`, median `-0.001434`
- 60d: sample `80`, primary_hit `0.5375`, primary_closer `0.55`, primary_mae `0.103745`, avg `-0.003324`, median `0.00409`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.55`, primary_closer `0.475`, primary_mae `0.014483`, avg `-0.000987`, median `0.000684`
- 5d: sample `40`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.015909`, avg `-0.001897`, median `0.000725`
- 10d: sample `40`, primary_hit `0.3`, primary_closer `0.325`, primary_mae `0.030057`, avg `-0.004362`, median `-0.011907`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.625`, primary_mae `0.052687`, avg `0.000556`, median `0.003942`
- 60d: sample `40`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.088611`, avg `0.005599`, median `0.005352`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.575`, primary_closer `0.45`, primary_mae `0.016484`, avg `-0.003351`, median `-0.003501`
- 5d: sample `40`, primary_hit `0.7`, primary_closer `0.65`, primary_mae `0.022922`, avg `-0.010191`, median `-0.01142`
- 10d: sample `40`, primary_hit `0.7`, primary_closer `0.65`, primary_mae `0.03807`, avg `-0.013809`, median `-0.021532`
- 20d: sample `40`, primary_hit `0.575`, primary_closer `0.625`, primary_mae `0.081329`, avg `-0.017077`, median `-0.016535`
- 60d: sample `40`, primary_hit `0.525`, primary_closer `0.55`, primary_mae `0.11888`, avg `-0.012248`, median `-0.034993`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4625`, primary_mae `0.015483`, avg `-0.002169`, median `-0.000773`
- 5d: sample `80`, primary_hit `0.625`, primary_closer `0.575`, primary_mae `0.019416`, avg `-0.006044`, median `-0.003767`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.4875`, primary_mae `0.034063`, avg `-0.009086`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.625`, primary_mae `0.067008`, avg `-0.008261`, median `-0.001434`
- 60d: sample `80`, primary_hit `0.5375`, primary_closer `0.55`, primary_mae `0.103745`, avg `-0.003324`, median `0.00409`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4625`, primary_mae `0.015483`, avg `-0.002169`, median `-0.000773`
- 5d: sample `80`, primary_hit `0.625`, primary_closer `0.575`, primary_mae `0.019416`, avg `-0.006044`, median `-0.003767`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.4875`, primary_mae `0.034063`, avg `-0.009086`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.625`, primary_mae `0.067008`, avg `-0.008261`, median `-0.001434`
- 60d: sample `80`, primary_hit `0.5375`, primary_closer `0.55`, primary_mae `0.103745`, avg `-0.003324`, median `0.00409`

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
