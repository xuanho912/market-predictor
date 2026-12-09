# Historical Replay Benchmark

Generated at: `2026-12-09T17:23:48.621809+00:00`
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
- primary_hit_rate: `0.6`
- secondary_hit_rate: `0.4`
- primary_vs_secondary_accuracy_spread: `0.2`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.021934`
- secondary_mean_absolute_error: `0.020819`
- primary_error_advantage: `-0.001115`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.45`
- primary_vs_secondary_accuracy_spread: `0.1`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.023548`
- secondary_mean_absolute_error: `0.022147`
- primary_error_advantage: `-0.001401`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.575`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.5625`
- primary_mean_absolute_error: `0.028666`
- secondary_mean_absolute_error: `0.027957`
- primary_error_advantage: `-0.000709`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.65`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.05809`
- secondary_mean_absolute_error: `0.040556`
- primary_error_advantage: `-0.017534`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.3375`
- secondary_hit_rate: `0.6625`
- primary_vs_secondary_accuracy_spread: `-0.325`
- primary_closer_than_secondary_rate: `0.3`
- primary_mean_absolute_error: `0.122229`
- secondary_mean_absolute_error: `0.087388`
- primary_error_advantage: `-0.034841`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.35`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4`, path_mae `0.019779`, as_primary `0`, as_primary_hit `None`, avg `-0.001881`, median `-0.005284`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.02136`, as_primary `0`, as_primary_hit `None`, avg `-0.003348`, median `-0.006905`
- 10d: sample `80`, direction_hit `0.4625`, path_mae `0.029121`, as_primary `0`, as_primary_hit `None`, avg `0.001301`, median `-0.004368`
- 20d: sample `80`, direction_hit `0.55`, path_mae `0.035261`, as_primary `0`, as_primary_hit `None`, avg `0.005182`, median `0.007715`
- 60d: sample `80`, direction_hit `0.6625`, path_mae `0.08305`, as_primary `0`, as_primary_hit `None`, avg `0.032098`, median `0.073304`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4`, path_mae `0.023729`, as_primary `0`, as_primary_hit `None`, avg `-0.001881`, median `-0.005284`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.023303`, as_primary `0`, as_primary_hit `None`, avg `-0.003348`, median `-0.006905`
- 10d: sample `80`, direction_hit `0.4625`, path_mae `0.033995`, as_primary `0`, as_primary_hit `None`, avg `0.001301`, median `-0.004368`
- 20d: sample `80`, direction_hit `0.55`, path_mae `0.058484`, as_primary `0`, as_primary_hit `None`, avg `0.005182`, median `0.007715`
- 60d: sample `80`, direction_hit `0.6625`, path_mae `0.087442`, as_primary `0`, as_primary_hit `None`, avg `0.032098`, median `0.073304`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6`, path_mae `0.021934`, as_primary `80`, as_primary_hit `0.4`, avg `-0.001881`, median `-0.005284`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.023548`, as_primary `80`, as_primary_hit `0.45`, avg `-0.003348`, median `-0.006905`
- 10d: sample `80`, direction_hit `0.5375`, path_mae `0.028666`, as_primary `80`, as_primary_hit `0.4625`, avg `0.001301`, median `-0.004368`
- 20d: sample `80`, direction_hit `0.45`, path_mae `0.05809`, as_primary `80`, as_primary_hit `0.55`, avg `0.005182`, median `0.007715`
- 60d: sample `80`, direction_hit `0.3375`, path_mae `0.122229`, as_primary `80`, as_primary_hit `0.6625`, avg `0.032098`, median `0.073304`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4`, path_mae `0.018661`, as_primary `0`, as_primary_hit `None`, avg `-0.001881`, median `-0.005284`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.020453`, as_primary `0`, as_primary_hit `None`, avg `-0.003348`, median `-0.006905`
- 10d: sample `80`, direction_hit `0.4625`, path_mae `0.026766`, as_primary `0`, as_primary_hit `None`, avg `0.001301`, median `-0.004368`
- 20d: sample `80`, direction_hit `0.55`, path_mae `0.033607`, as_primary `0`, as_primary_hit `None`, avg `0.005182`, median `0.007715`
- 60d: sample `80`, direction_hit `0.6625`, path_mae `0.080502`, as_primary `0`, as_primary_hit `None`, avg `0.032098`, median `0.073304`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.021934`, avg `-0.001881`, median `-0.005284`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.4875`, primary_mae `0.023548`, avg `-0.003348`, median `-0.006905`
- 10d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.028666`, avg `0.001301`, median `-0.004368`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.05809`, avg `0.005182`, median `0.007715`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.3`, primary_mae `0.122229`, avg `0.032098`, median `0.073304`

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
- 3d: sample `20`, primary_hit `0.35`, primary_closer `0.6`, primary_mae `0.025368`, avg `0.010303`, median `0.019052`
- 5d: sample `20`, primary_hit `0.25`, primary_closer `0.45`, primary_mae `0.029017`, avg `0.017344`, median `0.018135`
- 10d: sample `20`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.037201`, avg `0.006379`, median `0.010051`
- 20d: sample `20`, primary_hit `0.8`, primary_closer `0.25`, primary_mae `0.081508`, avg `-0.033521`, median `-0.03149`
- 60d: sample `20`, primary_hit `0.5`, primary_closer `0.3`, primary_mae `0.147255`, avg `-0.009559`, median `-0.00221`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.6833`, primary_closer `0.4667`, primary_mae `0.020789`, avg `-0.005942`, median `-0.008477`
- 5d: sample `60`, primary_hit `0.65`, primary_closer `0.5`, primary_mae `0.021724`, avg `-0.010245`, median `-0.01301`
- 10d: sample `60`, primary_hit `0.5833`, primary_closer `0.6167`, primary_mae `0.025821`, avg `-0.000392`, median `-0.005557`
- 20d: sample `60`, primary_hit `0.3333`, primary_closer `0.3833`, primary_mae `0.050283`, avg `0.018083`, median `0.023483`
- 60d: sample `60`, primary_hit `0.2833`, primary_closer `0.3`, primary_mae `0.113886`, avg `0.045984`, median `0.074224`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.6833, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.020789, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.021724, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5833, 'primary_closer_than_secondary_rate': 0.6167, 'primary_mean_absolute_error': 0.025821, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.3333, 'primary_closer_than_secondary_rate': 0.3833, 'primary_mean_absolute_error': 0.050283, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.2833, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.113886, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.4, 'primary_vs_secondary_accuracy_spread': 0.2, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018661, 'direction_hit_rate': 0.4}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023729, 'direction_hit_rate': 0.4}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.6833, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.020789, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_vs_secondary_accuracy_spread': 0.1, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020453, 'direction_hit_rate': 0.45}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023548, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.021724, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.5625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026766, 'direction_hit_rate': 0.4625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.033995, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5833, 'primary_closer_than_secondary_rate': 0.6167, 'primary_mean_absolute_error': 0.025821, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.033607, 'direction_hit_rate': 0.55}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.058484, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.3333, 'primary_closer_than_secondary_rate': 0.3833, 'primary_mean_absolute_error': 0.050283, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3375, 'secondary_hit_rate': 0.6625, 'primary_vs_secondary_accuracy_spread': -0.325, 'primary_closer_than_secondary_rate': 0.3, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.080502, 'direction_hit_rate': 0.6625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.122229, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.2833, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.113886, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.875`, primary_closer `0.875`, primary_mae `0.007391`, avg `-0.012024`, median `-0.012982`
- 5d: sample `8`, primary_hit `0.875`, primary_closer `0.875`, primary_mae `0.009489`, avg `-0.014966`, median `-0.014824`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.023664`, avg `-0.007836`, median `-0.003647`
- 20d: sample `8`, primary_hit `0.375`, primary_closer `0.625`, primary_mae `0.026474`, avg `0.010395`, median `0.008994`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.046316`, avg `0.005447`, median `-0.022243`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.75`, primary_closer `0.6875`, primary_mae `0.012123`, avg `-0.007169`, median `-0.00943`
- 5d: sample `16`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.011938`, avg `-0.011796`, median `-0.014824`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.022777`, avg `-0.002815`, median `-0.003647`
- 20d: sample `16`, primary_hit `0.1875`, primary_closer `0.375`, primary_mae `0.034644`, avg `0.02079`, median `0.029605`
- 60d: sample `16`, primary_hit `0.3125`, primary_closer `0.3125`, primary_mae `0.071226`, avg `0.044914`, median `0.075967`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.625`, primary_mae `0.027526`, avg `0.009352`, median `0.021289`
- 5d: sample `16`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.029356`, avg `0.018434`, median `0.025071`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.039052`, avg `0.011941`, median `0.013378`
- 20d: sample `16`, primary_hit `0.75`, primary_closer `0.25`, primary_mae `0.086619`, avg `-0.030214`, median `-0.030739`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.144284`, avg `-0.017408`, median `-0.010227`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.021934`, avg `-0.001881`, median `-0.005284`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.4875`, primary_mae `0.023548`, avg `-0.003348`, median `-0.006905`
- 10d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.028666`, avg `0.001301`, median `-0.004368`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.05809`, avg `0.005182`, median `0.007715`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.3`, primary_mae `0.122229`, avg `0.032098`, median `0.073304`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.021934`, avg `-0.001881`, median `-0.005284`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.4875`, primary_mae `0.023548`, avg `-0.003348`, median `-0.006905`
- 10d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.028666`, avg `0.001301`, median `-0.004368`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.05809`, avg `0.005182`, median `0.007715`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.3`, primary_mae `0.122229`, avg `0.032098`, median `0.073304`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.725`, primary_closer `0.55`, primary_mae `0.015905`, avg `-0.008086`, median `-0.009197`
- 5d: sample `40`, primary_hit `0.7`, primary_closer `0.575`, primary_mae `0.015731`, avg `-0.011733`, median `-0.013984`
- 10d: sample `40`, primary_hit `0.525`, primary_closer `0.65`, primary_mae `0.022383`, avg `8.2e-05`, median `-0.001481`
- 20d: sample `40`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.038801`, avg `0.016468`, median `0.019872`
- 60d: sample `40`, primary_hit `0.325`, primary_closer `0.35`, primary_mae `0.074904`, avg `0.042321`, median `0.068287`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.35`, primary_closer `0.6`, primary_mae `0.025368`, avg `0.010303`, median `0.019052`
- 5d: sample `20`, primary_hit `0.25`, primary_closer `0.45`, primary_mae `0.029017`, avg `0.017344`, median `0.018135`
- 10d: sample `20`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.037201`, avg `0.006379`, median `0.010051`
- 20d: sample `20`, primary_hit `0.8`, primary_closer `0.25`, primary_mae `0.081508`, avg `-0.033521`, median `-0.03149`
- 60d: sample `20`, primary_hit `0.5`, primary_closer `0.3`, primary_mae `0.147255`, avg `-0.009559`, median `-0.00221`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.021934`, avg `-0.001881`, median `-0.005284`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.4875`, primary_mae `0.023548`, avg `-0.003348`, median `-0.006905`
- 10d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.028666`, avg `0.001301`, median `-0.004368`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.05809`, avg `0.005182`, median `0.007715`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.3`, primary_mae `0.122229`, avg `0.032098`, median `0.073304`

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
