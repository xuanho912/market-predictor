# Historical Replay Benchmark

Generated at: `2026-12-15T16:43:13.214098+00:00`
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
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.325`
- primary_mean_absolute_error: `0.024405`
- secondary_mean_absolute_error: `0.018675`
- primary_error_advantage: `-0.00573`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.030108`
- secondary_mean_absolute_error: `0.024184`
- primary_error_advantage: `-0.005924`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4`
- secondary_hit_rate: `0.5875`
- primary_vs_secondary_accuracy_spread: `-0.1875`
- primary_closer_than_secondary_rate: `0.2875`
- primary_mean_absolute_error: `0.040142`
- secondary_mean_absolute_error: `0.027823`
- primary_error_advantage: `-0.012319`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.325`
- secondary_hit_rate: `0.675`
- primary_vs_secondary_accuracy_spread: `-0.35`
- primary_closer_than_secondary_rate: `0.325`
- primary_mean_absolute_error: `0.052881`
- secondary_mean_absolute_error: `0.035553`
- primary_error_advantage: `-0.017328`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.0625`
- secondary_hit_rate: `0.9375`
- primary_vs_secondary_accuracy_spread: `-0.875`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.042666`
- secondary_mean_absolute_error: `0.037707`
- primary_error_advantage: `-0.004959`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.019092`, as_primary `0`, as_primary_hit `None`, avg `0.003523`, median `0.00564`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.025865`, as_primary `0`, as_primary_hit `None`, avg `0.006184`, median `0.003925`
- 10d: sample `80`, direction_hit `0.5875`, path_mae `0.030736`, as_primary `0`, as_primary_hit `None`, avg `0.009505`, median `0.00624`
- 20d: sample `80`, direction_hit `0.675`, path_mae `0.040741`, as_primary `0`, as_primary_hit `None`, avg `0.020953`, median `0.016362`
- 60d: sample `80`, direction_hit `0.9375`, path_mae `0.040648`, as_primary `0`, as_primary_hit `None`, avg `0.075151`, median `0.072104`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.02137`, as_primary `0`, as_primary_hit `None`, avg `0.003523`, median `0.00564`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.031102`, as_primary `0`, as_primary_hit `None`, avg `0.006184`, median `0.003925`
- 10d: sample `80`, direction_hit `0.5875`, path_mae `0.038994`, as_primary `0`, as_primary_hit `None`, avg `0.009505`, median `0.00624`
- 20d: sample `80`, direction_hit `0.675`, path_mae `0.064963`, as_primary `0`, as_primary_hit `None`, avg `0.020953`, median `0.016362`
- 60d: sample `80`, direction_hit `0.9375`, path_mae `0.048833`, as_primary `0`, as_primary_hit `None`, avg `0.075151`, median `0.072104`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.024405`, as_primary `80`, as_primary_hit `0.575`, avg `0.003523`, median `0.00564`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.030108`, as_primary `80`, as_primary_hit `0.525`, avg `0.006184`, median `0.003925`
- 10d: sample `80`, direction_hit `0.4`, path_mae `0.040142`, as_primary `80`, as_primary_hit `0.5875`, avg `0.009505`, median `0.00624`
- 20d: sample `80`, direction_hit `0.325`, path_mae `0.052881`, as_primary `80`, as_primary_hit `0.675`, avg `0.020953`, median `0.016362`
- 60d: sample `80`, direction_hit `0.0625`, path_mae `0.042666`, as_primary `80`, as_primary_hit `0.9375`, avg `0.075151`, median `0.072104`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.018675`, as_primary `0`, as_primary_hit `None`, avg `0.003523`, median `0.00564`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.024184`, as_primary `0`, as_primary_hit `None`, avg `0.006184`, median `0.003925`
- 10d: sample `80`, direction_hit `0.5875`, path_mae `0.027823`, as_primary `0`, as_primary_hit `None`, avg `0.009505`, median `0.00624`
- 20d: sample `80`, direction_hit `0.675`, path_mae `0.035553`, as_primary `0`, as_primary_hit `None`, avg `0.020953`, median `0.016362`
- 60d: sample `80`, direction_hit `0.9375`, path_mae `0.037707`, as_primary `0`, as_primary_hit `None`, avg `0.075151`, median `0.072104`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.325`, primary_mae `0.024405`, avg `0.003523`, median `0.00564`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.35`, primary_mae `0.030108`, avg `0.006184`, median `0.003925`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2875`, primary_mae `0.040142`, avg `0.009505`, median `0.00624`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.325`, primary_mae `0.052881`, avg `0.020953`, median `0.016362`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.4`, primary_mae `0.042666`, avg `0.075151`, median `0.072104`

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
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.325`, primary_mae `0.024405`, avg `0.003523`, median `0.00564`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.35`, primary_mae `0.030108`, avg `0.006184`, median `0.003925`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2875`, primary_mae `0.040142`, avg `0.009505`, median `0.00624`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.325`, primary_mae `0.052881`, avg `0.020953`, median `0.016362`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.4`, primary_mae `0.042666`, avg `0.075151`, median `0.072104`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.024405, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.030108, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.040142, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.325, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.052881, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.0625, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.042666, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.325, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018675, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024405, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.024405, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024184, 'direction_hit_rate': 0.525}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.031102, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.030108, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.5875, 'primary_vs_secondary_accuracy_spread': -0.1875, 'primary_closer_than_secondary_rate': 0.2875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027823, 'direction_hit_rate': 0.5875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.040142, 'direction_hit_rate': 0.4}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.040142, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.325, 'secondary_hit_rate': 0.675, 'primary_vs_secondary_accuracy_spread': -0.35, 'primary_closer_than_secondary_rate': 0.325, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.035553, 'direction_hit_rate': 0.675}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.064963, 'direction_hit_rate': 0.675}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.325, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.052881, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.0625, 'secondary_hit_rate': 0.9375, 'primary_vs_secondary_accuracy_spread': -0.875, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037707, 'direction_hit_rate': 0.9375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048833, 'direction_hit_rate': 0.9375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.0625, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.042666, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.019668`, avg `0.004008`, median `0.009743`
- 5d: sample `8`, primary_hit `0.625`, primary_closer `0.25`, primary_mae `0.029668`, avg `0.000499`, median `-0.003976`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.125`, primary_mae `0.066507`, avg `0.015132`, median `0.008016`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.052362`, avg `0.035134`, median `0.02133`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.375`, primary_mae `0.055651`, avg `0.091014`, median `0.077953`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.016238`, avg `0.000568`, median `0.001554`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.3125`, primary_mae `0.029777`, avg `-0.00199`, median `-4.8e-05`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.1875`, primary_mae `0.067325`, avg `-0.000214`, median `0.008016`
- 20d: sample `16`, primary_hit `0.3125`, primary_closer `0.4375`, primary_mae `0.046121`, avg `0.030718`, median `0.016362`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.5625`, primary_mae `0.042932`, avg `0.071156`, median `0.063826`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.3125`, primary_closer `0.375`, primary_mae `0.029826`, avg `0.004729`, median `0.017403`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.035429`, avg `0.0192`, median `0.010244`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.037933`, avg `0.017113`, median `0.020415`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.375`, primary_mae `0.069228`, avg `-0.003396`, median `-0.013772`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.4375`, primary_mae `0.047011`, avg `0.085518`, median `0.084084`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.325`, primary_mae `0.024405`, avg `0.003523`, median `0.00564`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.35`, primary_mae `0.030108`, avg `0.006184`, median `0.003925`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2875`, primary_mae `0.040142`, avg `0.009505`, median `0.00624`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.325`, primary_mae `0.052881`, avg `0.020953`, median `0.016362`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.4`, primary_mae `0.042666`, avg `0.075151`, median `0.072104`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.325`, primary_mae `0.024405`, avg `0.003523`, median `0.00564`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.35`, primary_mae `0.030108`, avg `0.006184`, median `0.003925`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2875`, primary_mae `0.040142`, avg `0.009505`, median `0.00624`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.325`, primary_mae `0.052881`, avg `0.020953`, median `0.016362`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.4`, primary_mae `0.042666`, avg `0.075151`, median `0.072104`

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
- 3d: sample `60`, primary_hit `0.4167`, primary_closer `0.2833`, primary_mae `0.026222`, avg `0.003415`, median `0.00569`
- 5d: sample `60`, primary_hit `0.4833`, primary_closer `0.3833`, primary_mae `0.028548`, avg `0.006896`, median `0.003925`
- 10d: sample `60`, primary_hit `0.4167`, primary_closer `0.3333`, primary_mae `0.028395`, avg `0.008981`, median `0.00541`
- 20d: sample `60`, primary_hit `0.35`, primary_closer `0.3`, primary_mae `0.052065`, avg `0.014456`, median `0.011446`
- 60d: sample `60`, primary_hit `0.0667`, primary_closer `0.3667`, primary_mae `0.037157`, avg `0.070656`, median `0.07289`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.325`, primary_mae `0.024405`, avg `0.003523`, median `0.00564`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.35`, primary_mae `0.030108`, avg `0.006184`, median `0.003925`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2875`, primary_mae `0.040142`, avg `0.009505`, median `0.00624`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.325`, primary_mae `0.052881`, avg `0.020953`, median `0.016362`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.4`, primary_mae `0.042666`, avg `0.075151`, median `0.072104`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.325`, primary_mae `0.024405`, avg `0.003523`, median `0.00564`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.35`, primary_mae `0.030108`, avg `0.006184`, median `0.003925`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2875`, primary_mae `0.040142`, avg `0.009505`, median `0.00624`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.325`, primary_mae `0.052881`, avg `0.020953`, median `0.016362`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.4`, primary_mae `0.042666`, avg `0.075151`, median `0.072104`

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
