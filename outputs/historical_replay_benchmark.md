# Historical Replay Benchmark

Generated at: `2026-12-30T02:19:38.286395+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `WEAK`
Overfit warning: `{'level': 'medium', 'reasons': ['primary path is not closer than secondary path on most horizons', 'high signal confirmation is mixed or not better in historical replay'], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

> Historical replay is only a research benchmark. It is not forward validation and does not confirm alpha.

## Core Questions

- primary_scenario_beats_secondary: `not_proven_or_mixed`
- moderate_or_strong_edge_beats_no_edge: `insufficient_comparison_samples`
- signal_confirmation_high_samples_more_accurate: `historical_replay_mixed_or_not_better_keep_confidence_capped`
- data_enhancement_improves_prediction_quality: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
- forward_validation_required: `yes_daily_forward_validation_remains_decisive`

## Primary vs Secondary Scenario

### 3d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.7625`
- primary_vs_secondary_accuracy_spread: `-0.2`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.019279`
- secondary_mean_absolute_error: `0.014003`
- primary_error_advantage: `-0.005276`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.25`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.7`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.023017`
- secondary_mean_absolute_error: `0.019176`
- primary_error_advantage: `-0.003841`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.4`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.7375`
- primary_vs_secondary_accuracy_spread: `-0.175`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.044196`
- secondary_mean_absolute_error: `0.03561`
- primary_error_advantage: `-0.008586`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.4`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.6`
- secondary_hit_rate: `0.775`
- primary_vs_secondary_accuracy_spread: `-0.175`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.049789`
- secondary_mean_absolute_error: `0.05187`
- primary_error_advantage: `0.002081`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.6`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.6625`
- secondary_hit_rate: `0.8125`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.054662`
- secondary_mean_absolute_error: `0.064771`
- primary_error_advantage: `0.010109`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.5`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7625`, path_mae `0.013901`, as_primary `0`, as_primary_hit `None`, avg `0.010238`, median `0.012314`
- 5d: sample `80`, direction_hit `0.7`, path_mae `0.018008`, as_primary `0`, as_primary_hit `None`, avg `0.012585`, median `0.013182`
- 10d: sample `80`, direction_hit `0.7375`, path_mae `0.029562`, as_primary `0`, as_primary_hit `None`, avg `0.018742`, median `0.017776`
- 20d: sample `80`, direction_hit `0.775`, path_mae `0.039216`, as_primary `0`, as_primary_hit `None`, avg `0.03687`, median `0.034974`
- 60d: sample `80`, direction_hit `0.8125`, path_mae `0.05277`, as_primary `0`, as_primary_hit `None`, avg `0.074348`, median `0.093218`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7625`, path_mae `0.014095`, as_primary `40`, as_primary_hit `0.825`, avg `0.010238`, median `0.012314`
- 5d: sample `80`, direction_hit `0.7`, path_mae `0.019487`, as_primary `40`, as_primary_hit `0.75`, avg `0.012585`, median `0.013182`
- 10d: sample `80`, direction_hit `0.7375`, path_mae `0.037431`, as_primary `40`, as_primary_hit `0.8`, avg `0.018742`, median `0.017776`
- 20d: sample `80`, direction_hit `0.775`, path_mae `0.056215`, as_primary `40`, as_primary_hit `0.875`, avg `0.03687`, median `0.034974`
- 60d: sample `80`, direction_hit `0.8125`, path_mae `0.064911`, as_primary `40`, as_primary_hit `0.975`, avg `0.074348`, median `0.093218`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.2375`, path_mae `0.019544`, as_primary `40`, as_primary_hit `0.7`, avg `0.010238`, median `0.012314`
- 5d: sample `80`, direction_hit `0.3`, path_mae `0.023436`, as_primary `40`, as_primary_hit `0.65`, avg `0.012585`, median `0.013182`
- 10d: sample `80`, direction_hit `0.2625`, path_mae `0.042609`, as_primary `40`, as_primary_hit `0.675`, avg `0.018742`, median `0.017776`
- 20d: sample `80`, direction_hit `0.225`, path_mae `0.053639`, as_primary `40`, as_primary_hit `0.675`, avg `0.03687`, median `0.034974`
- 60d: sample `80`, direction_hit `0.1875`, path_mae `0.054726`, as_primary `40`, as_primary_hit `0.65`, avg `0.074348`, median `0.093218`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7625`, path_mae `0.01397`, as_primary `0`, as_primary_hit `None`, avg `0.010238`, median `0.012314`
- 5d: sample `80`, direction_hit `0.7`, path_mae `0.018234`, as_primary `0`, as_primary_hit `None`, avg `0.012585`, median `0.013182`
- 10d: sample `80`, direction_hit `0.7375`, path_mae `0.028702`, as_primary `0`, as_primary_hit `None`, avg `0.018742`, median `0.017776`
- 20d: sample `80`, direction_hit `0.775`, path_mae `0.036026`, as_primary `0`, as_primary_hit `None`, avg `0.03687`, median `0.034974`
- 60d: sample `80`, direction_hit `0.8125`, path_mae `0.049919`, as_primary `0`, as_primary_hit `None`, avg `0.074348`, median `0.093218`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.019279`, avg `0.010238`, median `0.012314`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.4625`, primary_mae `0.023017`, avg `0.012585`, median `0.013182`
- 10d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.044196`, avg `0.018742`, median `0.017776`
- 20d: sample `80`, primary_hit `0.6`, primary_closer `0.475`, primary_mae `0.049789`, avg `0.03687`, median `0.034974`
- 60d: sample `80`, primary_hit `0.6625`, primary_closer `0.5375`, primary_mae `0.054662`, avg `0.074348`, median `0.093218`

## Predictor Performance

### bounce_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.825`, primary_closer `0.525`, primary_mae `0.011084`, avg `0.010403`, median `0.012314`
- 5d: sample `40`, primary_hit `0.75`, primary_closer `0.45`, primary_mae `0.015399`, avg `0.012856`, median `0.013182`
- 10d: sample `40`, primary_hit `0.8`, primary_closer `0.375`, primary_mae `0.020898`, avg `0.016752`, median `0.013533`
- 20d: sample `40`, primary_hit `0.875`, primary_closer `0.325`, primary_mae `0.029694`, avg `0.03914`, median `0.037259`
- 60d: sample `40`, primary_hit `0.975`, primary_closer `0.5`, primary_mae `0.02254`, avg `0.089714`, median `0.093218`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.019302`, avg `-0.000227`, median `0.00025`
- 5d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.02056`, avg `-0.003139`, median `-0.01149`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.057396`, avg `-0.000586`, median `-0.007467`
- 20d: sample `20`, primary_hit `0.55`, primary_closer `0.65`, primary_mae `0.057203`, avg `-0.002303`, median `-0.026828`
- 60d: sample `20`, primary_hit `0.6`, primary_closer `0.65`, primary_mae `0.083535`, avg `-0.003076`, median `-0.050251`

### trend_reversal_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.1`, primary_closer `0.25`, primary_mae `0.035647`, avg `0.020371`, median `0.023963`
- 5d: sample `20`, primary_hit `0.15`, primary_closer `0.4`, primary_mae `0.04071`, avg `0.027766`, median `0.034442`
- 10d: sample `20`, primary_hit `0.1`, primary_closer `0.4`, primary_mae `0.077592`, avg `0.04205`, median `0.060125`
- 20d: sample `20`, primary_hit `0.1`, primary_closer `0.6`, primary_mae `0.082564`, avg `0.071503`, median `0.055075`
- 60d: sample `20`, primary_hit `0.1`, primary_closer `0.5`, primary_mae `0.090036`, avg `0.121039`, median `0.134085`

### risk_expansion_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.825, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.011084, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.015399, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.020898, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.875, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.029694, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.975, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.02254, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.7625, 'primary_vs_secondary_accuracy_spread': -0.2, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.013901, 'direction_hit_rate': 0.7625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019544, 'direction_hit_rate': 0.2375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.825, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.011084, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.7, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018008, 'direction_hit_rate': 0.7}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023436, 'direction_hit_rate': 0.3}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.015399, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.7375, 'primary_vs_secondary_accuracy_spread': -0.175, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028702, 'direction_hit_rate': 0.7375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.042609, 'direction_hit_rate': 0.2625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.020898, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.775, 'primary_vs_secondary_accuracy_spread': -0.175, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.036026, 'direction_hit_rate': 0.775}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.056215, 'direction_hit_rate': 0.775}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.875, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.029694, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.8125, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.049919, 'direction_hit_rate': 0.8125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.064911, 'direction_hit_rate': 0.8125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.975, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.02254, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.015206`, avg `0.011284`, median `0.018163`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.5`, primary_mae `0.022279`, avg `0.016165`, median `0.022921`
- 10d: sample `8`, primary_hit `0.75`, primary_closer `0.5`, primary_mae `0.029059`, avg `0.026272`, median `0.033393`
- 20d: sample `8`, primary_hit `1.0`, primary_closer `0.625`, primary_mae `0.017899`, avg `0.068029`, median `0.076146`
- 60d: sample `8`, primary_hit `1.0`, primary_closer `0.375`, primary_mae `0.019853`, avg `0.10708`, median `0.099778`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.8125`, primary_closer `0.5625`, primary_mae `0.011211`, avg `0.012658`, median `0.016447`
- 5d: sample `16`, primary_hit `0.75`, primary_closer `0.4375`, primary_mae `0.017791`, avg `0.015607`, median `0.020961`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.3125`, primary_mae `0.027835`, avg `0.021304`, median `0.017166`
- 20d: sample `16`, primary_hit `0.875`, primary_closer `0.4375`, primary_mae `0.033418`, avg `0.051009`, median `0.060676`
- 60d: sample `16`, primary_hit `1.0`, primary_closer `0.4375`, primary_mae `0.017582`, avg `0.106113`, median `0.099778`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.625`, primary_closer `0.5625`, primary_mae `0.016081`, avg `-0.004817`, median `-0.008533`
- 5d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.017095`, avg `-0.008261`, median `-0.017402`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.05017`, avg `-0.010599`, median `-0.015984`
- 20d: sample `16`, primary_hit `0.6875`, primary_closer `0.75`, primary_mae `0.041605`, avg `-0.018582`, median `-0.043153`
- 60d: sample `16`, primary_hit `0.625`, primary_closer `0.6875`, primary_mae `0.067803`, avg `-0.010609`, median `-0.056489`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.019279`, avg `0.010238`, median `0.012314`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.4625`, primary_mae `0.023017`, avg `0.012585`, median `0.013182`
- 10d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.044196`, avg `0.018742`, median `0.017776`
- 20d: sample `80`, primary_hit `0.6`, primary_closer `0.475`, primary_mae `0.049789`, avg `0.03687`, median `0.034974`
- 60d: sample `80`, primary_hit `0.6625`, primary_closer `0.5375`, primary_mae `0.054662`, avg `0.074348`, median `0.093218`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.019279`, avg `0.010238`, median `0.012314`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.4625`, primary_mae `0.023017`, avg `0.012585`, median `0.013182`
- 10d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.044196`, avg `0.018742`, median `0.017776`
- 20d: sample `80`, primary_hit `0.6`, primary_closer `0.475`, primary_mae `0.049789`, avg `0.03687`, median `0.034974`
- 60d: sample `80`, primary_hit `0.6625`, primary_closer `0.5375`, primary_mae `0.054662`, avg `0.074348`, median `0.093218`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.825`, primary_closer `0.525`, primary_mae `0.011084`, avg `0.010403`, median `0.012314`
- 5d: sample `40`, primary_hit `0.75`, primary_closer `0.45`, primary_mae `0.015399`, avg `0.012856`, median `0.013182`
- 10d: sample `40`, primary_hit `0.8`, primary_closer `0.375`, primary_mae `0.020898`, avg `0.016752`, median `0.013533`
- 20d: sample `40`, primary_hit `0.875`, primary_closer `0.325`, primary_mae `0.029694`, avg `0.03914`, median `0.037259`
- 60d: sample `40`, primary_hit `0.975`, primary_closer `0.5`, primary_mae `0.02254`, avg `0.089714`, median `0.093218`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.3`, primary_closer `0.35`, primary_mae `0.027475`, avg `0.010072`, median `0.014323`
- 5d: sample `40`, primary_hit `0.35`, primary_closer `0.475`, primary_mae `0.030635`, avg `0.012314`, median `0.012294`
- 10d: sample `40`, primary_hit `0.325`, primary_closer `0.475`, primary_mae `0.067494`, avg `0.020732`, median `0.024797`
- 20d: sample `40`, primary_hit `0.325`, primary_closer `0.625`, primary_mae `0.069884`, avg `0.0346`, median `0.033675`
- 60d: sample `40`, primary_hit `0.35`, primary_closer `0.575`, primary_mae `0.086785`, avg `0.058981`, median `0.085348`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.019279`, avg `0.010238`, median `0.012314`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.4625`, primary_mae `0.023017`, avg `0.012585`, median `0.013182`
- 10d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.044196`, avg `0.018742`, median `0.017776`
- 20d: sample `80`, primary_hit `0.6`, primary_closer `0.475`, primary_mae `0.049789`, avg `0.03687`, median `0.034974`
- 60d: sample `80`, primary_hit `0.6625`, primary_closer `0.5375`, primary_mae `0.054662`, avg `0.074348`, median `0.093218`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.019279`, avg `0.010238`, median `0.012314`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.4625`, primary_mae `0.023017`, avg `0.012585`, median `0.013182`
- 10d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.044196`, avg `0.018742`, median `0.017776`
- 20d: sample `80`, primary_hit `0.6`, primary_closer `0.475`, primary_mae `0.049789`, avg `0.03687`, median `0.034974`
- 60d: sample `80`, primary_hit `0.6625`, primary_closer `0.5375`, primary_mae `0.054662`, avg `0.074348`, median `0.093218`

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
