# Historical Replay Benchmark

Generated at: `2026-12-10T11:15:03.199658+00:00`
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
- primary_hit_rate: `0.625`
- secondary_hit_rate: `0.375`
- primary_vs_secondary_accuracy_spread: `0.25`
- primary_closer_than_secondary_rate: `0.5125`
- primary_mean_absolute_error: `0.019383`
- secondary_mean_absolute_error: `0.02008`
- primary_error_advantage: `0.000697`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.625`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.021357`
- secondary_mean_absolute_error: `0.020763`
- primary_error_advantage: `-0.000594`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.45`
- primary_vs_secondary_accuracy_spread: `0.1`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.026452`
- secondary_mean_absolute_error: `0.027937`
- primary_error_advantage: `0.001485`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.625`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.4125`
- secondary_hit_rate: `0.5875`
- primary_vs_secondary_accuracy_spread: `-0.175`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.051897`
- secondary_mean_absolute_error: `0.039023`
- primary_error_advantage: `-0.012874`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.3125`
- secondary_hit_rate: `0.6875`
- primary_vs_secondary_accuracy_spread: `-0.375`
- primary_closer_than_secondary_rate: `0.2625`
- primary_mean_absolute_error: `0.107813`
- secondary_mean_absolute_error: `0.074761`
- primary_error_advantage: `-0.033052`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.225`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.375`, path_mae `0.017804`, as_primary `0`, as_primary_hit `None`, avg `-0.002909`, median `-0.006644`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.019808`, as_primary `0`, as_primary_hit `None`, avg `-0.005305`, median `-0.010133`
- 10d: sample `80`, direction_hit `0.45`, path_mae `0.025874`, as_primary `0`, as_primary_hit `None`, avg `-0.001505`, median `-0.005557`
- 20d: sample `80`, direction_hit `0.5875`, path_mae `0.033666`, as_primary `0`, as_primary_hit `None`, avg `0.004809`, median `0.0102`
- 60d: sample `80`, direction_hit `0.6875`, path_mae `0.072662`, as_primary `0`, as_primary_hit `None`, avg `0.034257`, median `0.073009`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.375`, path_mae `0.020405`, as_primary `0`, as_primary_hit `None`, avg `-0.002909`, median `-0.006644`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.021147`, as_primary `0`, as_primary_hit `None`, avg `-0.005305`, median `-0.010133`
- 10d: sample `80`, direction_hit `0.45`, path_mae `0.029951`, as_primary `0`, as_primary_hit `None`, avg `-0.001505`, median `-0.005557`
- 20d: sample `80`, direction_hit `0.5875`, path_mae `0.05182`, as_primary `0`, as_primary_hit `None`, avg `0.004809`, median `0.0102`
- 60d: sample `80`, direction_hit `0.6875`, path_mae `0.074398`, as_primary `0`, as_primary_hit `None`, avg `0.034257`, median `0.073009`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.625`, path_mae `0.019383`, as_primary `80`, as_primary_hit `0.375`, avg `-0.002909`, median `-0.006644`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.021357`, as_primary `80`, as_primary_hit `0.425`, avg `-0.005305`, median `-0.010133`
- 10d: sample `80`, direction_hit `0.55`, path_mae `0.026452`, as_primary `80`, as_primary_hit `0.45`, avg `-0.001505`, median `-0.005557`
- 20d: sample `80`, direction_hit `0.4125`, path_mae `0.051897`, as_primary `80`, as_primary_hit `0.5875`, avg `0.004809`, median `0.0102`
- 60d: sample `80`, direction_hit `0.3125`, path_mae `0.107813`, as_primary `80`, as_primary_hit `0.6875`, avg `0.034257`, median `0.073009`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.375`, path_mae `0.017405`, as_primary `0`, as_primary_hit `None`, avg `-0.002909`, median `-0.006644`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.018982`, as_primary `0`, as_primary_hit `None`, avg `-0.005305`, median `-0.010133`
- 10d: sample `80`, direction_hit `0.45`, path_mae `0.024665`, as_primary `0`, as_primary_hit `None`, avg `-0.001505`, median `-0.005557`
- 20d: sample `80`, direction_hit `0.5875`, path_mae `0.03086`, as_primary `0`, as_primary_hit `None`, avg `0.004809`, median `0.0102`
- 60d: sample `80`, direction_hit `0.6875`, path_mae `0.068206`, as_primary `0`, as_primary_hit `None`, avg `0.034257`, median `0.073009`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.625`, primary_closer `0.5125`, primary_mae `0.019383`, avg `-0.002909`, median `-0.006644`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.4875`, primary_mae `0.021357`, avg `-0.005305`, median `-0.010133`
- 10d: sample `80`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.026452`, avg `-0.001505`, median `-0.005557`
- 20d: sample `80`, primary_hit `0.4125`, primary_closer `0.4`, primary_mae `0.051897`, avg `0.004809`, median `0.0102`
- 60d: sample `80`, primary_hit `0.3125`, primary_closer `0.2625`, primary_mae `0.107813`, avg `0.034257`, median `0.073009`

