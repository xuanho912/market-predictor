# Historical Replay Benchmark

Generated at: `2026-12-24T01:58:37.265586+00:00`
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
- primary_hit_rate: `0.7625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `0.225`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.018251`
- secondary_mean_absolute_error: `0.018592`
- primary_error_advantage: `0.000341`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.6625`
- secondary_hit_rate: `0.5875`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.027421`
- secondary_mean_absolute_error: `0.023349`
- primary_error_advantage: `-0.004072`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.7375`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `0.2`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.042528`
- secondary_mean_absolute_error: `0.044564`
- primary_error_advantage: `0.002036`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.825`
- secondary_hit_rate: `0.625`
- primary_vs_secondary_accuracy_spread: `0.2`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.056919`
- secondary_mean_absolute_error: `0.047023`
- primary_error_advantage: `-0.009896`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.4`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.85`
- secondary_hit_rate: `0.625`
- primary_vs_secondary_accuracy_spread: `0.225`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.062184`
- secondary_mean_absolute_error: `0.059582`
- primary_error_advantage: `-0.002602`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7625`, path_mae `0.015081`, as_primary `0`, as_primary_hit `None`, avg `0.009047`, median `0.012244`
- 5d: sample `80`, direction_hit `0.6625`, path_mae `0.021312`, as_primary `0`, as_primary_hit `None`, avg `0.010947`, median `0.011283`
- 10d: sample `80`, direction_hit `0.7375`, path_mae `0.032441`, as_primary `0`, as_primary_hit `None`, avg `0.016936`, median `0.015518`
- 20d: sample `80`, direction_hit `0.825`, path_mae `0.041042`, as_primary `0`, as_primary_hit `None`, avg `0.041238`, median `0.038653`
- 60d: sample `80`, direction_hit `0.85`, path_mae `0.050017`, as_primary `0`, as_primary_hit `None`, avg `0.082395`, median `0.096822`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7625`, path_mae `0.018251`, as_primary `80`, as_primary_hit `0.7625`, avg `0.009047`, median `0.012244`
- 5d: sample `80`, direction_hit `0.6625`, path_mae `0.027421`, as_primary `80`, as_primary_hit `0.6625`, avg `0.010947`, median `0.011283`
- 10d: sample `80`, direction_hit `0.7375`, path_mae `0.042528`, as_primary `80`, as_primary_hit `0.7375`, avg `0.016936`, median `0.015518`
- 20d: sample `80`, direction_hit `0.825`, path_mae `0.056919`, as_primary `80`, as_primary_hit `0.825`, avg `0.041238`, median `0.038653`
- 60d: sample `80`, direction_hit `0.85`, path_mae `0.062184`, as_primary `80`, as_primary_hit `0.85`, avg `0.082395`, median `0.096822`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.2375`, path_mae `0.018408`, as_primary `0`, as_primary_hit `None`, avg `0.009047`, median `0.012244`
- 5d: sample `80`, direction_hit `0.3375`, path_mae `0.023618`, as_primary `0`, as_primary_hit `None`, avg `0.010947`, median `0.011283`
- 10d: sample `80`, direction_hit `0.2625`, path_mae `0.045002`, as_primary `0`, as_primary_hit `None`, avg `0.016936`, median `0.015518`
- 20d: sample `80`, direction_hit `0.175`, path_mae `0.053468`, as_primary `0`, as_primary_hit `None`, avg `0.041238`, median `0.038653`
- 60d: sample `80`, direction_hit `0.15`, path_mae `0.059344`, as_primary `0`, as_primary_hit `None`, avg `0.082395`, median `0.096822`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7625`, path_mae `0.014292`, as_primary `0`, as_primary_hit `None`, avg `0.009047`, median `0.012244`
- 5d: sample `80`, direction_hit `0.6625`, path_mae `0.019259`, as_primary `0`, as_primary_hit `None`, avg `0.010947`, median `0.011283`
- 10d: sample `80`, direction_hit `0.7375`, path_mae `0.030632`, as_primary `0`, as_primary_hit `None`, avg `0.016936`, median `0.015518`
- 20d: sample `80`, direction_hit `0.825`, path_mae `0.036551`, as_primary `0`, as_primary_hit `None`, avg `0.041238`, median `0.038653`
- 60d: sample `80`, direction_hit `0.85`, path_mae `0.050365`, as_primary `0`, as_primary_hit `None`, avg `0.082395`, median `0.096822`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.725`, primary_closer `0.525`, primary_mae `0.023023`, avg `0.008663`, median `0.011127`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.475`, primary_mae `0.035388`, avg `0.009454`, median `0.009`
- 10d: sample `40`, primary_hit `0.7`, primary_closer `0.5`, primary_mae `0.056937`, avg `0.018467`, median `0.020836`
- 20d: sample `40`, primary_hit `0.7`, primary_closer `0.4`, primary_mae `0.084037`, avg `0.038456`, median `0.040479`
- 60d: sample `40`, primary_hit `0.725`, primary_closer `0.525`, primary_mae `0.098401`, avg `0.073334`, median `0.113581`

### STRONG_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.8`, primary_closer `0.425`, primary_mae `0.01348`, avg `0.00943`, median `0.012314`
- 5d: sample `40`, primary_hit `0.75`, primary_closer `0.425`, primary_mae `0.019455`, avg `0.01244`, median `0.012522`
- 10d: sample `40`, primary_hit `0.775`, primary_closer `0.375`, primary_mae `0.028118`, avg `0.015405`, median `0.012642`
- 20d: sample `40`, primary_hit `0.95`, primary_closer `0.3`, primary_mae `0.029801`, avg `0.044021`, median `0.038653`
- 60d: sample `40`, primary_hit `0.975`, primary_closer `0.4`, primary_mae `0.025968`, avg `0.091456`, median `0.093218`

