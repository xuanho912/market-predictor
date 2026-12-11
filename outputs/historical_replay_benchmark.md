# Historical Replay Benchmark

Generated at: `2026-12-11T16:29:40.918505+00:00`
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
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.025625`
- secondary_mean_absolute_error: `0.021702`
- primary_error_advantage: `-0.003923`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.026467`
- secondary_mean_absolute_error: `0.025669`
- primary_error_advantage: `-0.000798`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4125`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.1625`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.042169`
- secondary_mean_absolute_error: `0.031507`
- primary_error_advantage: `-0.010662`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.375`
- secondary_hit_rate: `0.625`
- primary_vs_secondary_accuracy_spread: `-0.25`
- primary_closer_than_secondary_rate: `0.2875`
- primary_mean_absolute_error: `0.073034`
- secondary_mean_absolute_error: `0.042675`
- primary_error_advantage: `-0.030359`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.2`
- secondary_hit_rate: `0.8`
- primary_vs_secondary_accuracy_spread: `-0.6`
- primary_closer_than_secondary_rate: `0.3375`
- primary_mean_absolute_error: `0.072627`
- secondary_mean_absolute_error: `0.051872`
- primary_error_advantage: `-0.020755`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.020199`, as_primary `0`, as_primary_hit `None`, avg `-0.00097`, median `-0.000589`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.02445`, as_primary `0`, as_primary_hit `None`, avg `0.004452`, median `0.003148`
- 10d: sample `80`, direction_hit `0.575`, path_mae `0.032819`, as_primary `0`, as_primary_hit `None`, avg `0.007009`, median `0.004801`
- 20d: sample `80`, direction_hit `0.625`, path_mae `0.040924`, as_primary `0`, as_primary_hit `None`, avg `0.01125`, median `0.009008`
- 60d: sample `80`, direction_hit `0.8`, path_mae `0.051168`, as_primary `0`, as_primary_hit `None`, avg `0.053376`, median `0.067412`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.022805`, as_primary `0`, as_primary_hit `None`, avg `-0.00097`, median `-0.000589`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.028268`, as_primary `0`, as_primary_hit `None`, avg `0.004452`, median `0.003148`
- 10d: sample `80`, direction_hit `0.575`, path_mae `0.04107`, as_primary `0`, as_primary_hit `None`, avg `0.007009`, median `0.004801`
- 20d: sample `80`, direction_hit `0.625`, path_mae `0.062219`, as_primary `0`, as_primary_hit `None`, avg `0.01125`, median `0.009008`
- 60d: sample `80`, direction_hit `0.8`, path_mae `0.065295`, as_primary `0`, as_primary_hit `None`, avg `0.053376`, median `0.067412`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.025625`, as_primary `80`, as_primary_hit `0.4875`, avg `-0.00097`, median `-0.000589`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.026467`, as_primary `80`, as_primary_hit `0.55`, avg `0.004452`, median `0.003148`
- 10d: sample `80`, direction_hit `0.4125`, path_mae `0.042169`, as_primary `80`, as_primary_hit `0.575`, avg `0.007009`, median `0.004801`
- 20d: sample `80`, direction_hit `0.375`, path_mae `0.073034`, as_primary `80`, as_primary_hit `0.625`, avg `0.01125`, median `0.009008`
- 60d: sample `80`, direction_hit `0.2`, path_mae `0.072627`, as_primary `80`, as_primary_hit `0.8`, avg `0.053376`, median `0.067412`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.020312`, as_primary `0`, as_primary_hit `None`, avg `-0.00097`, median `-0.000589`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.023023`, as_primary `0`, as_primary_hit `None`, avg `0.004452`, median `0.003148`
- 10d: sample `80`, direction_hit `0.575`, path_mae `0.02816`, as_primary `0`, as_primary_hit `None`, avg `0.007009`, median `0.004801`
- 20d: sample `80`, direction_hit `0.625`, path_mae `0.039526`, as_primary `0`, as_primary_hit `None`, avg `0.01125`, median `0.009008`
- 60d: sample `80`, direction_hit `0.8`, path_mae `0.051288`, as_primary `0`, as_primary_hit `None`, avg `0.053376`, median `0.067412`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5125`, primary_closer `0.3875`, primary_mae `0.025625`, avg `-0.00097`, median `-0.000589`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.4125`, primary_mae `0.026467`, avg `0.004452`, median `0.003148`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.375`, primary_mae `0.042169`, avg `0.007009`, median `0.004801`
- 20d: sample `80`, primary_hit `0.375`, primary_closer `0.2875`, primary_mae `0.073034`, avg `0.01125`, median `0.009008`
- 60d: sample `80`, primary_hit `0.2`, primary_closer `0.3375`, primary_mae `0.072627`, avg `0.053376`, median `0.067412`

