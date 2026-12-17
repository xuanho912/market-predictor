# Historical Replay Benchmark

Generated at: `2026-12-17T03:13:53.896113+00:00`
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
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.024381`
- secondary_mean_absolute_error: `0.019812`
- primary_error_advantage: `-0.004569`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.026277`
- secondary_mean_absolute_error: `0.02406`
- primary_error_advantage: `-0.002217`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `-0.2`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.034884`
- secondary_mean_absolute_error: `0.026285`
- primary_error_advantage: `-0.008599`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.35`
- secondary_hit_rate: `0.65`
- primary_vs_secondary_accuracy_spread: `-0.3`
- primary_closer_than_secondary_rate: `0.225`
- primary_mean_absolute_error: `0.071889`
- secondary_mean_absolute_error: `0.038129`
- primary_error_advantage: `-0.03376`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.175`
- secondary_hit_rate: `0.825`
- primary_vs_secondary_accuracy_spread: `-0.65`
- primary_closer_than_secondary_rate: `0.2375`
- primary_mean_absolute_error: `0.115956`
- secondary_mean_absolute_error: `0.062462`
- primary_error_advantage: `-0.053494`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.020512`, as_primary `0`, as_primary_hit `None`, avg `0.000879`, median `0.001905`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.025866`, as_primary `0`, as_primary_hit `None`, avg `0.005929`, median `0.003226`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.028166`, as_primary `0`, as_primary_hit `None`, avg `0.010765`, median `0.006589`
- 20d: sample `80`, direction_hit `0.65`, path_mae `0.039203`, as_primary `0`, as_primary_hit `None`, avg `0.007848`, median `0.016362`
- 60d: sample `80`, direction_hit `0.825`, path_mae `0.067103`, as_primary `0`, as_primary_hit `None`, avg `0.04368`, median `0.06888`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.023666`, as_primary `0`, as_primary_hit `None`, avg `0.000879`, median `0.001905`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.03048`, as_primary `0`, as_primary_hit `None`, avg `0.005929`, median `0.003226`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.03187`, as_primary `0`, as_primary_hit `None`, avg `0.010765`, median `0.006589`
- 20d: sample `80`, direction_hit `0.65`, path_mae `0.06325`, as_primary `0`, as_primary_hit `None`, avg `0.007848`, median `0.016362`
- 60d: sample `80`, direction_hit `0.825`, path_mae `0.066829`, as_primary `0`, as_primary_hit `None`, avg `0.04368`, median `0.06888`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.024381`, as_primary `80`, as_primary_hit `0.5125`, avg `0.000879`, median `0.001905`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.026277`, as_primary `80`, as_primary_hit `0.5375`, avg `0.005929`, median `0.003226`
- 10d: sample `80`, direction_hit `0.4`, path_mae `0.034884`, as_primary `80`, as_primary_hit `0.6`, avg `0.010765`, median `0.006589`
- 20d: sample `80`, direction_hit `0.35`, path_mae `0.071889`, as_primary `80`, as_primary_hit `0.65`, avg `0.007848`, median `0.016362`
- 60d: sample `80`, direction_hit `0.175`, path_mae `0.115956`, as_primary `80`, as_primary_hit `0.825`, avg `0.04368`, median `0.06888`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.019812`, as_primary `0`, as_primary_hit `None`, avg `0.000879`, median `0.001905`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.02406`, as_primary `0`, as_primary_hit `None`, avg `0.005929`, median `0.003226`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.026285`, as_primary `0`, as_primary_hit `None`, avg `0.010765`, median `0.006589`
- 20d: sample `80`, direction_hit `0.65`, path_mae `0.038129`, as_primary `0`, as_primary_hit `None`, avg `0.007848`, median `0.016362`
- 60d: sample `80`, direction_hit `0.825`, path_mae `0.062462`, as_primary `0`, as_primary_hit `None`, avg `0.04368`, median `0.06888`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.3625`, primary_mae `0.024381`, avg `0.000879`, median `0.001905`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026277`, avg `0.005929`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.375`, primary_mae `0.034884`, avg `0.010765`, median `0.006589`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.225`, primary_mae `0.071889`, avg `0.007848`, median `0.016362`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.2375`, primary_mae `0.115956`, avg `0.04368`, median `0.06888`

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
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.3625`, primary_mae `0.024381`, avg `0.000879`, median `0.001905`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026277`, avg `0.005929`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.375`, primary_mae `0.034884`, avg `0.010765`, median `0.006589`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.225`, primary_mae `0.071889`, avg `0.007848`, median `0.016362`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.2375`, primary_mae `0.115956`, avg `0.04368`, median `0.06888`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.024381, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.026277, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.034884, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.225, 'primary_mean_absolute_error': 0.071889, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.175, 'primary_closer_than_secondary_rate': 0.2375, 'primary_mean_absolute_error': 0.115956, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019812, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024381, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.024381, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02406, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.03048, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.026277, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': -0.2, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026285, 'direction_hit_rate': 0.6}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.034884, 'direction_hit_rate': 0.4}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.034884, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.65, 'primary_vs_secondary_accuracy_spread': -0.3, 'primary_closer_than_secondary_rate': 0.225, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.038129, 'direction_hit_rate': 0.65}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.071889, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.225, 'primary_mean_absolute_error': 0.071889, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.175, 'secondary_hit_rate': 0.825, 'primary_vs_secondary_accuracy_spread': -0.65, 'primary_closer_than_secondary_rate': 0.2375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.062462, 'direction_hit_rate': 0.825}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.115956, 'direction_hit_rate': 0.175}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.175, 'primary_closer_than_secondary_rate': 0.2375, 'primary_mean_absolute_error': 0.115956, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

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
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.018354`, avg `0.004469`, median `0.001677`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.021725`, avg `0.007742`, median `0.005766`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.028193`, avg `0.014486`, median `0.008016`
- 20d: sample `16`, primary_hit `0.375`, primary_closer `0.1875`, primary_mae `0.108167`, avg `0.00618`, median `0.013615`
- 60d: sample `16`, primary_hit `0.125`, primary_closer `0.125`, primary_mae `0.218943`, avg `0.029655`, median `0.066115`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.5`, primary_mae `0.03565`, avg `-0.006149`, median `-0.006687`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.038302`, avg `0.008259`, median `0.002672`
- 10d: sample `16`, primary_hit `0.3125`, primary_closer `0.25`, primary_mae `0.06087`, avg `0.005612`, median `0.007258`
- 20d: sample `16`, primary_hit `0.6875`, primary_closer `0.25`, primary_mae `0.095035`, avg `-0.031184`, median `-0.03829`
- 60d: sample `16`, primary_hit `0.3125`, primary_closer `0.1875`, primary_mae `0.177769`, avg `0.005422`, median `0.073373`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.3625`, primary_mae `0.024381`, avg `0.000879`, median `0.001905`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026277`, avg `0.005929`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.375`, primary_mae `0.034884`, avg `0.010765`, median `0.006589`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.225`, primary_mae `0.071889`, avg `0.007848`, median `0.016362`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.2375`, primary_mae `0.115956`, avg `0.04368`, median `0.06888`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.3625`, primary_mae `0.024381`, avg `0.000879`, median `0.001905`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026277`, avg `0.005929`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.375`, primary_mae `0.034884`, avg `0.010765`, median `0.006589`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.225`, primary_mae `0.071889`, avg `0.007848`, median `0.016362`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.2375`, primary_mae `0.115956`, avg `0.04368`, median `0.06888`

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
- 3d: sample `60`, primary_hit `0.5`, primary_closer `0.3333`, primary_mae `0.026504`, avg `-0.000552`, median `0.000665`
- 5d: sample `60`, primary_hit `0.5167`, primary_closer `0.4`, primary_mae `0.027375`, avg `0.003752`, median `-0.003603`
- 10d: sample `60`, primary_hit `0.4167`, primary_closer `0.3667`, primary_mae `0.036028`, avg `0.007391`, median `0.006118`
- 20d: sample `60`, primary_hit `0.3667`, primary_closer `0.25`, primary_mae `0.058014`, avg `0.005524`, median `0.008837`
- 60d: sample `60`, primary_hit `0.1833`, primary_closer `0.2833`, primary_mae `0.081805`, avg `0.044358`, median `0.071258`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.3625`, primary_mae `0.024381`, avg `0.000879`, median `0.001905`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026277`, avg `0.005929`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.375`, primary_mae `0.034884`, avg `0.010765`, median `0.006589`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.225`, primary_mae `0.071889`, avg `0.007848`, median `0.016362`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.2375`, primary_mae `0.115956`, avg `0.04368`, median `0.06888`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.3625`, primary_mae `0.024381`, avg `0.000879`, median `0.001905`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.4`, primary_mae `0.026277`, avg `0.005929`, median `0.003226`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.375`, primary_mae `0.034884`, avg `0.010765`, median `0.006589`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.225`, primary_mae `0.071889`, avg `0.007848`, median `0.016362`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.2375`, primary_mae `0.115956`, avg `0.04368`, median `0.06888`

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
