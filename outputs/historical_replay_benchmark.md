# Historical Replay Benchmark

Generated at: `2026-12-05T04:15:20.601173+00:00`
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
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.022261`
- secondary_mean_absolute_error: `0.021769`
- primary_error_advantage: `-0.000492`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.031715`
- secondary_mean_absolute_error: `0.02917`
- primary_error_advantage: `-0.002545`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4667`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.045382`
- secondary_mean_absolute_error: `0.04628`
- primary_error_advantage: `0.000898`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5333`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5875`
- secondary_hit_rate: `0.4125`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.080446`
- secondary_mean_absolute_error: `0.079486`
- primary_error_advantage: `-0.00096`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.6167`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.7`
- secondary_hit_rate: `0.3`
- primary_vs_secondary_accuracy_spread: `0.4`
- primary_closer_than_secondary_rate: `0.6`
- primary_mean_absolute_error: `0.106204`
- secondary_mean_absolute_error: `0.135009`
- primary_error_advantage: `0.028805`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.6167`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.021229`, as_primary `0`, as_primary_hit `None`, avg `0.001198`, median `0.001186`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.026905`, as_primary `0`, as_primary_hit `None`, avg `-0.002213`, median `-0.001121`
- 10d: sample `80`, direction_hit `0.4`, path_mae `0.033633`, as_primary `0`, as_primary_hit `None`, avg `-0.004886`, median `-0.010169`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.055042`, as_primary `0`, as_primary_hit `None`, avg `0.000841`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.6`, path_mae `0.103883`, as_primary `0`, as_primary_hit `None`, avg `0.003917`, median `0.035771`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.021892`, as_primary `40`, as_primary_hit `0.475`, avg `0.001198`, median `0.001186`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.030438`, as_primary `40`, as_primary_hit `0.425`, avg `-0.002213`, median `-0.001121`
- 10d: sample `80`, direction_hit `0.4`, path_mae `0.046063`, as_primary `40`, as_primary_hit `0.325`, avg `-0.004886`, median `-0.010169`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.087871`, as_primary `40`, as_primary_hit `0.575`, avg `0.000841`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.6`, path_mae `0.145174`, as_primary `40`, as_primary_hit `0.8`, avg `0.003917`, median `0.035771`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.022239`, as_primary `40`, as_primary_hit `0.55`, avg `0.001198`, median `0.001186`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.030398`, as_primary `40`, as_primary_hit `0.575`, avg `-0.002213`, median `-0.001121`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.04911`, as_primary `40`, as_primary_hit `0.475`, avg `-0.004886`, median `-0.010169`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.087998`, as_primary `40`, as_primary_hit `0.4`, avg `0.000841`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.4`, path_mae `0.116295`, as_primary `40`, as_primary_hit `0.4`, avg `0.003917`, median `0.035771`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.02124`, as_primary `0`, as_primary_hit `None`, avg `0.001198`, median `0.001186`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.026634`, as_primary `0`, as_primary_hit `None`, avg `-0.002213`, median `-0.001121`
- 10d: sample `80`, direction_hit `0.4`, path_mae `0.033674`, as_primary `0`, as_primary_hit `None`, avg `-0.004886`, median `-0.010169`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.053957`, as_primary `0`, as_primary_hit `None`, avg `0.000841`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.6`, path_mae `0.100447`, as_primary `0`, as_primary_hit `None`, avg `0.003917`, median `0.035771`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4875`, primary_mae `0.022261`, avg `0.001198`, median `0.001186`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.031715`, avg `-0.002213`, median `-0.001121`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.4875`, primary_mae `0.045382`, avg `-0.004886`, median `-0.010169`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.080446`, avg `0.000841`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.7`, primary_closer `0.6`, primary_mae `0.106204`, avg `0.003917`, median `0.035771`

## Predictor Performance

### bounce_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.017858`, avg `-0.002092`, median `-0.001478`
- 5d: sample `40`, primary_hit `0.425`, primary_closer `0.475`, primary_mae `0.023006`, avg `-0.007334`, median `-0.011786`
- 10d: sample `40`, primary_hit `0.325`, primary_closer `0.55`, primary_mae `0.026809`, avg `-0.012763`, median `-0.010169`
- 20d: sample `40`, primary_hit `0.575`, primary_closer `0.6`, primary_mae `0.05081`, avg `0.010946`, median `0.018008`
- 60d: sample `40`, primary_hit `0.8`, primary_closer `0.6`, primary_mae `0.057449`, avg `0.048735`, median `0.05709`

