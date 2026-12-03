# Historical Replay Benchmark

Generated at: `2026-12-03T15:06:28.719780+00:00`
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
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.020017`
- secondary_mean_absolute_error: `0.01897`
- primary_error_advantage: `-0.001047`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.6`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.025853`
- secondary_mean_absolute_error: `0.022932`
- primary_error_advantage: `-0.002921`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.675`
- secondary_hit_rate: `0.325`
- primary_vs_secondary_accuracy_spread: `0.35`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.03783`
- secondary_mean_absolute_error: `0.036062`
- primary_error_advantage: `-0.001768`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.06431`
- secondary_mean_absolute_error: `0.065982`
- primary_error_advantage: `0.001672`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.09777`
- secondary_mean_absolute_error: `0.117465`
- primary_error_advantage: `0.019695`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.575`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.018373`, as_primary `0`, as_primary_hit `None`, avg `0.000339`, median `-0.005753`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.021351`, as_primary `0`, as_primary_hit `None`, avg `-0.0021`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.325`, path_mae `0.032202`, as_primary `0`, as_primary_hit `None`, avg `-0.003814`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.052557`, as_primary `0`, as_primary_hit `None`, avg `0.011577`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.55`, path_mae `0.095869`, as_primary `0`, as_primary_hit `None`, avg `0.014918`, median `0.005467`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.018867`, as_primary `0`, as_primary_hit `None`, avg `0.000339`, median `-0.005753`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.024531`, as_primary `0`, as_primary_hit `None`, avg `-0.0021`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.325`, path_mae `0.041212`, as_primary `0`, as_primary_hit `None`, avg `-0.003814`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.076076`, as_primary `0`, as_primary_hit `None`, avg `0.011577`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.55`, path_mae `0.128711`, as_primary `0`, as_primary_hit `None`, avg `0.014918`, median `0.005467`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.020017`, as_primary `80`, as_primary_hit `0.425`, avg `0.000339`, median `-0.005753`
- 5d: sample `80`, direction_hit `0.5625`, path_mae `0.025853`, as_primary `80`, as_primary_hit `0.4375`, avg `-0.0021`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.675`, path_mae `0.03783`, as_primary `80`, as_primary_hit `0.325`, avg `-0.003814`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.06431`, as_primary `80`, as_primary_hit `0.475`, avg `0.011577`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.45`, path_mae `0.09777`, as_primary `80`, as_primary_hit `0.55`, avg `0.014918`, median `0.005467`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.018305`, as_primary `0`, as_primary_hit `None`, avg `0.000339`, median `-0.005753`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.021155`, as_primary `0`, as_primary_hit `None`, avg `-0.0021`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.325`, path_mae `0.030769`, as_primary `0`, as_primary_hit `None`, avg `-0.003814`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.048726`, as_primary `0`, as_primary_hit `None`, avg `0.011577`, median `-0.001739`
- 60d: sample `80`, direction_hit `0.55`, path_mae `0.087845`, as_primary `0`, as_primary_hit `None`, avg `0.014918`, median `0.005467`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.020017`, avg `0.000339`, median `-0.005753`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.45`, primary_mae `0.025853`, avg `-0.0021`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.425`, primary_mae `0.03783`, avg `-0.003814`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.525`, primary_closer `0.5`, primary_mae `0.06431`, avg `0.011577`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.55`, primary_mae `0.09777`, avg `0.014918`, median `0.005467`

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
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.020017`, avg `0.000339`, median `-0.005753`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.45`, primary_mae `0.025853`, avg `-0.0021`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.425`, primary_mae `0.03783`, avg `-0.003814`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.525`, primary_closer `0.5`, primary_mae `0.06431`, avg `0.011577`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.55`, primary_mae `0.09777`, avg `0.014918`, median `0.005467`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.020017, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5625, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.025853, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.675, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.03783, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.06431, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.09777, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018305, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020017, 'direction_hit_rate': 0.575}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.020017, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021155, 'direction_hit_rate': 0.4375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025853, 'direction_hit_rate': 0.5625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5625, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.025853, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.675, 'secondary_hit_rate': 0.325, 'primary_vs_secondary_accuracy_spread': 0.35, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030769, 'direction_hit_rate': 0.325}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.041212, 'direction_hit_rate': 0.325}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.675, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.03783, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048726, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.076076, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.06431, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.087845, 'direction_hit_rate': 0.55}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.128711, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.09777, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.75`, primary_mae `0.012857`, avg `-0.006067`, median `-0.007445`
- 5d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.016107`, avg `-0.00661`, median `-0.005203`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.025101`, avg `-0.007838`, median `-0.013146`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.75`, primary_mae `0.041843`, avg `-0.005936`, median `-0.017542`
- 60d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.078965`, avg `-0.06052`, median `-0.081862`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.022434`, avg `0.008839`, median `0.006826`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.029016`, avg `0.008291`, median `0.002039`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.5625`, primary_mae `0.045747`, avg `0.013169`, median `0.001114`
- 20d: sample `16`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.075322`, avg `0.028593`, median `0.022373`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5625`, primary_mae `0.126533`, avg `0.012137`, median `-0.004874`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.3125`, primary_closer `0.375`, primary_mae `0.026038`, avg `0.013425`, median `0.025164`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.3125`, primary_mae `0.04198`, avg `0.017147`, median `0.028092`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.054903`, avg `0.020883`, median `0.009188`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.073152`, avg `0.036398`, median `0.003791`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.143168`, avg `0.030285`, median `0.004007`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.020017`, avg `0.000339`, median `-0.005753`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.45`, primary_mae `0.025853`, avg `-0.0021`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.425`, primary_mae `0.03783`, avg `-0.003814`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.525`, primary_closer `0.5`, primary_mae `0.06431`, avg `0.011577`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.55`, primary_mae `0.09777`, avg `0.014918`, median `0.005467`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.020017`, avg `0.000339`, median `-0.005753`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.45`, primary_mae `0.025853`, avg `-0.0021`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.425`, primary_mae `0.03783`, avg `-0.003814`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.525`, primary_closer `0.5`, primary_mae `0.06431`, avg `0.011577`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.55`, primary_mae `0.09777`, avg `0.014918`, median `0.005467`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.65`, primary_closer `0.5333`, primary_mae `0.018029`, avg `-0.003763`, median `-0.007858`
- 5d: sample `60`, primary_hit `0.65`, primary_closer `0.5`, primary_mae `0.019756`, avg `-0.008146`, median `-0.014456`
- 10d: sample `60`, primary_hit `0.75`, primary_closer `0.4167`, primary_mae `0.032321`, avg `-0.012387`, median `-0.015453`
- 20d: sample `60`, primary_hit `0.5333`, primary_closer `0.5`, primary_mae `0.060641`, avg `0.003618`, median `-0.001739`
- 60d: sample `60`, primary_hit `0.4667`, primary_closer `0.6`, primary_mae `0.085974`, avg `0.008468`, median `0.005352`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.35`, primary_closer `0.4`, primary_mae `0.02598`, avg `0.012645`, median `0.025164`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.3`, primary_mae `0.044144`, avg `0.016038`, median `0.028092`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.054358`, avg `0.021903`, median `0.030462`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.075317`, avg `0.035454`, median `0.004127`
- 60d: sample `20`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.133159`, avg `0.034269`, median `0.036676`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.020017`, avg `0.000339`, median `-0.005753`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.45`, primary_mae `0.025853`, avg `-0.0021`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.425`, primary_mae `0.03783`, avg `-0.003814`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.525`, primary_closer `0.5`, primary_mae `0.06431`, avg `0.011577`, median `-0.001739`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.55`, primary_mae `0.09777`, avg `0.014918`, median `0.005467`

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
