# Historical Replay Benchmark

Generated at: `2026-12-02T17:03:04.265520+00:00`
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
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.018392`
- secondary_mean_absolute_error: `0.018559`
- primary_error_advantage: `0.000167`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.6`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.021603`
- secondary_mean_absolute_error: `0.022069`
- primary_error_advantage: `0.000466`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.6625`
- secondary_hit_rate: `0.3375`
- primary_vs_secondary_accuracy_spread: `0.325`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.031101`
- secondary_mean_absolute_error: `0.032542`
- primary_error_advantage: `0.001441`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.6`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.070729`
- secondary_mean_absolute_error: `0.065957`
- primary_error_advantage: `-0.004772`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.45`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.114023`
- secondary_mean_absolute_error: `0.11599`
- primary_error_advantage: `0.001967`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.017609`, as_primary `0`, as_primary_hit `None`, avg `0.000257`, median `-0.003921`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.020872`, as_primary `0`, as_primary_hit `None`, avg `-0.001288`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.028257`, as_primary `0`, as_primary_hit `None`, avg `-0.001848`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.051568`, as_primary `0`, as_primary_hit `None`, avg `0.011916`, median `0.005177`
- 60d: sample `80`, direction_hit `0.525`, path_mae `0.094791`, as_primary `0`, as_primary_hit `None`, avg `0.009758`, median `0.003892`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.018153`, as_primary `0`, as_primary_hit `None`, avg `0.000257`, median `-0.003921`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.021878`, as_primary `0`, as_primary_hit `None`, avg `-0.001288`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.035973`, as_primary `0`, as_primary_hit `None`, avg `-0.001848`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.075022`, as_primary `0`, as_primary_hit `None`, avg `0.011916`, median `0.005177`
- 60d: sample `80`, direction_hit `0.525`, path_mae `0.125837`, as_primary `0`, as_primary_hit `None`, avg `0.009758`, median `0.003892`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.018392`, as_primary `80`, as_primary_hit `0.4125`, avg `0.000257`, median `-0.003921`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.021603`, as_primary `80`, as_primary_hit `0.475`, avg `-0.001288`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.6625`, path_mae `0.031101`, as_primary `80`, as_primary_hit `0.3375`, avg `-0.001848`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.070729`, as_primary `80`, as_primary_hit `0.5125`, avg `0.011916`, median `0.005177`
- 60d: sample `80`, direction_hit `0.475`, path_mae `0.114023`, as_primary `80`, as_primary_hit `0.525`, avg `0.009758`, median `0.003892`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.017272`, as_primary `0`, as_primary_hit `None`, avg `0.000257`, median `-0.003921`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.021249`, as_primary `0`, as_primary_hit `None`, avg `-0.001288`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.027308`, as_primary `0`, as_primary_hit `None`, avg `-0.001848`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.048446`, as_primary `0`, as_primary_hit `None`, avg `0.011916`, median `0.005177`
- 60d: sample `80`, direction_hit `0.525`, path_mae `0.090706`, as_primary `0`, as_primary_hit `None`, avg `0.009758`, median `0.003892`

## Edge Status Performance

### RISK_WARNING
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.55`, primary_closer `0.45`, primary_mae `0.01803`, avg `0.003159`, median `-0.003189`
- 5d: sample `60`, primary_hit `0.4833`, primary_closer `0.45`, primary_mae `0.021781`, avg `0.002608`, median `0.002361`
- 10d: sample `60`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.033406`, avg `0.001467`, median `-0.012256`
- 20d: sample `60`, primary_hit `0.4833`, primary_closer `0.4833`, primary_mae `0.070733`, avg `0.014716`, median `0.005177`
- 60d: sample `60`, primary_hit `0.4833`, primary_closer `0.4833`, primary_mae `0.113474`, avg `0.008181`, median `0.002834`

### WEAK_EDGE
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.7`, primary_closer `0.55`, primary_mae `0.019477`, avg `-0.008449`, median `-0.009708`
- 5d: sample `20`, primary_hit `0.65`, primary_closer `0.55`, primary_mae `0.02107`, avg `-0.012977`, median `-0.016875`
- 10d: sample `20`, primary_hit `0.85`, primary_closer `0.7`, primary_mae `0.024186`, avg `-0.011794`, median `-0.015453`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.070718`, avg `0.003516`, median `0.005646`
- 60d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.11567`, avg `0.014489`, median `0.033628`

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
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.475`, primary_mae `0.018392`, avg `0.000257`, median `-0.003921`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.475`, primary_mae `0.021603`, avg `-0.001288`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.55`, primary_mae `0.031101`, avg `-0.001848`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.070729`, avg `0.011916`, median `0.005177`
- 60d: sample `80`, primary_hit `0.475`, primary_closer `0.475`, primary_mae `0.114023`, avg `0.009758`, median `0.003892`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.018392, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.021603, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6625, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.031101, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.070729, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.114023, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017272, 'direction_hit_rate': 0.4125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018392, 'direction_hit_rate': 0.5875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.018392, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020872, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021878, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.021603, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.3375, 'primary_vs_secondary_accuracy_spread': 0.325, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027308, 'direction_hit_rate': 0.3375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.035973, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6625, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.031101, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048446, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.075022, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.070729, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.090706, 'direction_hit_rate': 0.525}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.125837, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.114023, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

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
- 3d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.023325`, avg `0.017446`, median `0.030615`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.4375`, primary_mae `0.029638`, avg `0.018142`, median `0.028092`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.048631`, avg `0.018212`, median `0.001766`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.090318`, avg `0.026406`, median `0.000891`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.165927`, avg `0.025077`, median `0.004007`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.475`, primary_mae `0.018392`, avg `0.000257`, median `-0.003921`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.475`, primary_mae `0.021603`, avg `-0.001288`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.55`, primary_mae `0.031101`, avg `-0.001848`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.070729`, avg `0.011916`, median `0.005177`
- 60d: sample `80`, primary_hit `0.475`, primary_closer `0.475`, primary_mae `0.114023`, avg `0.009758`, median `0.003892`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.475`, primary_mae `0.018392`, avg `0.000257`, median `-0.003921`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.475`, primary_mae `0.021603`, avg `-0.001288`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.55`, primary_mae `0.031101`, avg `-0.001848`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.070729`, avg `0.011916`, median `0.005177`
- 60d: sample `80`, primary_hit `0.475`, primary_closer `0.475`, primary_mae `0.114023`, avg `0.009758`, median `0.003892`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.7`, primary_closer `0.5167`, primary_mae `0.0169`, avg `-0.005655`, median `-0.00764`
- 5d: sample `60`, primary_hit `0.6167`, primary_closer `0.5`, primary_mae `0.019352`, avg `-0.008869`, median `-0.013409`
- 10d: sample `60`, primary_hit `0.75`, primary_closer `0.6`, primary_mae `0.023792`, avg `-0.011157`, median `-0.016078`
- 20d: sample `60`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.062256`, avg `0.004556`, median `-0.000409`
- 60d: sample `60`, primary_hit `0.5`, primary_closer `0.5333`, primary_mae `0.095801`, avg `0.003639`, median `-0.000696`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.022866`, avg `0.017993`, median `0.030615`
- 5d: sample `20`, primary_hit `0.25`, primary_closer `0.4`, primary_mae `0.028357`, avg `0.021455`, median `0.036805`
- 10d: sample `20`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.053028`, avg `0.026077`, median `0.034436`
- 20d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.09615`, avg `0.033998`, median `0.017568`
- 60d: sample `20`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.168688`, avg `0.028116`, median `0.029904`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.475`, primary_mae `0.018392`, avg `0.000257`, median `-0.003921`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.475`, primary_mae `0.021603`, avg `-0.001288`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.55`, primary_mae `0.031101`, avg `-0.001848`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.070729`, avg `0.011916`, median `0.005177`
- 60d: sample `80`, primary_hit `0.475`, primary_closer `0.475`, primary_mae `0.114023`, avg `0.009758`, median `0.003892`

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
