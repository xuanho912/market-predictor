# Historical Replay Benchmark

Generated at: `2026-12-24T00:34:41.163672+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `WEAK`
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
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.575`
- primary_mean_absolute_error: `0.017375`
- secondary_mean_absolute_error: `0.019638`
- primary_error_advantage: `0.002263`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.575`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.45`
- primary_vs_secondary_accuracy_spread: `0.1`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.023211`
- secondary_mean_absolute_error: `0.026362`
- primary_error_advantage: `0.003151`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `-0.2`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.042292`
- secondary_mean_absolute_error: `0.042241`
- primary_error_advantage: `-5.1e-05`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.5875`
- primary_mean_absolute_error: `0.072384`
- secondary_mean_absolute_error: `0.082321`
- primary_error_advantage: `0.009937`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.575`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.098568`
- secondary_mean_absolute_error: `0.091593`
- primary_error_advantage: `-0.006975`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.475`, path_mae `0.017281`, as_primary `0`, as_primary_hit `None`, avg `-0.003252`, median `-0.002137`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.020527`, as_primary `0`, as_primary_hit `None`, avg `-0.004052`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.029973`, as_primary `0`, as_primary_hit `None`, avg `-0.006996`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.049415`, as_primary `0`, as_primary_hit `None`, avg `-0.005676`, median `0.003942`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.070027`, as_primary `0`, as_primary_hit `None`, avg `-8.4e-05`, median `0.00409`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.475`, path_mae `0.018856`, as_primary `40`, as_primary_hit `0.45`, avg `-0.003252`, median `-0.002137`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.025424`, as_primary `40`, as_primary_hit `0.525`, avg `-0.004052`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.043651`, as_primary `40`, as_primary_hit `0.25`, avg `-0.006996`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.075472`, as_primary `40`, as_primary_hit `0.55`, avg `-0.005676`, median `0.003942`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.099253`, as_primary `40`, as_primary_hit `0.45`, avg `-8.4e-05`, median `0.00409`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.525`, path_mae `0.018157`, as_primary `40`, as_primary_hit `0.5`, avg `-0.003252`, median `-0.002137`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.024149`, as_primary `40`, as_primary_hit `0.425`, avg `-0.004052`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.65`, path_mae `0.040882`, as_primary `40`, as_primary_hit `0.45`, avg `-0.006996`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.079232`, as_primary `40`, as_primary_hit `0.475`, avg `-0.005676`, median `0.003942`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.090908`, as_primary `40`, as_primary_hit `0.575`, avg `-8.4e-05`, median `0.00409`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.475`, path_mae `0.016572`, as_primary `0`, as_primary_hit `None`, avg `-0.003252`, median `-0.002137`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.019963`, as_primary `0`, as_primary_hit `None`, avg `-0.004052`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.028492`, as_primary `0`, as_primary_hit `None`, avg `-0.006996`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.046316`, as_primary `0`, as_primary_hit `None`, avg `-0.005676`, median `0.003942`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.066543`, as_primary `0`, as_primary_hit `None`, avg `-8.4e-05`, median `0.00409`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.475`, primary_closer `0.575`, primary_mae `0.017375`, avg `-0.003252`, median `-0.002137`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.023211`, avg `-0.004052`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.4375`, primary_mae `0.042292`, avg `-0.006996`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5875`, primary_mae `0.072384`, avg `-0.005676`, median `0.003942`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.4875`, primary_mae `0.098568`, avg `-8.4e-05`, median `0.00409`

## Predictor Performance

### bounce_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.575`, primary_mae `0.01541`, avg `-0.00366`, median `-0.004694`
- 5d: sample `40`, primary_hit `0.525`, primary_closer `0.625`, primary_mae `0.015278`, avg `-0.002609`, median `0.000589`
- 10d: sample `40`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.024136`, avg `-0.004514`, median `-0.010971`
- 20d: sample `40`, primary_hit `0.55`, primary_closer `0.6`, primary_mae `0.050491`, avg `0.00026`, median `0.009356`
- 60d: sample `40`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.088717`, avg `-0.006115`, median `-0.005253`

