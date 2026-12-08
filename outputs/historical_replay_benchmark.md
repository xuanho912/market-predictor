# Historical Replay Benchmark

Generated at: `2026-12-08T02:13:48.159992+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `FAIL`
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
- primary_hit_rate: `0.4125`
- secondary_hit_rate: `0.5875`
- primary_vs_secondary_accuracy_spread: `-0.175`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.025334`
- secondary_mean_absolute_error: `0.020563`
- primary_error_advantage: `-0.004771`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4167`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.027099`
- secondary_mean_absolute_error: `0.023848`
- primary_error_advantage: `-0.003251`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.3833`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.325`
- secondary_hit_rate: `0.675`
- primary_vs_secondary_accuracy_spread: `-0.35`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.038764`
- secondary_mean_absolute_error: `0.036388`
- primary_error_advantage: `-0.002376`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4833`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.075`
- secondary_hit_rate: `0.925`
- primary_vs_secondary_accuracy_spread: `-0.85`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.051351`
- secondary_mean_absolute_error: `0.033817`
- primary_error_advantage: `-0.017534`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.025`
- secondary_hit_rate: `0.975`
- primary_vs_secondary_accuracy_spread: `-0.95`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.033963`
- secondary_mean_absolute_error: `0.029443`
- primary_error_advantage: `-0.00452`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5167`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.020695`, as_primary `0`, as_primary_hit `None`, avg `0.004582`, median `0.005362`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.02369`, as_primary `0`, as_primary_hit `None`, avg `0.008877`, median `0.005494`
- 10d: sample `80`, direction_hit `0.675`, path_mae `0.033385`, as_primary `0`, as_primary_hit `None`, avg `0.023277`, median `0.014521`
- 20d: sample `80`, direction_hit `0.925`, path_mae `0.02834`, as_primary `0`, as_primary_hit `None`, avg `0.067912`, median `0.066435`
- 60d: sample `80`, direction_hit `0.975`, path_mae `0.027911`, as_primary `0`, as_primary_hit `None`, avg `0.139843`, median `0.127674`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.021101`, as_primary `0`, as_primary_hit `None`, avg `0.004582`, median `0.005362`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.024588`, as_primary `0`, as_primary_hit `None`, avg `0.008877`, median `0.005494`
- 10d: sample `80`, direction_hit `0.675`, path_mae `0.041325`, as_primary `0`, as_primary_hit `None`, avg `0.023277`, median `0.014521`
- 20d: sample `80`, direction_hit `0.925`, path_mae `0.041138`, as_primary `0`, as_primary_hit `None`, avg `0.067912`, median `0.066435`
- 60d: sample `80`, direction_hit `0.975`, path_mae `0.034194`, as_primary `0`, as_primary_hit `None`, avg `0.139843`, median `0.127674`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.025334`, as_primary `80`, as_primary_hit `0.5875`, avg `0.004582`, median `0.005362`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.027099`, as_primary `80`, as_primary_hit `0.5375`, avg `0.008877`, median `0.005494`
- 10d: sample `80`, direction_hit `0.325`, path_mae `0.038764`, as_primary `80`, as_primary_hit `0.675`, avg `0.023277`, median `0.014521`
- 20d: sample `80`, direction_hit `0.075`, path_mae `0.051351`, as_primary `80`, as_primary_hit `0.925`, avg `0.067912`, median `0.066435`
- 60d: sample `80`, direction_hit `0.025`, path_mae `0.033963`, as_primary `80`, as_primary_hit `0.975`, avg `0.139843`, median `0.127674`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.02042`, as_primary `0`, as_primary_hit `None`, avg `0.004582`, median `0.005362`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.023596`, as_primary `0`, as_primary_hit `None`, avg `0.008877`, median `0.005494`
- 10d: sample `80`, direction_hit `0.675`, path_mae `0.031737`, as_primary `0`, as_primary_hit `None`, avg `0.023277`, median `0.014521`
- 20d: sample `80`, direction_hit `0.925`, path_mae `0.028309`, as_primary `0`, as_primary_hit `None`, avg `0.067912`, median `0.066435`
- 60d: sample `80`, direction_hit `0.975`, path_mae `0.025893`, as_primary `0`, as_primary_hit `None`, avg `0.139843`, median `0.127674`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.3875`, primary_mae `0.025334`, avg `0.004582`, median `0.005362`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.3875`, primary_mae `0.027099`, avg `0.008877`, median `0.005494`
- 10d: sample `80`, primary_hit `0.325`, primary_closer `0.425`, primary_mae `0.038764`, avg `0.023277`, median `0.014521`
- 20d: sample `80`, primary_hit `0.075`, primary_closer `0.35`, primary_mae `0.051351`, avg `0.067912`, median `0.066435`
- 60d: sample `80`, primary_hit `0.025`, primary_closer `0.425`, primary_mae `0.033963`, avg `0.139843`, median `0.127674`

## Predictor Performance

### bounce_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### downside_continuation_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### trend_reversal_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.018716`, avg `0.001463`, median `0.002581`
- 5d: sample `40`, primary_hit `0.55`, primary_closer `0.375`, primary_mae `0.020328`, avg `0.000388`, median `-0.004072`
- 10d: sample `40`, primary_hit `0.35`, primary_closer `0.5`, primary_mae `0.026256`, avg `0.006784`, median `0.005992`
- 20d: sample `40`, primary_hit `0.1`, primary_closer `0.45`, primary_mae `0.042354`, avg `0.046804`, median `0.047694`
- 60d: sample `40`, primary_hit `0.05`, primary_closer `0.625`, primary_mae `0.023082`, avg `0.100266`, median `0.11136`