## Predictor Performance

### bounce_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.026666`, avg `0.006694`, median `0.011815`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.45`, primary_mae `0.029428`, avg `0.012842`, median `0.013291`
- 10d: sample `20`, primary_hit `0.5`, primary_closer `0.4`, primary_mae `0.03586`, avg `-0.00156`, median `0.000763`
- 20d: sample `20`, primary_hit `0.75`, primary_closer `0.3`, primary_mae `0.081652`, avg `-0.03388`, median `-0.029267`
- 60d: sample `20`, primary_hit `0.45`, primary_closer `0.25`, primary_mae `0.142652`, avg `-0.01818`, median `0.017307`

### trend_reversal_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.8`, primary_closer `0.65`, primary_mae `0.011286`, avg `-0.009859`, median `-0.00943`
- 5d: sample `20`, primary_hit `0.8`, primary_closer `0.75`, primary_mae `0.010004`, avg `-0.014523`, median `-0.016563`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.65`, primary_mae `0.018737`, avg `-0.005209`, median `-0.008001`
- 20d: sample `20`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.031487`, avg `0.015806`, median `0.022224`
- 60d: sample `20`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.064284`, avg `0.046846`, median `0.068582`

### risk_expansion_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.625`, primary_closer `0.45`, primary_mae `0.019791`, avg `-0.004235`, median `-0.006006`
- 5d: sample `40`, primary_hit `0.6`, primary_closer `0.375`, primary_mae `0.022998`, avg `-0.009769`, median `-0.007948`
- 10d: sample `40`, primary_hit `0.575`, primary_closer `0.475`, primary_mae `0.025606`, avg `0.000374`, median `-0.005557`
- 20d: sample `40`, primary_hit `0.325`, primary_closer `0.475`, primary_mae `0.047225`, avg `0.018656`, median `0.016214`
- 60d: sample `40`, primary_hit `0.275`, primary_closer `0.275`, primary_mae `0.112158`, avg `0.054181`, median `0.075709`

## Best Predictor By Horizon