## Predictor Performance

### bounce_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.8`, primary_closer `0.425`, primary_mae `0.01348`, avg `0.00943`, median `0.012314`
- 5d: sample `40`, primary_hit `0.75`, primary_closer `0.425`, primary_mae `0.019455`, avg `0.01244`, median `0.012522`
- 10d: sample `40`, primary_hit `0.775`, primary_closer `0.375`, primary_mae `0.028118`, avg `0.015405`, median `0.012642`
- 20d: sample `40`, primary_hit `0.95`, primary_closer `0.3`, primary_mae `0.029801`, avg `0.044021`, median `0.038653`
- 60d: sample `40`, primary_hit `0.975`, primary_closer `0.4`, primary_mae `0.025968`, avg `0.091456`, median `0.093218`

### downside_continuation_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### trend_reversal_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.725`, primary_closer `0.525`, primary_mae `0.023023`, avg `0.008663`, median `0.011127`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.475`, primary_mae `0.035388`, avg `0.009454`, median `0.009`
- 10d: sample `40`, primary_hit `0.7`, primary_closer `0.5`, primary_mae `0.056937`, avg `0.018467`, median `0.020836`
- 20d: sample `40`, primary_hit `0.7`, primary_closer `0.4`, primary_mae `0.084037`, avg `0.038456`, median `0.040479`
- 60d: sample `40`, primary_hit `0.725`, primary_closer `0.525`, primary_mae `0.098401`, avg `0.073334`, median `0.113581`

