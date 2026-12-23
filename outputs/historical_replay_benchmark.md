# Historical Replay Benchmark

Generated at: `2026-12-23T00:37:05.563850+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `WEAK`
Overfit warning: `{'level': 'medium', 'reasons': ['high signal confirmation is mixed or not better in historical replay'], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

> Historical replay is only a research benchmark. It is not forward validation and does not confirm alpha.

## Core Questions

- primary_scenario_beats_secondary: `yes_historical_replay`
- moderate_or_strong_edge_beats_no_edge: `insufficient_comparison_samples`
- signal_confirmation_high_samples_more_accurate: `historical_replay_mixed_or_not_better_keep_confidence_capped`
- data_enhancement_improves_prediction_quality: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
- forward_validation_required: `yes_daily_forward_validation_remains_decisive`

## Primary vs Secondary Scenario

### 3d
- sample_size: `80`
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.625`
- primary_mean_absolute_error: `0.017748`
- secondary_mean_absolute_error: `0.021788`
- primary_error_advantage: `0.00404`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.625`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `-0.2`
- primary_closer_than_secondary_rate: `0.5625`
- primary_mean_absolute_error: `0.021852`
- secondary_mean_absolute_error: `0.029036`
- primary_error_advantage: `0.007184`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5625`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.525`
- primary_mean_absolute_error: `0.043893`
- secondary_mean_absolute_error: `0.043023`
- primary_error_advantage: `-0.00087`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.525`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.5125`
- primary_mean_absolute_error: `0.075906`
- secondary_mean_absolute_error: `0.080018`
- primary_error_advantage: `0.004112`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5125`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.3875`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `-0.225`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.104766`
- secondary_mean_absolute_error: `0.094757`
- primary_error_advantage: `-0.010009`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4625`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.018338`, as_primary `0`, as_primary_hit `None`, avg `-0.004133`, median `-0.003501`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.021554`, as_primary `0`, as_primary_hit `None`, avg `-0.005555`, median `-0.004193`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.032521`, as_primary `0`, as_primary_hit `None`, avg `-0.007373`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.050641`, as_primary `0`, as_primary_hit `None`, avg `-0.002818`, median `0.007371`
- 60d: sample `80`, direction_hit `0.5375`, path_mae `0.07293`, as_primary `0`, as_primary_hit `None`, avg `0.009057`, median `0.009681`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.019918`, as_primary `40`, as_primary_hit `0.45`, avg `-0.004133`, median `-0.003501`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.026282`, as_primary `40`, as_primary_hit `0.325`, avg `-0.005555`, median `-0.004193`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.047492`, as_primary `40`, as_primary_hit `0.3`, avg `-0.007373`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.074946`, as_primary `40`, as_primary_hit `0.5`, avg `-0.002818`, median `0.007371`
- 60d: sample `80`, direction_hit `0.5375`, path_mae `0.101401`, as_primary `40`, as_primary_hit `0.425`, avg `0.009057`, median `0.009681`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5375`, path_mae `0.019618`, as_primary `40`, as_primary_hit `0.475`, avg `-0.004133`, median `-0.003501`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.024606`, as_primary `40`, as_primary_hit `0.525`, avg `-0.005555`, median `-0.004193`
- 10d: sample `80`, direction_hit `0.6625`, path_mae `0.039424`, as_primary `40`, as_primary_hit `0.375`, avg `-0.007373`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.080978`, as_primary `40`, as_primary_hit `0.55`, avg `-0.002818`, median `0.007371`
- 60d: sample `80`, direction_hit `0.4625`, path_mae `0.098122`, as_primary `40`, as_primary_hit `0.65`, avg `0.009057`, median `0.009681`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.017264`, as_primary `0`, as_primary_hit `None`, avg `-0.004133`, median `-0.003501`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.019819`, as_primary `0`, as_primary_hit `None`, avg `-0.005555`, median `-0.004193`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.029618`, as_primary `0`, as_primary_hit `None`, avg `-0.007373`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.048539`, as_primary `0`, as_primary_hit `None`, avg `-0.002818`, median `0.007371`
- 60d: sample `80`, direction_hit `0.5375`, path_mae `0.070032`, as_primary `0`, as_primary_hit `None`, avg `0.009057`, median `0.009681`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.625`, primary_mae `0.017748`, avg `-0.004133`, median `-0.003501`
- 5d: sample `80`, primary_hit `0.4`, primary_closer `0.5625`, primary_mae `0.021852`, avg `-0.005555`, median `-0.004193`
- 10d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.043893`, avg `-0.007373`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.5125`, primary_mae `0.075906`, avg `-0.002818`, median `0.007371`
- 60d: sample `80`, primary_hit `0.3875`, primary_closer `0.4625`, primary_mae `0.104766`, avg `0.009057`, median `0.009681`

## Predictor Performance

### bounce_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.4833`, primary_closer `0.6167`, primary_mae `0.015041`, avg `-0.005192`, median `-0.003773`
- 5d: sample `60`, primary_hit `0.3667`, primary_closer `0.5167`, primary_mae `0.01838`, avg `-0.007941`, median `-0.004648`
- 10d: sample `60`, primary_hit `0.4667`, primary_closer `0.5167`, primary_mae `0.034008`, avg `-0.011667`, median `-0.015748`
- 20d: sample `60`, primary_hit `0.5167`, primary_closer `0.5`, primary_mae `0.065265`, avg `-0.012711`, median `-0.001434`
- 60d: sample `60`, primary_hit `0.45`, primary_closer `0.4833`, primary_mae `0.084075`, avg `-0.002389`, median `-0.009158`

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
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.5`, primary_closer `0.65`, primary_mae `0.025868`, avg `-0.000958`, median `-0.00123`
- 5d: sample `20`, primary_hit `0.5`, primary_closer `0.7`, primary_mae `0.032269`, avg `0.001603`, median `0.00023`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.55`, primary_mae `0.073547`, avg `0.005507`, median `0.011033`
- 20d: sample `20`, primary_hit `0.35`, primary_closer `0.55`, primary_mae `0.107831`, avg `0.026862`, median `0.021625`
- 60d: sample `20`, primary_hit `0.2`, primary_closer `0.4`, primary_mae `0.166837`, avg `0.043395`, median `0.065181`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.4833, 'primary_closer_than_secondary_rate': 0.6167, 'primary_mean_absolute_error': 0.015041, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.3667, 'primary_closer_than_secondary_rate': 0.5167, 'primary_mean_absolute_error': 0.01838, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.4667, 'primary_closer_than_secondary_rate': 0.5167, 'primary_mean_absolute_error': 0.034008, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5167, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.065265, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.4833, 'primary_mean_absolute_error': 0.084075, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017264, 'direction_hit_rate': 0.4625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019918, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.4833, 'primary_closer_than_secondary_rate': 0.6167, 'primary_mean_absolute_error': 0.015041, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': -0.2, 'primary_closer_than_secondary_rate': 0.5625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019819, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026282, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.3667, 'primary_closer_than_secondary_rate': 0.5167, 'primary_mean_absolute_error': 0.01838, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.525, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029618, 'direction_hit_rate': 0.3375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.047492, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.4667, 'primary_closer_than_secondary_rate': 0.5167, 'primary_mean_absolute_error': 0.034008, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.5125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048539, 'direction_hit_rate': 0.525}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.080978, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5167, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.065265, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': -0.225, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.070032, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.101401, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.4833, 'primary_mean_absolute_error': 0.084075, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.015659`, avg `-0.002335`, median `-0.003912`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.018311`, avg `4.1e-05`, median `-0.002011`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.031306`, avg `0.003756`, median `-0.01057`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.055934`, avg `0.015217`, median `0.019745`
- 60d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.106326`, avg `0.013132`, median `0.004851`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.016916`, avg `-0.003546`, median `-0.003912`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.625`, primary_mae `0.01958`, avg `-0.006589`, median `-0.004713`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.034031`, avg `-0.004082`, median `-0.013277`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.625`, primary_mae `0.06149`, avg `0.003747`, median `0.016513`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.108843`, avg `0.005566`, median `-0.004019`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.016916`, avg `-0.003546`, median `-0.003912`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.625`, primary_mae `0.01958`, avg `-0.006589`, median `-0.004713`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.034031`, avg `-0.004082`, median `-0.013277`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.625`, primary_mae `0.06149`, avg `0.003747`, median `0.016513`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.108843`, avg `0.005566`, median `-0.004019`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.625`, primary_mae `0.017748`, avg `-0.004133`, median `-0.003501`
- 5d: sample `80`, primary_hit `0.4`, primary_closer `0.5625`, primary_mae `0.021852`, avg `-0.005555`, median `-0.004193`
- 10d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.043893`, avg `-0.007373`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.5125`, primary_mae `0.075906`, avg `-0.002818`, median `0.007371`
- 60d: sample `80`, primary_hit `0.3875`, primary_closer `0.4625`, primary_mae `0.104766`, avg `0.009057`, median `0.009681`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.625`, primary_mae `0.017748`, avg `-0.004133`, median `-0.003501`
- 5d: sample `80`, primary_hit `0.4`, primary_closer `0.5625`, primary_mae `0.021852`, avg `-0.005555`, median `-0.004193`
- 10d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.043893`, avg `-0.007373`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.5125`, primary_mae `0.075906`, avg `-0.002818`, median `0.007371`
- 60d: sample `80`, primary_hit `0.3875`, primary_closer `0.4625`, primary_mae `0.104766`, avg `0.009057`, median `0.009681`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.4833`, primary_closer `0.6167`, primary_mae `0.015041`, avg `-0.005192`, median `-0.003773`
- 5d: sample `60`, primary_hit `0.3667`, primary_closer `0.5167`, primary_mae `0.01838`, avg `-0.007941`, median `-0.004648`
- 10d: sample `60`, primary_hit `0.4667`, primary_closer `0.5167`, primary_mae `0.034008`, avg `-0.011667`, median `-0.015748`
- 20d: sample `60`, primary_hit `0.5167`, primary_closer `0.5`, primary_mae `0.065265`, avg `-0.012711`, median `-0.001434`
- 60d: sample `60`, primary_hit `0.45`, primary_closer `0.4833`, primary_mae `0.084075`, avg `-0.002389`, median `-0.009158`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.5`, primary_closer `0.65`, primary_mae `0.025868`, avg `-0.000958`, median `-0.00123`
- 5d: sample `20`, primary_hit `0.5`, primary_closer `0.7`, primary_mae `0.032269`, avg `0.001603`, median `0.00023`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.55`, primary_mae `0.073547`, avg `0.005507`, median `0.011033`
- 20d: sample `20`, primary_hit `0.35`, primary_closer `0.55`, primary_mae `0.107831`, avg `0.026862`, median `0.021625`
- 60d: sample `20`, primary_hit `0.2`, primary_closer `0.4`, primary_mae `0.166837`, avg `0.043395`, median `0.065181`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.625`, primary_mae `0.017748`, avg `-0.004133`, median `-0.003501`
- 5d: sample `80`, primary_hit `0.4`, primary_closer `0.5625`, primary_mae `0.021852`, avg `-0.005555`, median `-0.004193`
- 10d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.043893`, avg `-0.007373`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.5125`, primary_mae `0.075906`, avg `-0.002818`, median `0.007371`
- 60d: sample `80`, primary_hit `0.3875`, primary_closer `0.4625`, primary_mae `0.104766`, avg `0.009057`, median `0.009681`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.625`, primary_mae `0.017748`, avg `-0.004133`, median `-0.003501`
- 5d: sample `80`, primary_hit `0.4`, primary_closer `0.5625`, primary_mae `0.021852`, avg `-0.005555`, median `-0.004193`
- 10d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.043893`, avg `-0.007373`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.5125`, primary_mae `0.075906`, avg `-0.002818`, median `0.007371`
- 60d: sample `80`, primary_hit `0.3875`, primary_closer `0.4625`, primary_mae `0.104766`, avg `0.009057`, median `0.009681`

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
