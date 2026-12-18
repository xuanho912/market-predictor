# Historical Replay Benchmark

Generated at: `2026-12-18T02:20:54.300558+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `FAIL`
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
- primary_hit_rate: `0.4125`
- secondary_hit_rate: `0.5875`
- primary_vs_secondary_accuracy_spread: `-0.175`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.01942`
- secondary_mean_absolute_error: `0.019228`
- primary_error_advantage: `-0.000192`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5`
- secondary_hit_rate: `0.5`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.024068`
- secondary_mean_absolute_error: `0.023647`
- primary_error_advantage: `-0.000421`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.65`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.0621`
- secondary_mean_absolute_error: `0.047915`
- primary_error_advantage: `-0.014185`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.35`
- secondary_hit_rate: `0.65`
- primary_vs_secondary_accuracy_spread: `-0.3`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.087423`
- secondary_mean_absolute_error: `0.063944`
- primary_error_advantage: `-0.023479`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.45`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.075`
- secondary_hit_rate: `0.925`
- primary_vs_secondary_accuracy_spread: `-0.85`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.057065`
- secondary_mean_absolute_error: `0.04865`
- primary_error_advantage: `-0.008415`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.4`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.017856`, as_primary `0`, as_primary_hit `None`, avg `0.005048`, median `0.00739`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.021614`, as_primary `0`, as_primary_hit `None`, avg `0.003617`, median `-0.001624`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.03906`, as_primary `0`, as_primary_hit `None`, avg `0.000194`, median `-0.003821`
- 20d: sample `80`, direction_hit `0.65`, path_mae `0.049135`, as_primary `0`, as_primary_hit `None`, avg `0.020384`, median `0.028583`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.044343`, as_primary `0`, as_primary_hit `None`, avg `0.090944`, median `0.091296`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.019108`, as_primary `0`, as_primary_hit `None`, avg `0.005048`, median `0.00739`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.024293`, as_primary `0`, as_primary_hit `None`, avg `0.003617`, median `-0.001624`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.049579`, as_primary `0`, as_primary_hit `None`, avg `0.000194`, median `-0.003821`
- 20d: sample `80`, direction_hit `0.65`, path_mae `0.071171`, as_primary `0`, as_primary_hit `None`, avg `0.020384`, median `0.028583`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.053601`, as_primary `0`, as_primary_hit `None`, avg `0.090944`, median `0.091296`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.01942`, as_primary `80`, as_primary_hit `0.5875`, avg `0.005048`, median `0.00739`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.024068`, as_primary `80`, as_primary_hit `0.5`, avg `0.003617`, median `-0.001624`
- 10d: sample `80`, direction_hit `0.525`, path_mae `0.0621`, as_primary `80`, as_primary_hit `0.475`, avg `0.000194`, median `-0.003821`
- 20d: sample `80`, direction_hit `0.35`, path_mae `0.087423`, as_primary `80`, as_primary_hit `0.65`, avg `0.020384`, median `0.028583`
- 60d: sample `80`, direction_hit `0.075`, path_mae `0.057065`, as_primary `80`, as_primary_hit `0.925`, avg `0.090944`, median `0.091296`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.017225`, as_primary `0`, as_primary_hit `None`, avg `0.005048`, median `0.00739`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.020744`, as_primary `0`, as_primary_hit `None`, avg `0.003617`, median `-0.001624`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.037187`, as_primary `0`, as_primary_hit `None`, avg `0.000194`, median `-0.003821`
- 20d: sample `80`, direction_hit `0.65`, path_mae `0.049745`, as_primary `0`, as_primary_hit `None`, avg `0.020384`, median `0.028583`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.043744`, as_primary `0`, as_primary_hit `None`, avg `0.090944`, median `0.091296`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.5`, primary_mae `0.01942`, avg `0.005048`, median `0.00739`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.55`, primary_mae `0.024068`, avg `0.003617`, median `-0.001624`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.45`, primary_mae `0.0621`, avg `0.000194`, median `-0.003821`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.375`, primary_mae `0.087423`, avg `0.020384`, median `0.028583`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.425`, primary_mae `0.057065`, avg `0.090944`, median `0.091296`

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
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.5`, primary_mae `0.01942`, avg `0.005048`, median `0.00739`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.55`, primary_mae `0.024068`, avg `0.003617`, median `-0.001624`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.45`, primary_mae `0.0621`, avg `0.000194`, median `-0.003821`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.375`, primary_mae `0.087423`, avg `0.020384`, median `0.028583`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.425`, primary_mae `0.057065`, avg `0.090944`, median `0.091296`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4125, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.01942, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.024068, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.0621, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.087423, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.075, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.057065, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.5875, 'primary_vs_secondary_accuracy_spread': -0.175, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017225, 'direction_hit_rate': 0.5875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01942, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4125, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.01942, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020744, 'direction_hit_rate': 0.5}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024293, 'direction_hit_rate': 0.5}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.024068, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037187, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.0621, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.0621, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.65, 'primary_vs_secondary_accuracy_spread': -0.3, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.049135, 'direction_hit_rate': 0.65}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.087423, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.087423, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.075, 'secondary_hit_rate': 0.925, 'primary_vs_secondary_accuracy_spread': -0.85, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.043744, 'direction_hit_rate': 0.925}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.057065, 'direction_hit_rate': 0.075}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.075, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.057065, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.021134`, avg `0.005093`, median `-0.003227`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.024803`, avg `-0.000966`, median `-0.007467`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.077209`, avg `0.007294`, median `0.014444`
- 20d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.089972`, avg `0.018983`, median `0.033169`
- 60d: sample `8`, primary_hit `0.125`, primary_closer `0.375`, primary_mae `0.084257`, avg `0.076947`, median `0.10941`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.021743`, avg `-0.000938`, median `-0.003227`
- 5d: sample `16`, primary_hit `0.625`, primary_closer `0.5625`, primary_mae `0.022048`, avg `-0.004005`, median `-0.01267`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.071858`, avg `0.001943`, median `-0.00147`
- 20d: sample `16`, primary_hit `0.375`, primary_closer `0.4375`, primary_mae `0.082741`, avg `0.011753`, median `0.016201`
- 60d: sample `16`, primary_hit `0.125`, primary_closer `0.375`, primary_mae `0.087706`, avg `0.078022`, median `0.10941`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.018848`, avg `0.002151`, median `0.003438`
- 5d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.022233`, avg `-0.003993`, median `-0.017734`
- 10d: sample `16`, primary_hit `0.6875`, primary_closer `0.5625`, primary_mae `0.042895`, avg `-0.008281`, median `-0.010983`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.089`, avg `7.5e-05`, median `0.024009`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.625`, primary_mae `0.044153`, avg `0.079272`, median `0.075261`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.5`, primary_mae `0.01942`, avg `0.005048`, median `0.00739`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.55`, primary_mae `0.024068`, avg `0.003617`, median `-0.001624`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.45`, primary_mae `0.0621`, avg `0.000194`, median `-0.003821`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.375`, primary_mae `0.087423`, avg `0.020384`, median `0.028583`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.425`, primary_mae `0.057065`, avg `0.090944`, median `0.091296`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.5`, primary_mae `0.01942`, avg `0.005048`, median `0.00739`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.55`, primary_mae `0.024068`, avg `0.003617`, median `-0.001624`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.45`, primary_mae `0.0621`, avg `0.000194`, median `-0.003821`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.375`, primary_mae `0.087423`, avg `0.020384`, median `0.028583`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.425`, primary_mae `0.057065`, avg `0.090944`, median `0.091296`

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
- 3d: sample `60`, primary_hit `0.4`, primary_closer `0.5167`, primary_mae `0.018615`, avg `0.006949`, median `0.007796`
- 5d: sample `60`, primary_hit `0.4667`, primary_closer `0.55`, primary_mae `0.024511`, avg `0.006192`, median `0.002518`
- 10d: sample `60`, primary_hit `0.5167`, primary_closer `0.45`, primary_mae `0.058738`, avg `0.003815`, median `-0.002501`
- 20d: sample `60`, primary_hit `0.3333`, primary_closer `0.35`, primary_mae `0.089225`, avg `0.025014`, median `0.033001`
- 60d: sample `60`, primary_hit `0.0667`, primary_closer `0.4333`, primary_mae `0.049015`, avg `0.095749`, median `0.091296`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.5`, primary_mae `0.01942`, avg `0.005048`, median `0.00739`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.55`, primary_mae `0.024068`, avg `0.003617`, median `-0.001624`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.45`, primary_mae `0.0621`, avg `0.000194`, median `-0.003821`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.375`, primary_mae `0.087423`, avg `0.020384`, median `0.028583`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.425`, primary_mae `0.057065`, avg `0.090944`, median `0.091296`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.5`, primary_mae `0.01942`, avg `0.005048`, median `0.00739`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.55`, primary_mae `0.024068`, avg `0.003617`, median `-0.001624`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.45`, primary_mae `0.0621`, avg `0.000194`, median `-0.003821`
- 20d: sample `80`, primary_hit `0.35`, primary_closer `0.375`, primary_mae `0.087423`, avg `0.020384`, median `0.028583`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.425`, primary_mae `0.057065`, avg `0.090944`, median `0.091296`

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