- 3d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.011286, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.75, 'primary_mean_absolute_error': 0.010004, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.018737, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.031487, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.064284, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.625, 'secondary_hit_rate': 0.375, 'primary_vs_secondary_accuracy_spread': 0.25, 'primary_closer_than_secondary_rate': 0.5125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017405, 'direction_hit_rate': 0.375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020405, 'direction_hit_rate': 0.375}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.011286, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018982, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021357, 'direction_hit_rate': 0.575}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.75, 'primary_mean_absolute_error': 0.010004, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_vs_secondary_accuracy_spread': 0.1, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024665, 'direction_hit_rate': 0.45}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029951, 'direction_hit_rate': 0.45}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.018737, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.5875, 'primary_vs_secondary_accuracy_spread': -0.175, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.03086, 'direction_hit_rate': 0.5875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.051897, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.031487, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3125, 'secondary_hit_rate': 0.6875, 'primary_vs_secondary_accuracy_spread': -0.375, 'primary_closer_than_secondary_rate': 0.2625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.068206, 'direction_hit_rate': 0.6875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.107813, 'direction_hit_rate': 0.3125}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.064284, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `1.0`, primary_closer `0.875`, primary_mae `0.005399`, avg `-0.011365`, median `-0.011211`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.011926`, avg `-0.015114`, median `-0.017924`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.017861`, avg `-0.000346`, median `0.002944`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.031911`, avg `0.017877`, median `0.022397`
- 60d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.064257`, avg `0.033314`, median `0.068582`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.875`, primary_closer `0.75`, primary_mae `0.009786`, avg `-0.011057`, median `-0.011211`
- 5d: sample `16`, primary_hit `0.8125`, primary_closer `0.75`, primary_mae `0.010207`, avg `-0.014226`, median `-0.016563`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.5625`, primary_mae `0.018192`, avg `-0.000516`, median `0.001337`
- 20d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.031717`, avg `0.015876`, median `0.021413`
- 60d: sample `16`, primary_hit `0.3125`, primary_closer `0.3125`, primary_mae `0.063527`, avg `0.041687`, median `0.068582`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.5625`, primary_mae `0.027404`, avg `0.009276`, median `0.017627`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.375`, primary_mae `0.03122`, avg `0.015986`, median `0.02246`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.034123`, avg `-0.004115`, median `0.000763`
- 20d: sample `16`, primary_hit `0.8125`, primary_closer `0.3125`, primary_mae `0.079851`, avg `-0.03747`, median `-0.029267`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.140523`, avg `-0.02735`, median `-0.003377`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.625`, primary_closer `0.5125`, primary_mae `0.019383`, avg `-0.002909`, median `-0.006644`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.4875`, primary_mae `0.021357`, avg `-0.005305`, median `-0.010133`
- 10d: sample `80`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.026452`, avg `-0.001505`, median `-0.005557`
- 20d: sample `80`, primary_hit `0.4125`, primary_closer `0.4`, primary_mae `0.051897`, avg `0.004809`, median `0.0102`
- 60d: sample `80`, primary_hit `0.3125`, primary_closer `0.2625`, primary_mae `0.107813`, avg `0.034257`, median `0.073009`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.625`, primary_closer `0.5125`, primary_mae `0.019383`, avg `-0.002909`, median `-0.006644`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.4875`, primary_mae `0.021357`, avg `-0.005305`, median `-0.010133`
- 10d: sample `80`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.026452`, avg `-0.001505`, median `-0.005557`
- 20d: sample `80`, primary_hit `0.4125`, primary_closer `0.4`, primary_mae `0.051897`, avg `0.004809`, median `0.0102`
- 60d: sample `80`, primary_hit `0.3125`, primary_closer `0.2625`, primary_mae `0.107813`, avg `0.034257`, median `0.073009`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.8`, primary_closer `0.65`, primary_mae `0.011286`, avg `-0.009859`, median `-0.00943`
- 5d: sample `20`, primary_hit `0.8`, primary_closer `0.75`, primary_mae `0.010004`, avg `-0.014523`, median `-0.016563`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.65`, primary_mae `0.018737`, avg `-0.005209`, median `-0.008001`
- 20d: sample `20`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.031487`, avg `0.015806`, median `0.022224`
- 60d: sample `20`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.064284`, avg `0.046846`, median `0.068582`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.575`, primary_closer `0.4`, primary_mae `0.023957`, avg `-0.001279`, median `-0.004917`
- 5d: sample `40`, primary_hit `0.55`, primary_closer `0.425`, primary_mae `0.022688`, avg `-0.001647`, median `-0.007072`
- 10d: sample `40`, primary_hit `0.525`, primary_closer `0.375`, primary_mae `0.027334`, avg `-0.002646`, median `-0.003256`
- 20d: sample `40`, primary_hit `0.6`, primary_closer `0.325`, primary_mae `0.061906`, avg `-0.011488`, median `-0.009323`
- 60d: sample `40`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.111994`, avg `0.010696`, median `0.052758`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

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
