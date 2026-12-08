# Historical Replay Benchmark

Generated at: `2026-12-08T14:56:09.265992+00:00`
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
- primary_hit_rate: `0.6375`
- secondary_hit_rate: `0.3625`
- primary_vs_secondary_accuracy_spread: `0.275`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.019182`
- secondary_mean_absolute_error: `0.018378`
- primary_error_advantage: `-0.000804`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.023827`
- secondary_mean_absolute_error: `0.021192`
- primary_error_advantage: `-0.002635`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.031322`
- secondary_mean_absolute_error: `0.030161`
- primary_error_advantage: `-0.001161`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.075794`
- secondary_mean_absolute_error: `0.05174`
- primary_error_advantage: `-0.024054`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.3625`
- secondary_hit_rate: `0.6375`
- primary_vs_secondary_accuracy_spread: `-0.275`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.114147`
- secondary_mean_absolute_error: `0.080057`
- primary_error_advantage: `-0.03409`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3625`, path_mae `0.018563`, as_primary `0`, as_primary_hit `None`, avg `-0.005917`, median `-0.007079`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.020963`, as_primary `0`, as_primary_hit `None`, avg `-0.004439`, median `-0.00516`
- 10d: sample `80`, direction_hit `0.4875`, path_mae `0.031297`, as_primary `0`, as_primary_hit `None`, avg `0.002138`, median `-0.002237`
- 20d: sample `80`, direction_hit `0.575`, path_mae `0.0455`, as_primary `0`, as_primary_hit `None`, avg `0.01407`, median `0.02662`
- 60d: sample `80`, direction_hit `0.6375`, path_mae `0.077369`, as_primary `0`, as_primary_hit `None`, avg `0.036337`, median `0.059055`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3625`, path_mae `0.019865`, as_primary `0`, as_primary_hit `None`, avg `-0.005917`, median `-0.007079`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.022848`, as_primary `0`, as_primary_hit `None`, avg `-0.004439`, median `-0.00516`
- 10d: sample `80`, direction_hit `0.4875`, path_mae `0.039947`, as_primary `0`, as_primary_hit `None`, avg `0.002138`, median `-0.002237`
- 20d: sample `80`, direction_hit `0.575`, path_mae `0.070792`, as_primary `0`, as_primary_hit `None`, avg `0.01407`, median `0.02662`
- 60d: sample `80`, direction_hit `0.6375`, path_mae `0.100251`, as_primary `0`, as_primary_hit `None`, avg `0.036337`, median `0.059055`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6375`, path_mae `0.019182`, as_primary `80`, as_primary_hit `0.3625`, avg `-0.005917`, median `-0.007079`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.023827`, as_primary `80`, as_primary_hit `0.475`, avg `-0.004439`, median `-0.00516`
- 10d: sample `80`, direction_hit `0.5125`, path_mae `0.031322`, as_primary `80`, as_primary_hit `0.4875`, avg `0.002138`, median `-0.002237`
- 20d: sample `80`, direction_hit `0.425`, path_mae `0.075794`, as_primary `80`, as_primary_hit `0.575`, avg `0.01407`, median `0.02662`
- 60d: sample `80`, direction_hit `0.3625`, path_mae `0.114147`, as_primary `80`, as_primary_hit `0.6375`, avg `0.036337`, median `0.059055`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3625`, path_mae `0.017931`, as_primary `0`, as_primary_hit `None`, avg `-0.005917`, median `-0.007079`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.020767`, as_primary `0`, as_primary_hit `None`, avg `-0.004439`, median `-0.00516`
- 10d: sample `80`, direction_hit `0.4875`, path_mae `0.028804`, as_primary `0`, as_primary_hit `None`, avg `0.002138`, median `-0.002237`
- 20d: sample `80`, direction_hit `0.575`, path_mae `0.045796`, as_primary `0`, as_primary_hit `None`, avg `0.01407`, median `0.02662`
- 60d: sample `80`, direction_hit `0.6375`, path_mae `0.076797`, as_primary `0`, as_primary_hit `None`, avg `0.036337`, median `0.059055`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.4625`, primary_mae `0.019182`, avg `-0.005917`, median `-0.007079`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.425`, primary_mae `0.023827`, avg `-0.004439`, median `-0.00516`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4625`, primary_mae `0.031322`, avg `0.002138`, median `-0.002237`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.35`, primary_mae `0.075794`, avg `0.01407`, median `0.02662`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.35`, primary_mae `0.114147`, avg `0.036337`, median `0.059055`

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
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.4625`, primary_mae `0.019182`, avg `-0.005917`, median `-0.007079`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.425`, primary_mae `0.023827`, avg `-0.004439`, median `-0.00516`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4625`, primary_mae `0.031322`, avg `0.002138`, median `-0.002237`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.35`, primary_mae `0.075794`, avg `0.01407`, median `0.02662`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.35`, primary_mae `0.114147`, avg `0.036337`, median `0.059055`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6375, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.019182, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.023827, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.031322, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.075794, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3625, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.114147, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6375, 'secondary_hit_rate': 0.3625, 'primary_vs_secondary_accuracy_spread': 0.275, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017931, 'direction_hit_rate': 0.3625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019865, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6375, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.019182, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020767, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023827, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.023827, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028804, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.039947, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.031322, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.0455, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.075794, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.075794, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_vs_secondary_accuracy_spread': -0.275, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.076797, 'direction_hit_rate': 0.6375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.114147, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3625, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.114147, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.011085`, avg `-0.007401`, median `-0.008405`
- 5d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.01316`, avg `-0.012336`, median `-0.019187`
- 10d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.014788`, avg `-0.013411`, median `-0.014893`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.041094`, avg `0.021413`, median `0.030823`
- 60d: sample `8`, primary_hit `0.125`, primary_closer `0.25`, primary_mae `0.085474`, avg `0.048252`, median `0.058769`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.625`, primary_closer `0.5625`, primary_mae `0.011672`, avg `-0.005813`, median `-0.006535`
- 5d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.015782`, avg `-0.008226`, median `-0.014573`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.017722`, avg `-0.004336`, median `-0.003368`
- 20d: sample `16`, primary_hit `0.25`, primary_closer `0.3125`, primary_mae `0.044366`, avg `0.023583`, median `0.028999`
- 60d: sample `16`, primary_hit `0.1875`, primary_closer `0.25`, primary_mae `0.084297`, avg `0.045903`, median `0.056479`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.6875`, primary_closer `0.5625`, primary_mae `0.026179`, avg `-0.009618`, median `-0.019841`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.03091`, avg `-0.002334`, median `-0.008877`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.3125`, primary_mae `0.042486`, avg `0.016348`, median `0.015305`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.3125`, primary_mae `0.104865`, avg `-0.008042`, median `-0.030739`
- 60d: sample `16`, primary_hit `0.625`, primary_closer `0.375`, primary_mae `0.141251`, avg `0.008127`, median `-0.034736`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.4625`, primary_mae `0.019182`, avg `-0.005917`, median `-0.007079`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.425`, primary_mae `0.023827`, avg `-0.004439`, median `-0.00516`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4625`, primary_mae `0.031322`, avg `0.002138`, median `-0.002237`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.35`, primary_mae `0.075794`, avg `0.01407`, median `0.02662`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.35`, primary_mae `0.114147`, avg `0.036337`, median `0.059055`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.4625`, primary_mae `0.019182`, avg `-0.005917`, median `-0.007079`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.425`, primary_mae `0.023827`, avg `-0.004439`, median `-0.00516`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4625`, primary_mae `0.031322`, avg `0.002138`, median `-0.002237`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.35`, primary_mae `0.075794`, avg `0.01407`, median `0.02662`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.35`, primary_mae `0.114147`, avg `0.036337`, median `0.059055`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.6`, primary_closer `0.45`, primary_mae `0.015827`, avg `-0.004294`, median `-0.004129`
- 5d: sample `40`, primary_hit `0.55`, primary_closer `0.475`, primary_mae `0.018698`, avg `-0.006735`, median `-0.008522`
- 10d: sample `40`, primary_hit `0.525`, primary_closer `0.525`, primary_mae `0.021228`, avg `-0.00194`, median `-0.003145`
- 20d: sample `40`, primary_hit `0.35`, primary_closer `0.4`, primary_mae `0.051751`, avg `0.023669`, median `0.030823`
- 60d: sample `40`, primary_hit `0.3`, primary_closer `0.375`, primary_mae `0.091897`, avg `0.047972`, median `0.061393`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.675`, primary_closer `0.475`, primary_mae `0.022537`, avg `-0.00754`, median `-0.009631`
- 5d: sample `40`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.028956`, avg `-0.002144`, median `-0.00093`
- 10d: sample `40`, primary_hit `0.5`, primary_closer `0.4`, primary_mae `0.041415`, avg `0.006215`, median `-0.001647`
- 20d: sample `40`, primary_hit `0.5`, primary_closer `0.3`, primary_mae `0.099836`, avg `0.00447`, median `0.008769`
- 60d: sample `40`, primary_hit `0.425`, primary_closer `0.325`, primary_mae `0.136396`, avg `0.024701`, median `0.055693`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.4625`, primary_mae `0.019182`, avg `-0.005917`, median `-0.007079`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.425`, primary_mae `0.023827`, avg `-0.004439`, median `-0.00516`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4625`, primary_mae `0.031322`, avg `0.002138`, median `-0.002237`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.35`, primary_mae `0.075794`, avg `0.01407`, median `0.02662`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.35`, primary_mae `0.114147`, avg `0.036337`, median `0.059055`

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