### downside_continuation_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.475`, primary_mae `0.026664`, avg `0.004488`, median `0.003479`
- 5d: sample `40`, primary_hit `0.425`, primary_closer `0.4`, primary_mae `0.040425`, avg `0.002908`, median `0.004418`
- 10d: sample `40`, primary_hit `0.525`, primary_closer `0.425`, primary_mae `0.063955`, avg `0.002991`, median `-0.007631`
- 20d: sample `40`, primary_hit `0.6`, primary_closer `0.475`, primary_mae `0.110083`, avg `-0.009264`, median `-0.021901`
- 60d: sample `40`, primary_hit `0.6`, primary_closer `0.6`, primary_mae `0.154958`, avg `-0.0409`, median `-0.099656`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.017858, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.023006, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.325, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.026809, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.05081, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.057449, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021229, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.022239, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.017858, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026634, 'direction_hit_rate': 0.5}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030438, 'direction_hit_rate': 0.5}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.023006, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.033633, 'direction_hit_rate': 0.4}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.04911, 'direction_hit_rate': 0.6}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.325, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.026809, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.053957, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.087998, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.05081, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.7, 'secondary_hit_rate': 0.3, 'primary_vs_secondary_accuracy_spread': 0.4, 'primary_closer_than_secondary_rate': 0.6, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.100447, 'direction_hit_rate': 0.6}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.145174, 'direction_hit_rate': 0.6}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.057449, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.021212`, avg `0.003418`, median `0.004989`
- 5d: sample `8`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.019399`, avg `-0.009729`, median `-0.015144`
- 10d: sample `8`, primary_hit `0.125`, primary_closer `0.375`, primary_mae `0.026874`, avg `-0.0121`, median `-0.010944`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.057906`, avg `0.014794`, median `0.00754`
- 60d: sample `8`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.088478`, avg `0.049219`, median `0.043932`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.020563`, avg `-0.003055`, median `-0.005402`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.4375`, primary_mae `0.022416`, avg `-0.011258`, median `-0.021505`
- 10d: sample `16`, primary_hit `0.125`, primary_closer `0.3125`, primary_mae `0.027434`, avg `-0.014735`, median `-0.010944`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.059083`, avg `0.015673`, median `0.019252`
- 60d: sample `16`, primary_hit `0.75`, primary_closer `0.5`, primary_mae `0.087281`, avg `0.052025`, median `0.061567`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.4375`, primary_mae `0.027569`, avg `0.008749`, median `0.017016`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.3125`, primary_mae `0.039655`, avg `0.010766`, median `0.028092`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.068749`, avg `0.013612`, median `0.004947`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.25`, primary_mae `0.128745`, avg `-0.010239`, median `-0.026933`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.194117`, avg `-0.044154`, median `-0.141292`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4875`, primary_mae `0.022261`, avg `0.001198`, median `0.001186`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.031715`, avg `-0.002213`, median `-0.001121`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.4875`, primary_mae `0.045382`, avg `-0.004886`, median `-0.010169`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.080446`, avg `0.000841`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.7`, primary_closer `0.6`, primary_mae `0.106204`, avg `0.003917`, median `0.035771`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4875`, primary_mae `0.022261`, avg `0.001198`, median `0.001186`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.031715`, avg `-0.002213`, median `-0.001121`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.4875`, primary_mae `0.045382`, avg `-0.004886`, median `-0.010169`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.080446`, avg `0.000841`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.7`, primary_closer `0.6`, primary_mae `0.106204`, avg `0.003917`, median `0.035771`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.4833`, primary_closer `0.5`, primary_mae `0.021567`, avg `-0.001414`, median `-0.001478`
- 5d: sample `60`, primary_hit `0.45`, primary_closer `0.4667`, primary_mae `0.029439`, avg `-0.005987`, median `-0.007482`
- 10d: sample `60`, primary_hit `0.3833`, primary_closer `0.5333`, primary_mae `0.039282`, avg `-0.008724`, median `-0.010169`
- 20d: sample `60`, primary_hit `0.5833`, primary_closer `0.6167`, primary_mae `0.064949`, avg `0.005859`, median `0.000685`
- 60d: sample `60`, primary_hit `0.75`, primary_closer `0.6167`, primary_mae `0.075548`, avg `0.016815`, median `0.038909`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.4`, primary_closer `0.45`, primary_mae `0.024341`, avg `0.009035`, median `0.005853`
- 5d: sample `20`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.038545`, avg `0.009109`, median `0.015199`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.35`, primary_mae `0.063681`, avg `0.006628`, median `-0.007631`
- 20d: sample `20`, primary_hit `0.6`, primary_closer `0.3`, primary_mae `0.126938`, avg `-0.014212`, median `-0.026933`
- 60d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.19817`, avg `-0.034775`, median `-0.13991`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4875`, primary_mae `0.022261`, avg `0.001198`, median `0.001186`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.031715`, avg `-0.002213`, median `-0.001121`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.4875`, primary_mae `0.045382`, avg `-0.004886`, median `-0.010169`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.080446`, avg `0.000841`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.7`, primary_closer `0.6`, primary_mae `0.106204`, avg `0.003917`, median `0.035771`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4875`, primary_mae `0.022261`, avg `0.001198`, median `0.001186`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.031715`, avg `-0.002213`, median `-0.001121`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.4875`, primary_mae `0.045382`, avg `-0.004886`, median `-0.010169`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.080446`, avg `0.000841`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.7`, primary_closer `0.6`, primary_mae `0.106204`, avg `0.003917`, median `0.035771`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4875`, primary_mae `0.022261`, avg `0.001198`, median `0.001186`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.031715`, avg `-0.002213`, median `-0.001121`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.4875`, primary_mae `0.045382`, avg `-0.004886`, median `-0.010169`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.080446`, avg `0.000841`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.7`, primary_closer `0.6`, primary_mae `0.106204`, avg `0.003917`, median `0.035771`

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