### downside_continuation_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.01934`, avg `-0.002844`, median `-0.00019`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.475`, primary_mae `0.031143`, avg `-0.005495`, median `-0.007794`
- 10d: sample `40`, primary_hit `0.55`, primary_closer `0.525`, primary_mae `0.060449`, avg `-0.009478`, median `-0.004147`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.575`, primary_mae `0.094276`, avg `-0.011611`, median `-0.001519`
- 60d: sample `40`, primary_hit `0.425`, primary_closer `0.525`, primary_mae `0.108419`, avg `0.005946`, median `0.026711`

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

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.01541, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.015278, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.024136, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.050491, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.088717, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.575, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.016572, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018856, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.01541, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_vs_secondary_accuracy_spread': 0.1, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019963, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025424, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.015278, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': -0.2, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028492, 'direction_hit_rate': 0.35}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.043651, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.024136, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.5875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046316, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.079232, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.050491, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.066543, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.099253, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.088717, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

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
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5625`, primary_mae `0.015514`, avg `-0.002513`, median `-3.1e-05`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.75`, primary_mae `0.017764`, avg `0.00024`, median `0.00171`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.4375`, primary_mae `0.028346`, avg `0.003227`, median `-0.006514`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.05787`, avg `0.007368`, median `0.016513`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.126508`, avg `-0.012098`, median `-0.012556`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.375`, primary_mae `0.014648`, avg `-0.004725`, median `-0.002535`
- 5d: sample `16`, primary_hit `0.6875`, primary_closer `0.375`, primary_mae `0.026299`, avg `-0.007501`, median `-0.009091`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.5625`, primary_mae `0.038033`, avg `-0.01087`, median `-0.025073`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.4375`, primary_mae `0.09386`, avg `-0.025941`, median `-0.013134`
- 60d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.067731`, avg `-0.01393`, median `-0.038822`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.475`, primary_closer `0.575`, primary_mae `0.017375`, avg `-0.003252`, median `-0.002137`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.023211`, avg `-0.004052`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.4375`, primary_mae `0.042292`, avg `-0.006996`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5875`, primary_mae `0.072384`, avg `-0.005676`, median `0.003942`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.4875`, primary_mae `0.098568`, avg `-8.4e-05`, median `0.00409`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.475`, primary_closer `0.575`, primary_mae `0.017375`, avg `-0.003252`, median `-0.002137`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.023211`, avg `-0.004052`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.4375`, primary_mae `0.042292`, avg `-0.006996`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5875`, primary_mae `0.072384`, avg `-0.005676`, median `0.003942`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.4875`, primary_mae `0.098568`, avg `-8.4e-05`, median `0.00409`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.575`, primary_mae `0.01541`, avg `-0.00366`, median `-0.004694`
- 5d: sample `40`, primary_hit `0.525`, primary_closer `0.625`, primary_mae `0.015278`, avg `-0.002609`, median `0.000589`
- 10d: sample `40`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.024136`, avg `-0.004514`, median `-0.010971`
- 20d: sample `40`, primary_hit `0.55`, primary_closer `0.6`, primary_mae `0.050491`, avg `0.00026`, median `0.009356`
- 60d: sample `40`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.088717`, avg `-0.006115`, median `-0.005253`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.4`, primary_closer `0.7`, primary_mae `0.023144`, avg `0.000266`, median `0.003539`
- 5d: sample `20`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.036332`, avg `-0.000291`, median `0.006343`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.080057`, avg `-2e-05`, median `0.007278`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.65`, primary_mae `0.102631`, avg `0.009488`, median `0.003103`
- 60d: sample `20`, primary_hit `0.25`, primary_closer `0.45`, primary_mae `0.145006`, avg `0.031764`, median `0.055291`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.475`, primary_closer `0.575`, primary_mae `0.017375`, avg `-0.003252`, median `-0.002137`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.023211`, avg `-0.004052`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.4375`, primary_mae `0.042292`, avg `-0.006996`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5875`, primary_mae `0.072384`, avg `-0.005676`, median `0.003942`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.4875`, primary_mae `0.098568`, avg `-8.4e-05`, median `0.00409`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.475`, primary_closer `0.575`, primary_mae `0.017375`, avg `-0.003252`, median `-0.002137`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.023211`, avg `-0.004052`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.4375`, primary_mae `0.042292`, avg `-0.006996`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5875`, primary_mae `0.072384`, avg `-0.005676`, median `0.003942`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.4875`, primary_mae `0.098568`, avg `-8.4e-05`, median `0.00409`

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
