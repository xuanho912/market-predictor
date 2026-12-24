# Historical Replay Benchmark

Generated at: `2026-12-24T03:01:46.512153+00:00`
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
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.017562`
- secondary_mean_absolute_error: `0.017177`
- primary_error_advantage: `-0.000385`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.025058`
- secondary_mean_absolute_error: `0.02041`
- primary_error_advantage: `-0.004648`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.325`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.036465`
- secondary_mean_absolute_error: `0.033741`
- primary_error_advantage: `-0.002724`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.5625`
- primary_mean_absolute_error: `0.07407`
- secondary_mean_absolute_error: `0.07826`
- primary_error_advantage: `0.00419`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.5875`
- secondary_hit_rate: `0.4125`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.5875`
- primary_mean_absolute_error: `0.091928`
- secondary_mean_absolute_error: `0.109323`
- primary_error_advantage: `0.017395`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.7`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.016755`, as_primary `0`, as_primary_hit `None`, avg `-0.002285`, median `-0.001483`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.019892`, as_primary `0`, as_primary_hit `None`, avg `-0.003949`, median `-0.003518`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.027172`, as_primary `0`, as_primary_hit `None`, avg `-0.003799`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.046927`, as_primary `0`, as_primary_hit `None`, avg `-0.003521`, median `0.006707`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.071694`, as_primary `0`, as_primary_hit `None`, avg `0.000758`, median `0.00409`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.01817`, as_primary `60`, as_primary_hit `0.5167`, avg `-0.002285`, median `-0.001483`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.023349`, as_primary `60`, as_primary_hit `0.5167`, avg `-0.003949`, median `-0.003518`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.037949`, as_primary `60`, as_primary_hit `0.35`, avg `-0.003799`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.072428`, as_primary `60`, as_primary_hit `0.5667`, avg `-0.003521`, median `0.006707`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.098316`, as_primary `60`, as_primary_hit `0.5667`, avg `0.000758`, median `0.00409`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.016569`, as_primary `20`, as_primary_hit `0.4`, avg `-0.002285`, median `-0.001483`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.022119`, as_primary `20`, as_primary_hit `0.3`, avg `-0.003949`, median `-0.003518`
- 10d: sample `80`, direction_hit `0.6625`, path_mae `0.032257`, as_primary `20`, as_primary_hit `0.3`, avg `-0.003799`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.079902`, as_primary `20`, as_primary_hit `0.4`, avg `-0.003521`, median `0.006707`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.102935`, as_primary `20`, as_primary_hit `0.35`, avg `0.000758`, median `0.00409`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.015601`, as_primary `0`, as_primary_hit `None`, avg `-0.002285`, median `-0.001483`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.018876`, as_primary `0`, as_primary_hit `None`, avg `-0.003949`, median `-0.003518`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.025376`, as_primary `0`, as_primary_hit `None`, avg `-0.003799`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.045581`, as_primary `0`, as_primary_hit `None`, avg `-0.003521`, median `0.006707`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.069289`, as_primary `0`, as_primary_hit `None`, avg `0.000758`, median `0.00409`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5167`, primary_closer `0.5`, primary_mae `0.018785`, avg `-0.001221`, median `0.000402`
- 5d: sample `60`, primary_hit `0.5167`, primary_closer `0.5167`, primary_mae `0.025205`, avg `-0.001529`, median `0.000589`
- 10d: sample `60`, primary_hit `0.35`, primary_closer `0.3667`, primary_mae `0.037462`, avg `-7.8e-05`, median `-0.010148`
- 20d: sample `60`, primary_hit `0.5667`, primary_closer `0.5667`, primary_mae `0.071001`, avg `0.00709`, median `0.012445`
- 60d: sample `60`, primary_hit `0.5667`, primary_closer `0.5667`, primary_mae `0.099714`, avg `0.010445`, median `0.015082`

