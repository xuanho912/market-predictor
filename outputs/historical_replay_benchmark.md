# Historical Replay Benchmark

Generated at: `2026-12-17T23:44:39.194455+00:00`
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
- primary_closer_than_secondary_rate: `0.525`
- primary_mean_absolute_error: `0.014275`
- secondary_mean_absolute_error: `0.014864`
- primary_error_advantage: `0.000589`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.625`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.6375`
- secondary_hit_rate: `0.3625`
- primary_vs_secondary_accuracy_spread: `0.275`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.020285`
- secondary_mean_absolute_error: `0.017799`
- primary_error_advantage: `-0.002486`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.02832`
- secondary_mean_absolute_error: `0.022011`
- primary_error_advantage: `-0.006309`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.3875`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `-0.225`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.060901`
- secondary_mean_absolute_error: `0.045557`
- primary_error_advantage: `-0.015344`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.45`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.35`
- secondary_hit_rate: `0.65`
- primary_vs_secondary_accuracy_spread: `-0.3`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.093414`
- secondary_mean_absolute_error: `0.079339`
- primary_error_advantage: `-0.014075`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.375`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3625`, path_mae `0.014194`, as_primary `0`, as_primary_hit `None`, avg `-0.00449`, median `-0.006006`
- 5d: sample `80`, direction_hit `0.3625`, path_mae `0.016929`, as_primary `0`, as_primary_hit `None`, avg `-0.008413`, median `-0.007072`
- 10d: sample `80`, direction_hit `0.4875`, path_mae `0.021336`, as_primary `0`, as_primary_hit `None`, avg `-0.001752`, median `-0.001722`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.036394`, as_primary `0`, as_primary_hit `None`, avg `0.007891`, median `0.01689`
- 60d: sample `80`, direction_hit `0.65`, path_mae `0.07129`, as_primary `0`, as_primary_hit `None`, avg `0.024326`, median `0.059231`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3625`, path_mae `0.01482`, as_primary `0`, as_primary_hit `None`, avg `-0.00449`, median `-0.006006`
- 5d: sample `80`, direction_hit `0.3625`, path_mae `0.017551`, as_primary `0`, as_primary_hit `None`, avg `-0.008413`, median `-0.007072`
- 10d: sample `80`, direction_hit `0.4875`, path_mae `0.022352`, as_primary `0`, as_primary_hit `None`, avg `-0.001752`, median `-0.001722`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.052254`, as_primary `0`, as_primary_hit `None`, avg `0.007891`, median `0.01689`
- 60d: sample `80`, direction_hit `0.65`, path_mae `0.08306`, as_primary `0`, as_primary_hit `None`, avg `0.024326`, median `0.059231`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6375`, path_mae `0.014275`, as_primary `80`, as_primary_hit `0.3625`, avg `-0.00449`, median `-0.006006`
- 5d: sample `80`, direction_hit `0.6375`, path_mae `0.020285`, as_primary `80`, as_primary_hit `0.3625`, avg `-0.008413`, median `-0.007072`
- 10d: sample `80`, direction_hit `0.5125`, path_mae `0.02832`, as_primary `80`, as_primary_hit `0.4875`, avg `-0.001752`, median `-0.001722`
- 20d: sample `80`, direction_hit `0.3875`, path_mae `0.060901`, as_primary `80`, as_primary_hit `0.6125`, avg `0.007891`, median `0.01689`
- 60d: sample `80`, direction_hit `0.35`, path_mae `0.093414`, as_primary `80`, as_primary_hit `0.65`, avg `0.024326`, median `0.059231`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3625`, path_mae `0.013723`, as_primary `0`, as_primary_hit `None`, avg `-0.00449`, median `-0.006006`
- 5d: sample `80`, direction_hit `0.3625`, path_mae `0.016579`, as_primary `0`, as_primary_hit `None`, avg `-0.008413`, median `-0.007072`
- 10d: sample `80`, direction_hit `0.4875`, path_mae `0.021305`, as_primary `0`, as_primary_hit `None`, avg `-0.001752`, median `-0.001722`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.036682`, as_primary `0`, as_primary_hit `None`, avg `0.007891`, median `0.01689`
- 60d: sample `80`, direction_hit `0.65`, path_mae `0.073979`, as_primary `0`, as_primary_hit `None`, avg `0.024326`, median `0.059231`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.525`, primary_mae `0.014275`, avg `-0.00449`, median `-0.006006`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.4375`, primary_mae `0.020285`, avg `-0.008413`, median `-0.007072`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4`, primary_mae `0.02832`, avg `-0.001752`, median `-0.001722`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.4`, primary_mae `0.060901`, avg `0.007891`, median `0.01689`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3875`, primary_mae `0.093414`, avg `0.024326`, median `0.059231`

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
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.525`, primary_mae `0.014275`, avg `-0.00449`, median `-0.006006`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.4375`, primary_mae `0.020285`, avg `-0.008413`, median `-0.007072`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4`, primary_mae `0.02832`, avg `-0.001752`, median `-0.001722`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.4`, primary_mae `0.060901`, avg `0.007891`, median `0.01689`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3875`, primary_mae `0.093414`, avg `0.024326`, median `0.059231`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6375, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.014275, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6375, 'primary_closer_than_secondary_rate': 0.4375, 'primary_mean_absolute_error': 0.020285, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.02832, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.060901, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.093414, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6375, 'secondary_hit_rate': 0.3625, 'primary_vs_secondary_accuracy_spread': 0.275, 'primary_closer_than_secondary_rate': 0.525, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.013723, 'direction_hit_rate': 0.3625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01482, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6375, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.014275, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6375, 'secondary_hit_rate': 0.3625, 'primary_vs_secondary_accuracy_spread': 0.275, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.016579, 'direction_hit_rate': 0.3625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020285, 'direction_hit_rate': 0.6375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6375, 'primary_closer_than_secondary_rate': 0.4375, 'primary_mean_absolute_error': 0.020285, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021305, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02832, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.02832, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': -0.225, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.036394, 'direction_hit_rate': 0.6125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.060901, 'direction_hit_rate': 0.3875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.060901, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.65, 'primary_vs_secondary_accuracy_spread': -0.3, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.07129, 'direction_hit_rate': 0.65}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.093414, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.093414, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.875`, primary_closer `0.875`, primary_mae `0.011137`, avg `-0.015434`, median `-0.013124`
- 5d: sample `8`, primary_hit `1.0`, primary_closer `1.0`, primary_mae `0.010361`, avg `-0.021361`, median `-0.019399`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.011938`, avg `-0.004642`, median `0.000112`
- 20d: sample `8`, primary_hit `0.125`, primary_closer `0.625`, primary_mae `0.031119`, avg `0.012536`, median `0.0102`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.125`, primary_mae `0.069626`, avg `0.064681`, median `0.071068`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.00951`, avg `-0.008609`, median `-0.008299`
- 5d: sample `16`, primary_hit `0.875`, primary_closer `0.6875`, primary_mae `0.010514`, avg `-0.01537`, median `-0.017414`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.011557`, avg `-0.003006`, median `0.001337`
- 20d: sample `16`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.035422`, avg `0.014321`, median `0.018301`
- 60d: sample `16`, primary_hit `0.1875`, primary_closer `0.25`, primary_mae `0.068976`, avg `0.051928`, median `0.062844`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.021409`, avg `-0.001152`, median `-0.004805`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.031665`, avg `-0.000551`, median `0.003624`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.049379`, avg `0.006267`, median `0.015002`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.3125`, primary_mae `0.084836`, avg `0.003894`, median `0.008315`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.10233`, avg `-0.023092`, median `0.008796`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.525`, primary_mae `0.014275`, avg `-0.00449`, median `-0.006006`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.4375`, primary_mae `0.020285`, avg `-0.008413`, median `-0.007072`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4`, primary_mae `0.02832`, avg `-0.001752`, median `-0.001722`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.4`, primary_mae `0.060901`, avg `0.007891`, median `0.01689`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3875`, primary_mae `0.093414`, avg `0.024326`, median `0.059231`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.525`, primary_mae `0.014275`, avg `-0.00449`, median `-0.006006`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.4375`, primary_mae `0.020285`, avg `-0.008413`, median `-0.007072`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4`, primary_mae `0.02832`, avg `-0.001752`, median `-0.001722`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.4`, primary_mae `0.060901`, avg `0.007891`, median `0.01689`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3875`, primary_mae `0.093414`, avg `0.024326`, median `0.059231`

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
- 3d: sample `60`, primary_hit `0.6333`, primary_closer `0.5`, primary_mae `0.015388`, avg `-0.004687`, median `-0.006561`
- 5d: sample `60`, primary_hit `0.65`, primary_closer `0.4333`, primary_mae `0.019209`, avg `-0.009514`, median `-0.008375`
- 10d: sample `60`, primary_hit `0.5167`, primary_closer `0.3667`, primary_mae `0.02609`, avg `-0.001438`, median `-0.001722`
- 20d: sample `60`, primary_hit `0.3667`, primary_closer `0.3833`, primary_mae `0.057366`, avg `0.010001`, median `0.017846`
- 60d: sample `60`, primary_hit `0.3333`, primary_closer `0.3667`, primary_mae `0.086931`, avg `0.022116`, median `0.056694`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.525`, primary_mae `0.014275`, avg `-0.00449`, median `-0.006006`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.4375`, primary_mae `0.020285`, avg `-0.008413`, median `-0.007072`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4`, primary_mae `0.02832`, avg `-0.001752`, median `-0.001722`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.4`, primary_mae `0.060901`, avg `0.007891`, median `0.01689`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3875`, primary_mae `0.093414`, avg `0.024326`, median `0.059231`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6375`, primary_closer `0.525`, primary_mae `0.014275`, avg `-0.00449`, median `-0.006006`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.4375`, primary_mae `0.020285`, avg `-0.008413`, median `-0.007072`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.4`, primary_mae `0.02832`, avg `-0.001752`, median `-0.001722`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.4`, primary_mae `0.060901`, avg `0.007891`, median `0.01689`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3875`, primary_mae `0.093414`, avg `0.024326`, median `0.059231`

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
