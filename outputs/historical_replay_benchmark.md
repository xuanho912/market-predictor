# Historical Replay Benchmark

Generated at: `2026-12-16T21:07:21.216155+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `FAIL`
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
- primary_hit_rate: `0.5`
- secondary_hit_rate: `0.5`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.024062`
- secondary_mean_absolute_error: `0.019638`
- primary_error_advantage: `-0.004424`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.026275`
- secondary_mean_absolute_error: `0.024246`
- primary_error_advantage: `-0.002029`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `-0.2`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.034596`
- secondary_mean_absolute_error: `0.025889`
- primary_error_advantage: `-0.008707`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.3375`
- secondary_hit_rate: `0.6625`
- primary_vs_secondary_accuracy_spread: `-0.325`
- primary_closer_than_secondary_rate: `0.2125`
- primary_mean_absolute_error: `0.073194`
- secondary_mean_absolute_error: `0.03884`
- primary_error_advantage: `-0.034354`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.1625`
- secondary_hit_rate: `0.8375`
- primary_vs_secondary_accuracy_spread: `-0.675`
- primary_closer_than_secondary_rate: `0.225`
- primary_mean_absolute_error: `0.118829`
- secondary_mean_absolute_error: `0.063382`
- primary_error_advantage: `-0.055447`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.020465`, as_primary `0`, as_primary_hit `None`, avg `0.000893`, median `0.000483`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.026067`, as_primary `0`, as_primary_hit `None`, avg `0.005704`, median `0.003226`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.027626`, as_primary `0`, as_primary_hit `None`, avg `0.010599`, median `0.006589`
- 20d: sample `80`, direction_hit `0.6625`, path_mae `0.039935`, as_primary `0`, as_primary_hit `None`, avg `0.009153`, median `0.016362`
- 60d: sample `80`, direction_hit `0.8375`, path_mae `0.067992`, as_primary `0`, as_primary_hit `None`, avg `0.046553`, median `0.069763`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.023646`, as_primary `0`, as_primary_hit `None`, avg `0.000893`, median `0.000483`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.030717`, as_primary `0`, as_primary_hit `None`, avg `0.005704`, median `0.003226`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.032177`, as_primary `0`, as_primary_hit `None`, avg `0.010599`, median `0.006589`
- 20d: sample `80`, direction_hit `0.6625`, path_mae `0.063609`, as_primary `0`, as_primary_hit `None`, avg `0.009153`, median `0.016362`
- 60d: sample `80`, direction_hit `0.8375`, path_mae `0.066846`, as_primary `0`, as_primary_hit `None`, avg `0.046553`, median `0.069763`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.024062`, as_primary `80`, as_primary_hit `0.5`, avg `0.000893`, median `0.000483`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.026275`, as_primary `80`, as_primary_hit `0.5375`, avg `0.005704`, median `0.003226`
- 10d: sample `80`, direction_hit `0.4`, path_mae `0.034596`, as_primary `80`, as_primary_hit `0.6`, avg `0.010599`, median `0.006589`
- 20d: sample `80`, direction_hit `0.3375`, path_mae `0.073194`, as_primary `80`, as_primary_hit `0.6625`, avg `0.009153`, median `0.016362`
- 60d: sample `80`, direction_hit `0.1625`, path_mae `0.118829`, as_primary `80`, as_primary_hit `0.8375`, avg `0.046553`, median `0.069763`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.019638`, as_primary `0`, as_primary_hit `None`, avg `0.000893`, median `0.000483`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.024246`, as_primary `0`, as_primary_hit `None`, avg `0.005704`, median `0.003226`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.025889`, as_primary `0`, as_primary_hit `None`, avg `0.010599`, median `0.006589`
- 20d: sample `80`, direction_hit `0.6625`, path_mae `0.03884`, as_primary `0`, as_primary_hit `None`, avg `0.009153`, median `0.016362`
- 60d: sample `80`, direction_hit `0.8375`, path_mae `0.063382`, as_primary `0`, as_primary_hit `None`, avg `0.046553`, median `0.069763`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.024062`, avg `0.000893`, median `0.000483`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026275`, avg `0.005704`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.3625`, primary_mae `0.034596`, avg `0.010599`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3375`, primary_closer `0.2125`, primary_mae `0.073194`, avg `0.009153`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1625`, primary_closer `0.225`, primary_mae `0.118829`, avg `0.046553`, median `0.069763`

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
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.024062`, avg `0.000893`, median `0.000483`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026275`, avg `0.005704`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.3625`, primary_mae `0.034596`, avg `0.010599`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3375`, primary_closer `0.2125`, primary_mae `0.073194`, avg `0.009153`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1625`, primary_closer `0.225`, primary_mae `0.118829`, avg `0.046553`, median `0.069763`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.024062, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.026275, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.034596, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3375, 'primary_closer_than_secondary_rate': 0.2125, 'primary_mean_absolute_error': 0.073194, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.1625, 'primary_closer_than_secondary_rate': 0.225, 'primary_mean_absolute_error': 0.118829, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019638, 'direction_hit_rate': 0.5}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024062, 'direction_hit_rate': 0.5}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.024062, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024246, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030717, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.026275, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': -0.2, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025889, 'direction_hit_rate': 0.6}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.034596, 'direction_hit_rate': 0.4}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.034596, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3375, 'secondary_hit_rate': 0.6625, 'primary_vs_secondary_accuracy_spread': -0.325, 'primary_closer_than_secondary_rate': 0.2125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.03884, 'direction_hit_rate': 0.6625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.073194, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3375, 'primary_closer_than_secondary_rate': 0.2125, 'primary_mean_absolute_error': 0.073194, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.1625, 'secondary_hit_rate': 0.8375, 'primary_vs_secondary_accuracy_spread': -0.675, 'primary_closer_than_secondary_rate': 0.225, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.063382, 'direction_hit_rate': 0.8375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.118829, 'direction_hit_rate': 0.1625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.1625, 'primary_closer_than_secondary_rate': 0.225, 'primary_mean_absolute_error': 0.118829, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.018136`, avg `0.002494`, median `0.005657`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.023704`, avg `0.004526`, median `-0.001723`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.021324`, avg `0.007823`, median `0.002014`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.125`, primary_mae `0.105984`, avg `0.013168`, median `0.02133`
- 60d: sample `8`, primary_hit `0.125`, primary_closer `0.125`, primary_mae `0.218553`, avg `0.03834`, median `0.066094`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.020343`, avg `0.006532`, median `0.009743`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.023304`, avg `0.00932`, median `0.005766`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.028972`, avg `0.015266`, median `0.008016`
- 20d: sample `16`, primary_hit `0.375`, primary_closer `0.1875`, primary_mae `0.10685`, avg `0.004863`, median `0.013615`
- 60d: sample `16`, primary_hit `0.125`, primary_closer `0.125`, primary_mae `0.224952`, avg `0.035664`, median `0.066115`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.5`, primary_mae `0.03565`, avg `-0.006149`, median `-0.006687`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.038302`, avg `0.008259`, median `0.002672`
- 10d: sample `16`, primary_hit `0.3125`, primary_closer `0.1875`, primary_mae `0.06087`, avg `0.005612`, median `0.007258`
- 20d: sample `16`, primary_hit `0.6875`, primary_closer `0.25`, primary_mae `0.095035`, avg `-0.031184`, median `-0.03829`
- 60d: sample `16`, primary_hit `0.3125`, primary_closer `0.25`, primary_mae `0.177769`, avg `0.005422`, median `0.073373`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.024062`, avg `0.000893`, median `0.000483`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026275`, avg `0.005704`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.3625`, primary_mae `0.034596`, avg `0.010599`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3375`, primary_closer `0.2125`, primary_mae `0.073194`, avg `0.009153`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1625`, primary_closer `0.225`, primary_mae `0.118829`, avg `0.046553`, median `0.069763`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.024062`, avg `0.000893`, median `0.000483`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026275`, avg `0.005704`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.3625`, primary_mae `0.034596`, avg `0.010599`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3375`, primary_closer `0.2125`, primary_mae `0.073194`, avg `0.009153`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1625`, primary_closer `0.225`, primary_mae `0.118829`, avg `0.046553`, median `0.069763`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_conflicted
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5167`, primary_closer `0.35`, primary_mae `0.02608`, avg `-0.000533`, median `-0.00118`
- 5d: sample `60`, primary_hit `0.5167`, primary_closer `0.4`, primary_mae `0.027373`, avg `0.003453`, median `-0.003603`
- 10d: sample `60`, primary_hit `0.4167`, primary_closer `0.35`, primary_mae `0.035645`, avg `0.007169`, median `0.006118`
- 20d: sample `60`, primary_hit `0.35`, primary_closer `0.2333`, primary_mae `0.059754`, avg `0.007264`, median `0.0102`
- 60d: sample `60`, primary_hit `0.1667`, primary_closer `0.2667`, primary_mae `0.085635`, avg `0.048188`, median `0.072627`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.024062`, avg `0.000893`, median `0.000483`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026275`, avg `0.005704`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.3625`, primary_mae `0.034596`, avg `0.010599`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3375`, primary_closer `0.2125`, primary_mae `0.073194`, avg `0.009153`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1625`, primary_closer `0.225`, primary_mae `0.118829`, avg `0.046553`, median `0.069763`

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
