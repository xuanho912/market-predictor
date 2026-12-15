# Historical Replay Benchmark

Generated at: `2026-12-15T10:07:14.531728+00:00`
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
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.275`
- primary_mean_absolute_error: `0.026852`
- secondary_mean_absolute_error: `0.01926`
- primary_error_advantage: `-0.007592`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.028847`
- secondary_mean_absolute_error: `0.02353`
- primary_error_advantage: `-0.005317`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.375`
- secondary_hit_rate: `0.625`
- primary_vs_secondary_accuracy_spread: `-0.25`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.04158`
- secondary_mean_absolute_error: `0.029935`
- primary_error_advantage: `-0.011645`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.3125`
- secondary_hit_rate: `0.6875`
- primary_vs_secondary_accuracy_spread: `-0.375`
- primary_closer_than_secondary_rate: `0.3375`
- primary_mean_absolute_error: `0.051867`
- secondary_mean_absolute_error: `0.03539`
- primary_error_advantage: `-0.016477`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.0375`
- secondary_hit_rate: `0.9625`
- primary_vs_secondary_accuracy_spread: `-0.925`
- primary_closer_than_secondary_rate: `0.3375`
- primary_mean_absolute_error: `0.041582`
- secondary_mean_absolute_error: `0.034476`
- primary_error_advantage: `-0.007106`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.55`, path_mae `0.020174`, as_primary `0`, as_primary_hit `None`, avg `0.001658`, median `0.004064`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.024993`, as_primary `0`, as_primary_hit `None`, avg `0.006071`, median `0.003409`
- 10d: sample `80`, direction_hit `0.625`, path_mae `0.032904`, as_primary `0`, as_primary_hit `None`, avg `0.010273`, median `0.006532`
- 20d: sample `80`, direction_hit `0.6875`, path_mae `0.040053`, as_primary `0`, as_primary_hit `None`, avg `0.022718`, median `0.014807`
- 60d: sample `80`, direction_hit `0.9625`, path_mae `0.039447`, as_primary `0`, as_primary_hit `None`, avg `0.077558`, median `0.073009`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.55`, path_mae `0.022285`, as_primary `0`, as_primary_hit `None`, avg `0.001658`, median `0.004064`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.029796`, as_primary `0`, as_primary_hit `None`, avg `0.006071`, median `0.003409`
- 10d: sample `80`, direction_hit `0.625`, path_mae `0.040986`, as_primary `0`, as_primary_hit `None`, avg `0.010273`, median `0.006532`
- 20d: sample `80`, direction_hit `0.6875`, path_mae `0.059481`, as_primary `0`, as_primary_hit `None`, avg `0.022718`, median `0.014807`
- 60d: sample `80`, direction_hit `0.9625`, path_mae `0.051947`, as_primary `0`, as_primary_hit `None`, avg `0.077558`, median `0.073009`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.45`, path_mae `0.026852`, as_primary `80`, as_primary_hit `0.55`, avg `0.001658`, median `0.004064`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.028847`, as_primary `80`, as_primary_hit `0.5375`, avg `0.006071`, median `0.003409`
- 10d: sample `80`, direction_hit `0.375`, path_mae `0.04158`, as_primary `80`, as_primary_hit `0.625`, avg `0.010273`, median `0.006532`
- 20d: sample `80`, direction_hit `0.3125`, path_mae `0.051867`, as_primary `80`, as_primary_hit `0.6875`, avg `0.022718`, median `0.014807`
- 60d: sample `80`, direction_hit `0.0375`, path_mae `0.041582`, as_primary `80`, as_primary_hit `0.9625`, avg `0.077558`, median `0.073009`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.55`, path_mae `0.01926`, as_primary `0`, as_primary_hit `None`, avg `0.001658`, median `0.004064`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.02353`, as_primary `0`, as_primary_hit `None`, avg `0.006071`, median `0.003409`
- 10d: sample `80`, direction_hit `0.625`, path_mae `0.029935`, as_primary `0`, as_primary_hit `None`, avg `0.010273`, median `0.006532`
- 20d: sample `80`, direction_hit `0.6875`, path_mae `0.03539`, as_primary `0`, as_primary_hit `None`, avg `0.022718`, median `0.014807`
- 60d: sample `80`, direction_hit `0.9625`, path_mae `0.034476`, as_primary `0`, as_primary_hit `None`, avg `0.077558`, median `0.073009`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.275`, primary_mae `0.026852`, avg `0.001658`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.35`, primary_mae `0.028847`, avg `0.006071`, median `0.003409`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.35`, primary_mae `0.04158`, avg `0.010273`, median `0.006532`
- 20d: sample `80`, primary_hit `0.3125`, primary_closer `0.3375`, primary_mae `0.051867`, avg `0.022718`, median `0.014807`
- 60d: sample `80`, primary_hit `0.0375`, primary_closer `0.3375`, primary_mae `0.041582`, avg `0.077558`, median `0.073009`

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
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.275`, primary_mae `0.026852`, avg `0.001658`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.35`, primary_mae `0.028847`, avg `0.006071`, median `0.003409`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.35`, primary_mae `0.04158`, avg `0.010273`, median `0.006532`
- 20d: sample `80`, primary_hit `0.3125`, primary_closer `0.3375`, primary_mae `0.051867`, avg `0.022718`, median `0.014807`
- 60d: sample `80`, primary_hit `0.0375`, primary_closer `0.3375`, primary_mae `0.041582`, avg `0.077558`, median `0.073009`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.275, 'primary_mean_absolute_error': 0.026852, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.028847, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.375, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.04158, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3125, 'primary_closer_than_secondary_rate': 0.3375, 'primary_mean_absolute_error': 0.051867, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.0375, 'primary_closer_than_secondary_rate': 0.3375, 'primary_mean_absolute_error': 0.041582, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.275, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01926, 'direction_hit_rate': 0.55}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026852, 'direction_hit_rate': 0.45}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.275, 'primary_mean_absolute_error': 0.026852, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02353, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029796, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.028847, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.375, 'secondary_hit_rate': 0.625, 'primary_vs_secondary_accuracy_spread': -0.25, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029935, 'direction_hit_rate': 0.625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.04158, 'direction_hit_rate': 0.375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.375, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.04158, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3125, 'secondary_hit_rate': 0.6875, 'primary_vs_secondary_accuracy_spread': -0.375, 'primary_closer_than_secondary_rate': 0.3375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.03539, 'direction_hit_rate': 0.6875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.059481, 'direction_hit_rate': 0.6875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3125, 'primary_closer_than_secondary_rate': 0.3375, 'primary_mean_absolute_error': 0.051867, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.0375, 'secondary_hit_rate': 0.9625, 'primary_vs_secondary_accuracy_spread': -0.925, 'primary_closer_than_secondary_rate': 0.3375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.034476, 'direction_hit_rate': 0.9625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.051947, 'direction_hit_rate': 0.9625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.0375, 'primary_closer_than_secondary_rate': 0.3375, 'primary_mean_absolute_error': 0.041582, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.022524`, avg `0.000564`, median `0.000232`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.028716`, avg `0.000895`, median `-0.00091`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.125`, primary_mae `0.06398`, avg `0.020074`, median `0.008074`
- 20d: sample `8`, primary_hit `0.125`, primary_closer `0.375`, primary_mae `0.056648`, avg `0.04104`, median `0.013615`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.125`, primary_mae `0.061281`, avg `0.092126`, median `0.066115`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.3125`, primary_mae `0.026177`, avg `0.001019`, median `0.000726`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.033147`, avg `0.0097`, median `0.010589`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.125`, primary_mae `0.070872`, avg `0.026966`, median `0.015977`
- 20d: sample `16`, primary_hit `0.1875`, primary_closer `0.3125`, primary_mae `0.065`, avg `0.047224`, median `0.015953`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.25`, primary_mae `0.06066`, avg `0.086831`, median `0.066115`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.3125`, primary_mae `0.035105`, avg `0.001365`, median `0.010372`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.4375`, primary_mae `0.035825`, avg `0.01603`, median `0.00424`
- 10d: sample `16`, primary_hit `0.3125`, primary_closer `0.3125`, primary_mae `0.03847`, avg `0.014328`, median `0.013793`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.375`, primary_mae `0.056184`, avg `-0.010669`, median `-0.013772`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.375`, primary_mae `0.043013`, avg `0.092391`, median `0.087403`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.275`, primary_mae `0.026852`, avg `0.001658`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.35`, primary_mae `0.028847`, avg `0.006071`, median `0.003409`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.35`, primary_mae `0.04158`, avg `0.010273`, median `0.006532`
- 20d: sample `80`, primary_hit `0.3125`, primary_closer `0.3375`, primary_mae `0.051867`, avg `0.022718`, median `0.014807`
- 60d: sample `80`, primary_hit `0.0375`, primary_closer `0.3375`, primary_mae `0.041582`, avg `0.077558`, median `0.073009`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.275`, primary_mae `0.026852`, avg `0.001658`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.35`, primary_mae `0.028847`, avg `0.006071`, median `0.003409`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.35`, primary_mae `0.04158`, avg `0.010273`, median `0.006532`
- 20d: sample `80`, primary_hit `0.3125`, primary_closer `0.3375`, primary_mae `0.051867`, avg `0.022718`, median `0.014807`
- 60d: sample `80`, primary_hit `0.0375`, primary_closer `0.3375`, primary_mae `0.041582`, avg `0.077558`, median `0.073009`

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
- 3d: sample `60`, primary_hit `0.4333`, primary_closer `0.2667`, primary_mae `0.027746`, avg `0.002068`, median `0.004064`
- 5d: sample `60`, primary_hit `0.4667`, primary_closer `0.3667`, primary_mae `0.028309`, avg `0.00651`, median `0.003409`
- 10d: sample `60`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.032126`, avg `0.009827`, median `0.006118`
- 20d: sample `60`, primary_hit `0.3167`, primary_closer `0.3167`, primary_mae `0.050988`, avg `0.017913`, median `0.011582`
- 60d: sample `60`, primary_hit `0.05`, primary_closer `0.3333`, primary_mae `0.037963`, avg `0.07792`, median `0.075326`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.275`, primary_mae `0.026852`, avg `0.001658`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.35`, primary_mae `0.028847`, avg `0.006071`, median `0.003409`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.35`, primary_mae `0.04158`, avg `0.010273`, median `0.006532`
- 20d: sample `80`, primary_hit `0.3125`, primary_closer `0.3375`, primary_mae `0.051867`, avg `0.022718`, median `0.014807`
- 60d: sample `80`, primary_hit `0.0375`, primary_closer `0.3375`, primary_mae `0.041582`, avg `0.077558`, median `0.073009`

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
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.275`, primary_mae `0.026852`, avg `0.001658`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.35`, primary_mae `0.028847`, avg `0.006071`, median `0.003409`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.35`, primary_mae `0.04158`, avg `0.010273`, median `0.006532`
- 20d: sample `80`, primary_hit `0.3125`, primary_closer `0.3375`, primary_mae `0.051867`, avg `0.022718`, median `0.014807`
- 60d: sample `80`, primary_hit `0.0375`, primary_closer `0.3375`, primary_mae `0.041582`, avg `0.077558`, median `0.073009`

- data_enhancement_question: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
## Guardrails

- Historical replay is research evaluation only and cannot replace daily forward validation.
- Historical replay results must not be described as confirmed alpha.
- Forecast Accuracy Ledger remains immutable; this benchmark does not rewrite forecast_records.csv.
- No buy/sell, entry/exit, PnL, paper trading, or execution recommendation is produced.
- Alpha v1 threshold remains frozen at 0.32534311.