### risk_expansion_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.01348, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.019455, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.775, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.028118, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.95, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.029801, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.975, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.025968, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.7625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': 0.225, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.014292, 'direction_hit_rate': 0.7625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018408, 'direction_hit_rate': 0.2375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.01348, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.5875, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019259, 'direction_hit_rate': 0.6625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027421, 'direction_hit_rate': 0.6625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.019455, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.7375, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': 0.2, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030632, 'direction_hit_rate': 0.7375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.045002, 'direction_hit_rate': 0.2625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.775, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.028118, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.825, 'secondary_hit_rate': 0.625, 'primary_vs_secondary_accuracy_spread': 0.2, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.036551, 'direction_hit_rate': 0.825}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.056919, 'direction_hit_rate': 0.825}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.95, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.029801, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.85, 'secondary_hit_rate': 0.625, 'primary_vs_secondary_accuracy_spread': 0.225, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.050017, 'direction_hit_rate': 0.85}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.062184, 'direction_hit_rate': 0.85}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.975, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.025968, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.875`, primary_closer `0.625`, primary_mae `0.013416`, avg `0.015109`, median `0.021989`
- 5d: sample `8`, primary_hit `0.875`, primary_closer `0.5`, primary_mae `0.021329`, avg `0.021191`, median `0.026166`
- 10d: sample `8`, primary_hit `0.875`, primary_closer `0.5`, primary_mae `0.034649`, avg `0.027561`, median `0.033393`
- 20d: sample `8`, primary_hit `1.0`, primary_closer `0.5`, primary_mae `0.026051`, avg `0.061801`, median `0.069475`
- 60d: sample `8`, primary_hit `1.0`, primary_closer `0.125`, primary_mae `0.020108`, avg `0.097673`, median `0.096338`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.8125`, primary_closer `0.4375`, primary_mae `0.0141`, avg `0.013191`, median `0.016447`
- 5d: sample `16`, primary_hit `0.8125`, primary_closer `0.3125`, primary_mae `0.025348`, avg `0.016733`, median `0.020961`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.3125`, primary_mae `0.039263`, avg `0.020722`, median `0.013533`
- 20d: sample `16`, primary_hit `0.9375`, primary_closer `0.375`, primary_mae `0.032562`, avg `0.054989`, median `0.060676`
- 60d: sample `16`, primary_hit `1.0`, primary_closer `0.5`, primary_mae `0.016808`, avg `0.108069`, median `0.105591`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.8125`, primary_closer `0.4375`, primary_mae `0.0141`, avg `0.013191`, median `0.016447`
- 5d: sample `16`, primary_hit `0.8125`, primary_closer `0.3125`, primary_mae `0.025348`, avg `0.016733`, median `0.020961`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.3125`, primary_mae `0.039263`, avg `0.020722`, median `0.013533`
- 20d: sample `16`, primary_hit `0.9375`, primary_closer `0.375`, primary_mae `0.032562`, avg `0.054989`, median `0.060676`
- 60d: sample `16`, primary_hit `1.0`, primary_closer `0.5`, primary_mae `0.016808`, avg `0.108069`, median `0.105591`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.7625`, primary_closer `0.475`, primary_mae `0.018251`, avg `0.009047`, median `0.012244`
- 5d: sample `80`, primary_hit `0.6625`, primary_closer `0.45`, primary_mae `0.027421`, avg `0.010947`, median `0.011283`
- 10d: sample `80`, primary_hit `0.7375`, primary_closer `0.4375`, primary_mae `0.042528`, avg `0.016936`, median `0.015518`
- 20d: sample `80`, primary_hit `0.825`, primary_closer `0.35`, primary_mae `0.056919`, avg `0.041238`, median `0.038653`
- 60d: sample `80`, primary_hit `0.85`, primary_closer `0.4625`, primary_mae `0.062184`, avg `0.082395`, median `0.096822`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.7625`, primary_closer `0.475`, primary_mae `0.018251`, avg `0.009047`, median `0.012244`
- 5d: sample `80`, primary_hit `0.6625`, primary_closer `0.45`, primary_mae `0.027421`, avg `0.010947`, median `0.011283`
- 10d: sample `80`, primary_hit `0.7375`, primary_closer `0.4375`, primary_mae `0.042528`, avg `0.016936`, median `0.015518`
- 20d: sample `80`, primary_hit `0.825`, primary_closer `0.35`, primary_mae `0.056919`, avg `0.041238`, median `0.038653`
- 60d: sample `80`, primary_hit `0.85`, primary_closer `0.4625`, primary_mae `0.062184`, avg `0.082395`, median `0.096822`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.8`, primary_closer `0.425`, primary_mae `0.01348`, avg `0.00943`, median `0.012314`
- 5d: sample `40`, primary_hit `0.75`, primary_closer `0.425`, primary_mae `0.019455`, avg `0.01244`, median `0.012522`
- 10d: sample `40`, primary_hit `0.775`, primary_closer `0.375`, primary_mae `0.028118`, avg `0.015405`, median `0.012642`
- 20d: sample `40`, primary_hit `0.95`, primary_closer `0.3`, primary_mae `0.029801`, avg `0.044021`, median `0.038653`
- 60d: sample `40`, primary_hit `0.975`, primary_closer `0.4`, primary_mae `0.025968`, avg `0.091456`, median `0.093218`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.9`, primary_closer `0.7`, primary_mae `0.018831`, avg `0.017747`, median `0.021694`
- 5d: sample `20`, primary_hit `0.75`, primary_closer `0.6`, primary_mae `0.031765`, avg `0.022211`, median `0.023346`
- 10d: sample `20`, primary_hit `0.85`, primary_closer `0.55`, primary_mae `0.051576`, avg `0.034162`, median `0.036191`
- 20d: sample `20`, primary_hit `0.9`, primary_closer `0.45`, primary_mae `0.081909`, avg `0.069931`, median `0.055075`
- 60d: sample `20`, primary_hit `0.85`, primary_closer `0.5`, primary_mae `0.08016`, avg `0.114281`, median `0.134085`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.7625`, primary_closer `0.475`, primary_mae `0.018251`, avg `0.009047`, median `0.012244`
- 5d: sample `80`, primary_hit `0.6625`, primary_closer `0.45`, primary_mae `0.027421`, avg `0.010947`, median `0.011283`
- 10d: sample `80`, primary_hit `0.7375`, primary_closer `0.4375`, primary_mae `0.042528`, avg `0.016936`, median `0.015518`
- 20d: sample `80`, primary_hit `0.825`, primary_closer `0.35`, primary_mae `0.056919`, avg `0.041238`, median `0.038653`
- 60d: sample `80`, primary_hit `0.85`, primary_closer `0.4625`, primary_mae `0.062184`, avg `0.082395`, median `0.096822`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.7625`, primary_closer `0.475`, primary_mae `0.018251`, avg `0.009047`, median `0.012244`
- 5d: sample `80`, primary_hit `0.6625`, primary_closer `0.45`, primary_mae `0.027421`, avg `0.010947`, median `0.011283`
- 10d: sample `80`, primary_hit `0.7375`, primary_closer `0.4375`, primary_mae `0.042528`, avg `0.016936`, median `0.015518`
- 20d: sample `80`, primary_hit `0.825`, primary_closer `0.35`, primary_mae `0.056919`, avg `0.041238`, median `0.038653`
- 60d: sample `80`, primary_hit `0.85`, primary_closer `0.4625`, primary_mae `0.062184`, avg `0.082395`, median `0.096822`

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