## Predictor Performance

### bounce_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.55`, primary_closer `0.4`, primary_mae `0.024209`, avg `-3.4e-05`, median `-0.003334`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.4`, primary_mae `0.02748`, avg `0.009881`, median `0.003904`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.25`, primary_mae `0.053579`, avg `-0.003857`, median `0.005508`
- 20d: sample `20`, primary_hit `0.6`, primary_closer `0.25`, primary_mae `0.071154`, avg `-0.013801`, median `-0.007621`
- 60d: sample `20`, primary_hit `0.15`, primary_closer `0.4`, primary_mae `0.05466`, avg `0.060568`, median `0.07942`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5`, primary_closer `0.3833`, primary_mae `0.026097`, avg `-0.001282`, median `0.001731`
- 5d: sample `60`, primary_hit `0.5`, primary_closer `0.4167`, primary_mae `0.026129`, avg `0.002643`, median `0.000454`
- 10d: sample `60`, primary_hit `0.4`, primary_closer `0.4167`, primary_mae `0.038365`, avg `0.010631`, median `0.004537`
- 20d: sample `60`, primary_hit `0.3`, primary_closer `0.3`, primary_mae `0.07366`, avg `0.0196`, median `0.016216`
- 60d: sample `60`, primary_hit `0.2167`, primary_closer `0.3167`, primary_mae `0.078616`, avg `0.050978`, median `0.06522`

## Best Predictor By Horizon

- 3d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.024209, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.4167, 'primary_mean_absolute_error': 0.026129, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.4167, 'primary_mean_absolute_error': 0.038365, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.071154, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.15, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.05466, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020199, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025625, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.024209, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023023, 'direction_hit_rate': 0.55}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028268, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.4167, 'primary_mean_absolute_error': 0.026129, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.1625, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02816, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.042169, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.4167, 'primary_mean_absolute_error': 0.038365, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.375, 'secondary_hit_rate': 0.625, 'primary_vs_secondary_accuracy_spread': -0.25, 'primary_closer_than_secondary_rate': 0.2875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.039526, 'direction_hit_rate': 0.625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.073034, 'direction_hit_rate': 0.375}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.071154, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.2, 'secondary_hit_rate': 0.8, 'primary_vs_secondary_accuracy_spread': -0.6, 'primary_closer_than_secondary_rate': 0.3375, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.051168, 'direction_hit_rate': 0.8}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.072627, 'direction_hit_rate': 0.2}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.15, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.05466, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.021761`, avg `-0.010371`, median `-0.017496`
- 5d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.026731`, avg `0.006877`, median `0.003133`
- 10d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.019254`, avg `-0.001711`, median `-0.006154`
- 20d: sample `8`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.078155`, avg `0.015576`, median `0.015354`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.375`, primary_mae `0.100877`, avg `0.011469`, median `-0.020081`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.025453`, avg `-0.005774`, median `-0.003016`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.028261`, avg `0.004679`, median `0.003133`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.030449`, avg `0.012385`, median `0.005531`
- 20d: sample `16`, primary_hit `0.375`, primary_closer `0.1875`, primary_mae `0.084644`, avg `0.019013`, median `0.015354`
- 60d: sample `16`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.120316`, avg `0.031167`, median `0.055914`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.4375`, primary_mae `0.026497`, avg `0.000464`, median `-0.001797`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.4375`, primary_mae `0.029554`, avg `0.013938`, median `0.004709`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.04945`, avg `0.000255`, median `0.001836`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.25`, primary_mae `0.069529`, avg `-0.013767`, median `-0.007621`
- 60d: sample `16`, primary_hit `0.125`, primary_closer `0.4375`, primary_mae `0.050769`, avg `0.056487`, median `0.072514`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5125`, primary_closer `0.3875`, primary_mae `0.025625`, avg `-0.00097`, median `-0.000589`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.4125`, primary_mae `0.026467`, avg `0.004452`, median `0.003148`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.375`, primary_mae `0.042169`, avg `0.007009`, median `0.004801`
- 20d: sample `80`, primary_hit `0.375`, primary_closer `0.2875`, primary_mae `0.073034`, avg `0.01125`, median `0.009008`
- 60d: sample `80`, primary_hit `0.2`, primary_closer `0.3375`, primary_mae `0.072627`, avg `0.053376`, median `0.067412`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5125`, primary_closer `0.3875`, primary_mae `0.025625`, avg `-0.00097`, median `-0.000589`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.4125`, primary_mae `0.026467`, avg `0.004452`, median `0.003148`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.375`, primary_mae `0.042169`, avg `0.007009`, median `0.004801`
- 20d: sample `80`, primary_hit `0.375`, primary_closer `0.2875`, primary_mae `0.073034`, avg `0.01125`, median `0.009008`
- 60d: sample `80`, primary_hit `0.2`, primary_closer `0.3375`, primary_mae `0.072627`, avg `0.053376`, median `0.067412`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.475`, primary_closer `0.425`, primary_mae `0.026953`, avg `-0.001583`, median `0.004385`
- 5d: sample `40`, primary_hit `0.45`, primary_closer `0.475`, primary_mae `0.027919`, avg `0.005386`, median `0.003133`
- 10d: sample `40`, primary_hit `0.375`, primary_closer `0.525`, primary_mae `0.031867`, avg `0.014172`, median `0.005762`
- 20d: sample `40`, primary_hit `0.3`, primary_closer `0.35`, primary_mae `0.064471`, avg `0.023156`, median `0.016216`
- 60d: sample `40`, primary_hit `0.25`, primary_closer `0.4`, primary_mae `0.0823`, avg `0.044432`, median `0.057763`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.55`, primary_closer `0.35`, primary_mae `0.024296`, avg `-0.000357`, median `-0.003186`
- 5d: sample `40`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.025015`, avg `0.003519`, median `0.003216`
- 10d: sample `40`, primary_hit `0.45`, primary_closer `0.225`, primary_mae `0.052471`, avg `-0.000154`, median `0.004567`
- 20d: sample `40`, primary_hit `0.45`, primary_closer `0.225`, primary_mae `0.081597`, avg `-0.000656`, median `0.003537`
- 60d: sample `40`, primary_hit `0.15`, primary_closer `0.275`, primary_mae `0.062955`, avg `0.062319`, median `0.074488`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5125`, primary_closer `0.3875`, primary_mae `0.025625`, avg `-0.00097`, median `-0.000589`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.4125`, primary_mae `0.026467`, avg `0.004452`, median `0.003148`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.375`, primary_mae `0.042169`, avg `0.007009`, median `0.004801`
- 20d: sample `80`, primary_hit `0.375`, primary_closer `0.2875`, primary_mae `0.073034`, avg `0.01125`, median `0.009008`
- 60d: sample `80`, primary_hit `0.2`, primary_closer `0.3375`, primary_mae `0.072627`, avg `0.053376`, median `0.067412`

### flow_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5125`, primary_closer `0.3875`, primary_mae `0.025625`, avg `-0.00097`, median `-0.000589`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.4125`, primary_mae `0.026467`, avg `0.004452`, median `0.003148`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.375`, primary_mae `0.042169`, avg `0.007009`, median `0.004801`
- 20d: sample `80`, primary_hit `0.375`, primary_closer `0.2875`, primary_mae `0.073034`, avg `0.01125`, median `0.009008`
- 60d: sample `80`, primary_hit `0.2`, primary_closer `0.3375`, primary_mae `0.072627`, avg `0.053376`, median `0.067412`

- data_enhancement_question: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
## Guardrails

- Historical replay is research evaluation only and cannot replace daily forward validation.
- Historical replay results must not be described as confirmed alpha.
- Forecast Accuracy Ledger remains immutable; this benchmark does not rewrite forecast_records.csv.
- No buy/sell, entry/exit, PnL, paper trading, or execution recommendation is produced.
- Alpha v1 threshold remains frozen at 0.32534311.
