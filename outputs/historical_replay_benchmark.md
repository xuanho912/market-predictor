# Historical Replay Benchmark

Generated at: `2026-12-15T15:04:47.370737+00:00`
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
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.02275`
- secondary_mean_absolute_error: `0.018917`
- primary_error_advantage: `-0.003833`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.027335`
- secondary_mean_absolute_error: `0.023205`
- primary_error_advantage: `-0.00413`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.3625`
- secondary_hit_rate: `0.6375`
- primary_vs_secondary_accuracy_spread: `-0.275`
- primary_closer_than_secondary_rate: `0.325`
- primary_mean_absolute_error: `0.02928`
- secondary_mean_absolute_error: `0.024016`
- primary_error_advantage: `-0.005264`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.3`
- secondary_hit_rate: `0.7`
- primary_vs_secondary_accuracy_spread: `-0.4`
- primary_closer_than_secondary_rate: `0.3125`
- primary_mean_absolute_error: `0.051517`
- secondary_mean_absolute_error: `0.033404`
- primary_error_advantage: `-0.018113`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.075`
- secondary_hit_rate: `0.925`
- primary_vs_secondary_accuracy_spread: `-0.85`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.043897`
- secondary_mean_absolute_error: `0.038665`
- primary_error_advantage: `-0.005232`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5625`, path_mae `0.019364`, as_primary `0`, as_primary_hit `None`, avg `0.002808`, median `0.004064`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.025116`, as_primary `0`, as_primary_hit `None`, avg `0.00734`, median `0.004113`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.026734`, as_primary `0`, as_primary_hit `None`, avg `0.013123`, median `0.010164`
- 20d: sample `80`, direction_hit `0.7`, path_mae `0.038144`, as_primary `0`, as_primary_hit `None`, avg `0.02056`, median `0.01941`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.040578`, as_primary `0`, as_primary_hit `None`, avg `0.072498`, median `0.072627`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5625`, path_mae `0.021084`, as_primary `0`, as_primary_hit `None`, avg `0.002808`, median `0.004064`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.029338`, as_primary `0`, as_primary_hit `None`, avg `0.00734`, median `0.004113`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.033087`, as_primary `0`, as_primary_hit `None`, avg `0.013123`, median `0.010164`
- 20d: sample `80`, direction_hit `0.7`, path_mae `0.061227`, as_primary `0`, as_primary_hit `None`, avg `0.02056`, median `0.01941`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.047067`, as_primary `0`, as_primary_hit `None`, avg `0.072498`, median `0.072627`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4375`, path_mae `0.02275`, as_primary `80`, as_primary_hit `0.5625`, avg `0.002808`, median `0.004064`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.027335`, as_primary `80`, as_primary_hit `0.5375`, avg `0.00734`, median `0.004113`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.02928`, as_primary `80`, as_primary_hit `0.6375`, avg `0.013123`, median `0.010164`
- 20d: sample `80`, direction_hit `0.3`, path_mae `0.051517`, as_primary `80`, as_primary_hit `0.7`, avg `0.02056`, median `0.01941`
- 60d: sample `80`, direction_hit `0.075`, path_mae `0.043897`, as_primary `80`, as_primary_hit `0.925`, avg `0.072498`, median `0.072627`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5625`, path_mae `0.018917`, as_primary `0`, as_primary_hit `None`, avg `0.002808`, median `0.004064`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.023205`, as_primary `0`, as_primary_hit `None`, avg `0.00734`, median `0.004113`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.024016`, as_primary `0`, as_primary_hit `None`, avg `0.013123`, median `0.010164`
- 20d: sample `80`, direction_hit `0.7`, path_mae `0.033404`, as_primary `0`, as_primary_hit `None`, avg `0.02056`, median `0.01941`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.038665`, as_primary `0`, as_primary_hit `None`, avg `0.072498`, median `0.072627`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.35`, primary_mae `0.02275`, avg `0.002808`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.375`, primary_mae `0.027335`, avg `0.00734`, median `0.004113`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.325`, primary_mae `0.02928`, avg `0.013123`, median `0.010164`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.3125`, primary_mae `0.051517`, avg `0.02056`, median `0.01941`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3875`, primary_mae `0.043897`, avg `0.072498`, median `0.072627`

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
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.35`, primary_mae `0.02275`, avg `0.002808`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.375`, primary_mae `0.027335`, avg `0.00734`, median `0.004113`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.325`, primary_mae `0.02928`, avg `0.013123`, median `0.010164`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.3125`, primary_mae `0.051517`, avg `0.02056`, median `0.01941`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3875`, primary_mae `0.043897`, avg `0.072498`, median `0.072627`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.02275, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.027335, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3625, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.02928, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3, 'primary_closer_than_secondary_rate': 0.3125, 'primary_mean_absolute_error': 0.051517, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.075, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.043897, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018917, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02275, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.02275, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023205, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029338, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.027335, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_vs_secondary_accuracy_spread': -0.275, 'primary_closer_than_secondary_rate': 0.325, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024016, 'direction_hit_rate': 0.6375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.033087, 'direction_hit_rate': 0.6375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3625, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.02928, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3, 'secondary_hit_rate': 0.7, 'primary_vs_secondary_accuracy_spread': -0.4, 'primary_closer_than_secondary_rate': 0.3125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.033404, 'direction_hit_rate': 0.7}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.061227, 'direction_hit_rate': 0.7}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3, 'primary_closer_than_secondary_rate': 0.3125, 'primary_mean_absolute_error': 0.051517, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.075, 'secondary_hit_rate': 0.925, 'primary_vs_secondary_accuracy_spread': -0.85, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.038665, 'direction_hit_rate': 0.925}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.047067, 'direction_hit_rate': 0.925}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.075, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.043897, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.014468`, avg `-0.001351`, median `0.00164`
- 5d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.019473`, avg `-0.000523`, median `-0.003976`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.021984`, avg `0.007761`, median `0.008016`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.037789`, avg `0.019429`, median `0.013837`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.375`, primary_mae `0.052291`, avg `0.078749`, median `0.066094`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.017266`, avg `0.002994`, median `0.00164`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.025203`, avg `0.006642`, median `0.012556`
- 10d: sample `16`, primary_hit `0.3125`, primary_closer `0.375`, primary_mae `0.028779`, avg `0.017293`, median `0.017986`
- 20d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.045976`, avg `0.027658`, median `0.016362`
- 60d: sample `16`, primary_hit `0.125`, primary_closer `0.4375`, primary_mae `0.057369`, avg `0.064332`, median `0.063826`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.4375`, primary_mae `0.031666`, avg `0.001384`, median `0.01404`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.03664`, avg `0.019115`, median `0.019006`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.028415`, avg `0.007595`, median `0.006589`
- 20d: sample `16`, primary_hit `0.75`, primary_closer `0.4375`, primary_mae `0.055786`, avg `-0.018203`, median `-0.021405`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.5`, primary_mae `0.039633`, avg `0.076617`, median `0.076197`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.35`, primary_mae `0.02275`, avg `0.002808`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.375`, primary_mae `0.027335`, avg `0.00734`, median `0.004113`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.325`, primary_mae `0.02928`, avg `0.013123`, median `0.010164`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.3125`, primary_mae `0.051517`, avg `0.02056`, median `0.01941`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3875`, primary_mae `0.043897`, avg `0.072498`, median `0.072627`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.35`, primary_mae `0.02275`, avg `0.002808`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.375`, primary_mae `0.027335`, avg `0.00734`, median `0.004113`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.325`, primary_mae `0.02928`, avg `0.013123`, median `0.010164`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.3125`, primary_mae `0.051517`, avg `0.02056`, median `0.01941`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3875`, primary_mae `0.043897`, avg `0.072498`, median `0.072627`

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
- 3d: sample `60`, primary_hit `0.4333`, primary_closer `0.3167`, primary_mae `0.024331`, avg `0.002564`, median `0.004064`
- 5d: sample `60`, primary_hit `0.5167`, primary_closer `0.4`, primary_mae `0.026886`, avg `0.005846`, median `-0.00338`
- 10d: sample `60`, primary_hit `0.4`, primary_closer `0.3333`, primary_mae `0.027788`, avg `0.009519`, median `0.00624`
- 20d: sample `60`, primary_hit `0.3333`, primary_closer `0.3`, primary_mae `0.051022`, avg `0.015586`, median `0.018128`
- 60d: sample `60`, primary_hit `0.0667`, primary_closer `0.3833`, primary_mae `0.036773`, avg `0.071447`, median `0.073009`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.35`, primary_mae `0.02275`, avg `0.002808`, median `0.004064`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.375`, primary_mae `0.027335`, avg `0.00734`, median `0.004113`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.325`, primary_mae `0.02928`, avg `0.013123`, median `0.010164`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.3125`, primary_mae `0.051517`, avg `0.02056`, median `0.01941`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3875`, primary_mae `0.043897`, avg `0.072498`, median `0.072627`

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
