# Historical Replay Benchmark

Generated at: `2026-12-30T03:08:04.319291+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `PROMISING`
Overfit warning: `{'level': 'medium', 'reasons': ['high signal confirmation is mixed or not better in historical replay'], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

> Historical replay is only a research benchmark. It is not forward validation and does not confirm alpha.

## Core Questions

- primary_scenario_beats_secondary: `yes_historical_replay`
- moderate_or_strong_edge_beats_no_edge: `insufficient_comparison_samples`
- signal_confirmation_high_samples_more_accurate: `historical_replay_mixed_or_not_better_keep_confidence_capped`
- data_enhancement_improves_prediction_quality: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
- forward_validation_required: `yes_daily_forward_validation_remains_decisive`

## Primary vs Secondary Scenario

### 3d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.016541`
- secondary_mean_absolute_error: `0.016126`
- primary_error_advantage: `-0.000415`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.625`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.020948`
- secondary_mean_absolute_error: `0.023536`
- primary_error_advantage: `0.002588`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.031017`
- secondary_mean_absolute_error: `0.029263`
- primary_error_advantage: `-0.001754`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.375`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.6`
- primary_mean_absolute_error: `0.068237`
- secondary_mean_absolute_error: `0.074694`
- primary_error_advantage: `0.006457`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.625`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.525`
- primary_mean_absolute_error: `0.101053`
- secondary_mean_absolute_error: `0.095177`
- primary_error_advantage: `-0.005876`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.575`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.015507`, as_primary `0`, as_primary_hit `None`, avg `-0.002471`, median `0.000402`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.01841`, as_primary `0`, as_primary_hit `None`, avg `-0.005752`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.3`, path_mae `0.021292`, as_primary `0`, as_primary_hit `None`, avg `-0.008573`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.041017`, as_primary `0`, as_primary_hit `None`, avg `-0.006443`, median `-0.000995`
- 60d: sample `80`, direction_hit `0.5375`, path_mae `0.072852`, as_primary `0`, as_primary_hit `None`, avg `-0.007814`, median `0.005519`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.014718`, as_primary `40`, as_primary_hit `0.475`, avg `-0.002471`, median `0.000402`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.022654`, as_primary `40`, as_primary_hit `0.475`, avg `-0.005752`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.3`, path_mae `0.031368`, as_primary `40`, as_primary_hit `0.25`, avg `-0.008573`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.069373`, as_primary `40`, as_primary_hit `0.525`, avg `-0.006443`, median `-0.000995`
- 60d: sample `80`, direction_hit `0.5375`, path_mae `0.091806`, as_primary `40`, as_primary_hit `0.55`, avg `-0.007814`, median `0.005519`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.017949`, as_primary `40`, as_primary_hit `0.55`, avg `-0.002471`, median `0.000402`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.02183`, as_primary `40`, as_primary_hit `0.425`, avg `-0.005752`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.7`, path_mae `0.028913`, as_primary `40`, as_primary_hit `0.35`, avg `-0.008573`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.073558`, as_primary `40`, as_primary_hit `0.45`, avg `-0.006443`, median `-0.000995`
- 60d: sample `80`, direction_hit `0.4625`, path_mae `0.104424`, as_primary `40`, as_primary_hit `0.525`, avg `-0.007814`, median `0.005519`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.014456`, as_primary `0`, as_primary_hit `None`, avg `-0.002471`, median `0.000402`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.017189`, as_primary `0`, as_primary_hit `None`, avg `-0.005752`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.3`, path_mae `0.020117`, as_primary `0`, as_primary_hit `None`, avg `-0.008573`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.039441`, as_primary `0`, as_primary_hit `None`, avg `-0.006443`, median `-0.000995`
- 60d: sample `80`, direction_hit `0.5375`, path_mae `0.070213`, as_primary `0`, as_primary_hit `None`, avg `-0.007814`, median `0.005519`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.5375`, primary_mae `0.016541`, avg `-0.002471`, median `0.000402`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.020948`, avg `-0.005752`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.4375`, primary_mae `0.031017`, avg `-0.008573`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.6`, primary_mae `0.068237`, avg `-0.006443`, median `-0.000995`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.525`, primary_mae `0.101053`, avg `-0.007814`, median `0.005519`

## Predictor Performance

### bounce_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.475`, primary_closer `0.625`, primary_mae `0.014813`, avg `-0.005056`, median `-0.001524`
- 5d: sample `40`, primary_hit `0.475`, primary_closer `0.525`, primary_mae `0.014313`, avg `-0.006835`, median `-0.002483`
- 10d: sample `40`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.023745`, avg `-0.00785`, median `-0.013365`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.625`, primary_mae `0.050013`, avg `0.000402`, median `0.003942`
- 60d: sample `40`, primary_hit `0.55`, primary_closer `0.575`, primary_mae `0.083336`, avg `0.003406`, median `0.005352`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.25`, primary_mae `0.019264`, avg `-0.002171`, median `0.000726`
- 5d: sample `20`, primary_hit `0.65`, primary_closer `0.4`, primary_mae `0.027007`, avg `-0.007659`, median `-0.004222`
- 10d: sample `20`, primary_hit `0.85`, primary_closer `0.55`, primary_mae `0.02688`, avg `-0.024175`, median `-0.028388`
- 20d: sample `20`, primary_hit `0.75`, primary_closer `0.6`, primary_mae `0.073789`, avg `-0.042658`, median `-0.048843`
- 60d: sample `20`, primary_hit `0.7`, primary_closer `0.7`, primary_mae `0.087563`, avg `-0.051755`, median `-0.072213`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.65`, primary_mae `0.017274`, avg `0.002397`, median `0.003841`
- 5d: sample `20`, primary_hit `0.5`, primary_closer `0.7`, primary_mae `0.028158`, avg `-0.00168`, median `-0.000777`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.0497`, avg `0.005581`, median `0.006069`
- 20d: sample `20`, primary_hit `0.35`, primary_closer `0.55`, primary_mae `0.099131`, avg `0.016081`, median `0.013206`
- 60d: sample `20`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.149978`, avg `0.013687`, median `0.034003`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.014813, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.014313, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.023745, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.050013, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.083336, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.014456, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017949, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.014813, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017189, 'direction_hit_rate': 0.45}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.022654, 'direction_hit_rate': 0.45}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.014313, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020117, 'direction_hit_rate': 0.3}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.031368, 'direction_hit_rate': 0.3}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.023745, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.6, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.039441, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.073558, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.050013, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.525, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.070213, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.104424, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.083336, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.75`, primary_mae `0.01203`, avg `-0.007336`, median `-0.009708`
- 5d: sample `8`, primary_hit `0.25`, primary_closer `0.625`, primary_mae `0.009885`, avg `-0.01087`, median `-0.009012`
- 10d: sample `8`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.021132`, avg `-0.008041`, median `-0.013277`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.04956`, avg `0.011605`, median `0.017805`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.086868`, avg `0.021654`, median `0.033628`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.6875`, primary_mae `0.017284`, avg `-0.007188`, median `-0.009708`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.5625`, primary_mae `0.019981`, avg `-0.010942`, median `-0.009012`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.028319`, avg `-0.006076`, median `-0.013277`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.061035`, avg `0.0018`, median `0.007211`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.110276`, avg `-0.003467`, median `-0.009359`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.018195`, avg `-0.003948`, median `-0.000773`
- 5d: sample `16`, primary_hit `0.75`, primary_closer `0.5`, primary_mae `0.025151`, avg `-0.0107`, median `-0.008007`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.625`, primary_mae `0.026634`, avg `-0.025414`, median `-0.029007`
- 20d: sample `16`, primary_hit `0.6875`, primary_closer `0.625`, primary_mae `0.072616`, avg `-0.04491`, median `-0.048843`
- 60d: sample `16`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.086659`, avg `-0.051354`, median `-0.072213`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.5375`, primary_mae `0.016541`, avg `-0.002471`, median `0.000402`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.020948`, avg `-0.005752`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.4375`, primary_mae `0.031017`, avg `-0.008573`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.6`, primary_mae `0.068237`, avg `-0.006443`, median `-0.000995`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.525`, primary_mae `0.101053`, avg `-0.007814`, median `0.005519`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.5375`, primary_mae `0.016541`, avg `-0.002471`, median `0.000402`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.020948`, avg `-0.005752`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.4375`, primary_mae `0.031017`, avg `-0.008573`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.6`, primary_mae `0.068237`, avg `-0.006443`, median `-0.000995`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.525`, primary_mae `0.101053`, avg `-0.007814`, median `0.005519`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.475`, primary_closer `0.625`, primary_mae `0.014813`, avg `-0.005056`, median `-0.001524`
- 5d: sample `40`, primary_hit `0.475`, primary_closer `0.525`, primary_mae `0.014313`, avg `-0.006835`, median `-0.002483`
- 10d: sample `40`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.023745`, avg `-0.00785`, median `-0.013365`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.625`, primary_mae `0.050013`, avg `0.000402`, median `0.003942`
- 60d: sample `40`, primary_hit `0.55`, primary_closer `0.575`, primary_mae `0.083336`, avg `0.003406`, median `0.005352`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.018269`, avg `0.000113`, median `0.001423`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.55`, primary_mae `0.027582`, avg `-0.004669`, median `-0.003518`
- 10d: sample `40`, primary_hit `0.65`, primary_closer `0.5`, primary_mae `0.03829`, avg `-0.009297`, median `-0.013362`
- 20d: sample `40`, primary_hit `0.55`, primary_closer `0.575`, primary_mae `0.08646`, avg `-0.013289`, median `-0.00268`
- 60d: sample `40`, primary_hit `0.475`, primary_closer `0.475`, primary_mae `0.11877`, avg `-0.019034`, median `0.012278`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.5375`, primary_mae `0.016541`, avg `-0.002471`, median `0.000402`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.020948`, avg `-0.005752`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.4375`, primary_mae `0.031017`, avg `-0.008573`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.6`, primary_mae `0.068237`, avg `-0.006443`, median `-0.000995`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.525`, primary_mae `0.101053`, avg `-0.007814`, median `0.005519`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.5375`, primary_mae `0.016541`, avg `-0.002471`, median `0.000402`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.020948`, avg `-0.005752`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.4375`, primary_mae `0.031017`, avg `-0.008573`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.6`, primary_mae `0.068237`, avg `-0.006443`, median `-0.000995`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.525`, primary_mae `0.101053`, avg `-0.007814`, median `0.005519`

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