### risk_expansion_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.031952`, avg `0.007701`, median `0.010679`
- 5d: sample `40`, primary_hit `0.375`, primary_closer `0.4`, primary_mae `0.033869`, avg `0.017365`, median `0.01893`
- 10d: sample `40`, primary_hit `0.3`, primary_closer `0.35`, primary_mae `0.051273`, avg `0.039771`, median `0.044774`
- 20d: sample `40`, primary_hit `0.05`, primary_closer `0.25`, primary_mae `0.060347`, avg `0.089019`, median `0.093826`
- 60d: sample `40`, primary_hit `0.0`, primary_closer `0.225`, primary_mae `0.044844`, avg `0.17942`, median `0.187363`

## Best Predictor By Horizon

- 3d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.018716, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.020328, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.026256, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.1, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.042354, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.05, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.023082, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.5875, 'primary_vs_secondary_accuracy_spread': -0.175, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02042, 'direction_hit_rate': 0.5875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025334, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.018716, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023596, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027099, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.020328, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.325, 'secondary_hit_rate': 0.675, 'primary_vs_secondary_accuracy_spread': -0.35, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.031737, 'direction_hit_rate': 0.675}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.041325, 'direction_hit_rate': 0.675}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.026256, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.075, 'secondary_hit_rate': 0.925, 'primary_vs_secondary_accuracy_spread': -0.85, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028309, 'direction_hit_rate': 0.925}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.051351, 'direction_hit_rate': 0.075}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.1, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.042354, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.025, 'secondary_hit_rate': 0.975, 'primary_vs_secondary_accuracy_spread': -0.95, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025893, 'direction_hit_rate': 0.975}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.034194, 'direction_hit_rate': 0.975}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.05, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.023082, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.375`, primary_mae `0.019096`, avg `-0.005707`, median `-0.005223`
- 5d: sample `8`, primary_hit `0.875`, primary_closer `0.125`, primary_mae `0.026472`, avg `-0.010815`, median `-0.015395`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.024035`, avg `0.001924`, median `0.004978`
- 20d: sample `8`, primary_hit `0.125`, primary_closer `0.375`, primary_mae `0.056556`, avg `0.05776`, median `0.065037`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.625`, primary_mae `0.01863`, avg `0.125325`, median `0.123101`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.5625`, primary_mae `0.015671`, avg `0.003484`, median `0.005429`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.023711`, avg `0.003549`, median `-0.005659`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.6875`, primary_mae `0.030626`, avg `0.009679`, median `0.01205`
- 20d: sample `16`, primary_hit `0.125`, primary_closer `0.4375`, primary_mae `0.052419`, avg `0.053695`, median `0.058396`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.6875`, primary_mae `0.018841`, avg `0.116895`, median `0.121185`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.039822`, avg `0.003914`, median `0.014754`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.037985`, avg `0.019786`, median `0.032051`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.3125`, primary_mae `0.057574`, avg `0.051989`, median `0.064099`
- 20d: sample `16`, primary_hit `0.0`, primary_closer `0.1875`, primary_mae `0.059597`, avg `0.12357`, median `0.127834`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.0625`, primary_mae `0.048979`, avg `0.238426`, median `0.240118`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.3875`, primary_mae `0.025334`, avg `0.004582`, median `0.005362`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.3875`, primary_mae `0.027099`, avg `0.008877`, median `0.005494`
- 10d: sample `80`, primary_hit `0.325`, primary_closer `0.425`, primary_mae `0.038764`, avg `0.023277`, median `0.014521`
- 20d: sample `80`, primary_hit `0.075`, primary_closer `0.35`, primary_mae `0.051351`, avg `0.067912`, median `0.066435`
- 60d: sample `80`, primary_hit `0.025`, primary_closer `0.425`, primary_mae `0.033963`, avg `0.139843`, median `0.127674`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.3875`, primary_mae `0.025334`, avg `0.004582`, median `0.005362`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.3875`, primary_mae `0.027099`, avg `0.008877`, median `0.005494`
- 10d: sample `80`, primary_hit `0.325`, primary_closer `0.425`, primary_mae `0.038764`, avg `0.023277`, median `0.014521`
- 20d: sample `80`, primary_hit `0.075`, primary_closer `0.35`, primary_mae `0.051351`, avg `0.067912`, median `0.066435`
- 60d: sample `80`, primary_hit `0.025`, primary_closer `0.425`, primary_mae `0.033963`, avg `0.139843`, median `0.127674`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.45`, primary_closer `0.4167`, primary_mae `0.020438`, avg `0.003817`, median `0.001849`
- 5d: sample `60`, primary_hit `0.5`, primary_closer `0.3833`, primary_mae `0.023398`, avg `0.004427`, median `2.8e-05`
- 10d: sample `60`, primary_hit `0.3667`, primary_closer `0.4833`, primary_mae `0.032142`, avg `0.012238`, median `0.007294`
- 20d: sample `60`, primary_hit `0.1`, primary_closer `0.4`, primary_mae `0.048643`, avg `0.051034`, median `0.050966`
- 60d: sample `60`, primary_hit `0.0333`, primary_closer `0.5167`, primary_mae `0.029809`, avg `0.109545`, median `0.117729`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.3`, primary_mae `0.040022`, avg `0.006877`, median `0.015537`
- 5d: sample `20`, primary_hit `0.35`, primary_closer `0.4`, primary_mae `0.038201`, avg `0.022226`, median `0.032051`
- 10d: sample `20`, primary_hit `0.2`, primary_closer `0.25`, primary_mae `0.058632`, avg `0.056397`, median `0.07091`
- 20d: sample `20`, primary_hit `0.0`, primary_closer `0.2`, primary_mae `0.059474`, avg `0.118546`, median `0.124409`
- 60d: sample `20`, primary_hit `0.0`, primary_closer `0.15`, primary_mae `0.046425`, avg `0.230735`, median `0.236895`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.3875`, primary_mae `0.025334`, avg `0.004582`, median `0.005362`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.3875`, primary_mae `0.027099`, avg `0.008877`, median `0.005494`
- 10d: sample `80`, primary_hit `0.325`, primary_closer `0.425`, primary_mae `0.038764`, avg `0.023277`, median `0.014521`
- 20d: sample `80`, primary_hit `0.075`, primary_closer `0.35`, primary_mae `0.051351`, avg `0.067912`, median `0.066435`
- 60d: sample `80`, primary_hit `0.025`, primary_closer `0.425`, primary_mae `0.033963`, avg `0.139843`, median `0.127674`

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