### WEAK_EDGE
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.6`, primary_closer `0.7`, primary_mae `0.013893`, avg `-0.005479`, median `-0.003773`
- 5d: sample `20`, primary_hit `0.7`, primary_closer `0.3`, primary_mae `0.024616`, avg `-0.011207`, median `-0.013554`
- 10d: sample `20`, primary_hit `0.7`, primary_closer `0.6`, primary_mae `0.033475`, avg `-0.014964`, median `-0.02551`
- 20d: sample `20`, primary_hit `0.6`, primary_closer `0.55`, primary_mae `0.083276`, avg `-0.035355`, median `-0.045986`
- 60d: sample `20`, primary_hit `0.65`, primary_closer `0.65`, primary_mae `0.068571`, avg `-0.028302`, median `-0.050944`

## Predictor Performance

### bounce_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5167`, primary_closer `0.5`, primary_mae `0.018785`, avg `-0.001221`, median `0.000402`
- 5d: sample `60`, primary_hit `0.5167`, primary_closer `0.5167`, primary_mae `0.025205`, avg `-0.001529`, median `0.000589`
- 10d: sample `60`, primary_hit `0.35`, primary_closer `0.3667`, primary_mae `0.037462`, avg `-7.8e-05`, median `-0.010148`
- 20d: sample `60`, primary_hit `0.5667`, primary_closer `0.5667`, primary_mae `0.071001`, avg `0.00709`, median `0.012445`
- 60d: sample `60`, primary_hit `0.5667`, primary_closer `0.5667`, primary_mae `0.099714`, avg `0.010445`, median `0.015082`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.6`, primary_closer `0.7`, primary_mae `0.013893`, avg `-0.005479`, median `-0.003773`
- 5d: sample `20`, primary_hit `0.7`, primary_closer `0.3`, primary_mae `0.024616`, avg `-0.011207`, median `-0.013554`
- 10d: sample `20`, primary_hit `0.7`, primary_closer `0.6`, primary_mae `0.033475`, avg `-0.014964`, median `-0.02551`
- 20d: sample `20`, primary_hit `0.6`, primary_closer `0.55`, primary_mae `0.083276`, avg `-0.035355`, median `-0.045986`
- 60d: sample `20`, primary_hit `0.65`, primary_closer `0.65`, primary_mae `0.068571`, avg `-0.028302`, median `-0.050944`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

## Best Predictor By Horizon

- 3d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.7, 'primary_mean_absolute_error': 0.013893, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.024616, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.033475, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5667, 'primary_closer_than_secondary_rate': 0.5667, 'primary_mean_absolute_error': 0.071001, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.068571, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.015601, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01817, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.7, 'primary_mean_absolute_error': 0.013893, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018876, 'direction_hit_rate': 0.4625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023349, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.024616, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025376, 'direction_hit_rate': 0.3375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037949, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.033475, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.5625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.045581, 'direction_hit_rate': 0.525}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.079902, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5667, 'primary_closer_than_secondary_rate': 0.5667, 'primary_mean_absolute_error': 0.071001, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.5875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.069289, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.102935, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.068571, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.015913`, avg `-0.002589`, median `-0.003912`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.016148`, avg `0.002204`, median `-0.002011`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.032694`, avg `0.002367`, median `-0.016124`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.058397`, avg `0.008512`, median `0.017805`
- 60d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.117427`, avg `-0.008723`, median `-0.02547`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.016147`, avg `-0.005442`, median `-0.005501`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.6875`, primary_mae `0.018047`, avg `-0.003021`, median `-0.001055`
- 10d: sample `16`, primary_hit `0.3125`, primary_closer `0.375`, primary_mae `0.03062`, avg `-0.000424`, median `-0.009221`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.055245`, avg `0.009992`, median `0.02136`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.1111`, avg `0.00331`, median `0.003555`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.625`, primary_closer `0.6875`, primary_mae `0.013124`, avg `-0.006297`, median `-0.003773`
- 5d: sample `16`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.023467`, avg `-0.01353`, median `-0.016497`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.6875`, primary_mae `0.025772`, avg `-0.02355`, median `-0.027951`
- 20d: sample `16`, primary_hit `0.6875`, primary_closer `0.625`, primary_mae `0.071829`, avg `-0.047972`, median `-0.048843`
- 60d: sample `16`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.053364`, avg `-0.047519`, median `-0.06427`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5375`, primary_closer `0.55`, primary_mae `0.017562`, avg `-0.002285`, median `-0.001483`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.4625`, primary_mae `0.025058`, avg `-0.003949`, median `-0.003518`
- 10d: sample `80`, primary_hit `0.4375`, primary_closer `0.425`, primary_mae `0.036465`, avg `-0.003799`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.5625`, primary_mae `0.07407`, avg `-0.003521`, median `0.006707`
- 60d: sample `80`, primary_hit `0.5875`, primary_closer `0.5875`, primary_mae `0.091928`, avg `0.000758`, median `0.00409`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5375`, primary_closer `0.55`, primary_mae `0.017562`, avg `-0.002285`, median `-0.001483`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.4625`, primary_mae `0.025058`, avg `-0.003949`, median `-0.003518`
- 10d: sample `80`, primary_hit `0.4375`, primary_closer `0.425`, primary_mae `0.036465`, avg `-0.003799`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.5625`, primary_mae `0.07407`, avg `-0.003521`, median `0.006707`
- 60d: sample `80`, primary_hit `0.5875`, primary_closer `0.5875`, primary_mae `0.091928`, avg `0.000758`, median `0.00409`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.575`, primary_mae `0.015274`, avg `-0.003797`, median `-0.004694`
- 5d: sample `40`, primary_hit `0.5`, primary_closer `0.6`, primary_mae `0.015355`, avg `-0.003441`, median `-0.00069`
- 10d: sample `40`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.024068`, avg `-0.004582`, median `-0.010971`
- 20d: sample `40`, primary_hit `0.575`, primary_closer `0.625`, primary_mae `0.049452`, avg `0.001299`, median `0.012625`
- 60d: sample `40`, primary_hit `0.475`, primary_closer `0.475`, primary_mae `0.08524`, avg `-0.002625`, median `-0.004015`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.65`, primary_closer `0.35`, primary_mae `0.025808`, avg `0.003931`, median `0.005095`
- 5d: sample `20`, primary_hit `0.55`, primary_closer `0.35`, primary_mae `0.044905`, avg `0.002294`, median `0.008479`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.4`, primary_mae `0.064249`, avg `0.008932`, median `0.008279`
- 20d: sample `20`, primary_hit `0.55`, primary_closer `0.45`, primary_mae `0.1141`, avg `0.018672`, median `0.009796`
- 60d: sample `20`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.12866`, avg `0.036584`, median `0.055291`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5375`, primary_closer `0.55`, primary_mae `0.017562`, avg `-0.002285`, median `-0.001483`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.4625`, primary_mae `0.025058`, avg `-0.003949`, median `-0.003518`
- 10d: sample `80`, primary_hit `0.4375`, primary_closer `0.425`, primary_mae `0.036465`, avg `-0.003799`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.5625`, primary_mae `0.07407`, avg `-0.003521`, median `0.006707`
- 60d: sample `80`, primary_hit `0.5875`, primary_closer `0.5875`, primary_mae `0.091928`, avg `0.000758`, median `0.00409`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5375`, primary_closer `0.55`, primary_mae `0.017562`, avg `-0.002285`, median `-0.001483`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.4625`, primary_mae `0.025058`, avg `-0.003949`, median `-0.003518`
- 10d: sample `80`, primary_hit `0.4375`, primary_closer `0.425`, primary_mae `0.036465`, avg `-0.003799`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.5625`, primary_mae `0.07407`, avg `-0.003521`, median `0.006707`
- 60d: sample `80`, primary_hit `0.5875`, primary_closer `0.5875`, primary_mae `0.091928`, avg `0.000758`, median `0.00409`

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
