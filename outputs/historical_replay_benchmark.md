# Historical Replay Benchmark

Generated at: `2026-12-03T03:09:29.507071+00:00`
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
- primary_hit_rate: `0.5875`
- secondary_hit_rate: `0.4125`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.018321`
- secondary_mean_absolute_error: `0.018804`
- primary_error_advantage: `0.000483`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.021895`
- secondary_mean_absolute_error: `0.022038`
- primary_error_advantage: `0.000143`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.6625`
- secondary_hit_rate: `0.3375`
- primary_vs_secondary_accuracy_spread: `0.325`
- primary_closer_than_secondary_rate: `0.525`
- primary_mean_absolute_error: `0.033031`
- secondary_mean_absolute_error: `0.032761`
- primary_error_advantage: `-0.00027`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5`
- secondary_hit_rate: `0.5`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.070937`
- secondary_mean_absolute_error: `0.067249`
- primary_error_advantage: `-0.003688`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.112037`
- secondary_mean_absolute_error: `0.118161`
- primary_error_advantage: `0.006124`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.575`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.017535`, as_primary `0`, as_primary_hit `None`, avg `1.2e-05`, median `-0.004292`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.02071`, as_primary `0`, as_primary_hit `None`, avg `-0.001256`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.027432`, as_primary `0`, as_primary_hit `None`, avg `-0.002067`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.5`, path_mae `0.051731`, as_primary `0`, as_primary_hit `None`, avg `0.010624`, median `-0.000409`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.094643`, as_primary `0`, as_primary_hit `None`, avg `0.007587`, median `0.002834`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.018398`, as_primary `0`, as_primary_hit `None`, avg `1.2e-05`, median `-0.004292`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.021847`, as_primary `0`, as_primary_hit `None`, avg `-0.001256`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.036192`, as_primary `0`, as_primary_hit `None`, avg `-0.002067`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.5`, path_mae `0.076314`, as_primary `0`, as_primary_hit `None`, avg `0.010624`, median `-0.000409`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.128007`, as_primary `0`, as_primary_hit `None`, avg `0.007587`, median `0.002834`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.018321`, as_primary `80`, as_primary_hit `0.4125`, avg `1.2e-05`, median `-0.004292`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.021895`, as_primary `80`, as_primary_hit `0.475`, avg `-0.001256`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.6625`, path_mae `0.033031`, as_primary `80`, as_primary_hit `0.3375`, avg `-0.002067`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.5`, path_mae `0.070937`, as_primary `80`, as_primary_hit `0.5`, avg `0.010624`, median `-0.000409`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.112037`, as_primary `80`, as_primary_hit `0.5125`, avg `0.007587`, median `0.002834`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.01729`, as_primary `0`, as_primary_hit `None`, avg `1.2e-05`, median `-0.004292`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.021221`, as_primary `0`, as_primary_hit `None`, avg `-0.001256`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.027483`, as_primary `0`, as_primary_hit `None`, avg `-0.002067`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.5`, path_mae `0.048798`, as_primary `0`, as_primary_hit `None`, avg `0.010624`, median `-0.000409`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.090417`, as_primary `0`, as_primary_hit `None`, avg `0.007587`, median `0.002834`

## Edge Status Performance

### RISK_WARNING
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.019642`, avg `0.008271`, median `0.004106`
- 5d: sample `40`, primary_hit `0.475`, primary_closer `0.45`, primary_mae `0.024501`, avg `0.008023`, median `0.006821`
- 10d: sample `40`, primary_hit `0.525`, primary_closer `0.5`, primary_mae `0.039887`, avg `0.007546`, median `-0.012329`
- 20d: sample `40`, primary_hit `0.475`, primary_closer `0.525`, primary_mae `0.081866`, avg `0.021498`, median `0.011966`
- 60d: sample `40`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.136716`, avg `0.016119`, median `0.007695`

### WEAK_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.725`, primary_closer `0.55`, primary_mae `0.017001`, avg `-0.008246`, median `-0.010064`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.019289`, avg `-0.010536`, median `-0.009462`
- 10d: sample `40`, primary_hit `0.8`, primary_closer `0.55`, primary_mae `0.026176`, avg `-0.011681`, median `-0.014307`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.475`, primary_mae `0.060009`, avg `-0.000249`, median `-0.001364`
- 60d: sample `40`, primary_hit `0.525`, primary_closer `0.55`, primary_mae `0.087357`, avg `-0.000944`, median `-0.014598`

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
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.45`, primary_mae `0.018321`, avg `1.2e-05`, median `-0.004292`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.475`, primary_mae `0.021895`, avg `-0.001256`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.525`, primary_mae `0.033031`, avg `-0.002067`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.070937`, avg `0.010624`, median `-0.000409`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.112037`, avg `0.007587`, median `0.002834`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.018321, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.021895, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6625, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.033031, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.070937, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.112037, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01729, 'direction_hit_rate': 0.4125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018398, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.018321, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02071, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021895, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.021895, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.3375, 'primary_vs_secondary_accuracy_spread': 0.325, 'primary_closer_than_secondary_rate': 0.525, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027432, 'direction_hit_rate': 0.3375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.036192, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6625, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.033031, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048798, 'direction_hit_rate': 0.5}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.076314, 'direction_hit_rate': 0.5}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.070937, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.090417, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.128007, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.112037, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.016183`, avg `-0.002751`, median `-0.007445`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.022218`, avg `-0.000966`, median `-0.005203`
- 10d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.028408`, avg `-0.007901`, median `-0.027951`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.058868`, avg `0.002467`, median `-0.010097`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.081936`, avg `-0.030667`, median `-0.05826`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.6875`, primary_closer `0.375`, primary_mae `0.015804`, avg `-0.002148`, median `-0.004194`
- 5d: sample `16`, primary_hit `0.6875`, primary_closer `0.4375`, primary_mae `0.021888`, avg `-0.003269`, median `-0.009666`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.029328`, avg `-0.008209`, median `-0.026955`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.5625`, primary_mae `0.067959`, avg `0.01149`, median `-0.008081`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.102614`, avg `-0.005539`, median `-0.020081`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.022578`, avg `0.016699`, median `0.028008`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.4375`, primary_mae `0.029016`, avg `0.01752`, median `0.028092`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.051148`, avg `0.020729`, median `0.009188`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.090913`, avg `0.031337`, median `0.003252`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.167403`, avg `0.023601`, median `0.004007`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.45`, primary_mae `0.018321`, avg `1.2e-05`, median `-0.004292`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.475`, primary_mae `0.021895`, avg `-0.001256`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.525`, primary_mae `0.033031`, avg `-0.002067`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.070937`, avg `0.010624`, median `-0.000409`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.112037`, avg `0.007587`, median `0.002834`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.45`, primary_mae `0.018321`, avg `1.2e-05`, median `-0.004292`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.475`, primary_mae `0.021895`, avg `-0.001256`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.525`, primary_mae `0.033031`, avg `-0.002067`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.070937`, avg `0.010624`, median `-0.000409`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.112037`, avg `0.007587`, median `0.002834`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.7`, primary_closer `0.4833`, primary_mae `0.016806`, avg `-0.005981`, median `-0.008299`
- 5d: sample `60`, primary_hit `0.6167`, primary_closer `0.5`, primary_mae `0.019741`, avg `-0.008827`, median `-0.013409`
- 10d: sample `60`, primary_hit `0.75`, primary_closer `0.5667`, primary_mae `0.026366`, avg `-0.011449`, median `-0.016078`
- 20d: sample `60`, primary_hit `0.5167`, primary_closer `0.5167`, primary_mae `0.062533`, avg `0.002833`, median `-0.001364`
- 60d: sample `60`, primary_hit `0.5167`, primary_closer `0.55`, primary_mae `0.093153`, avg `0.000745`, median `-0.004604`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.022866`, avg `0.017993`, median `0.030615`
- 5d: sample `20`, primary_hit `0.25`, primary_closer `0.4`, primary_mae `0.028357`, avg `0.021455`, median `0.036805`
- 10d: sample `20`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.053028`, avg `0.026077`, median `0.034436`
- 20d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.09615`, avg `0.033998`, median `0.017568`
- 60d: sample `20`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.168688`, avg `0.028116`, median `0.029904`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.45`, primary_mae `0.018321`, avg `1.2e-05`, median `-0.004292`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.475`, primary_mae `0.021895`, avg `-0.001256`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.525`, primary_mae `0.033031`, avg `-0.002067`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.070937`, avg `0.010624`, median `-0.000409`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.112037`, avg `0.007587`, median `0.002834`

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
