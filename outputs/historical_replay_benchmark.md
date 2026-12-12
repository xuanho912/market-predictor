# Historical Replay Benchmark

Generated at: `2026-12-12T11:28:04.334778+00:00`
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
- primary_hit_rate: `0.5`
- secondary_hit_rate: `0.5`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.023755`
- secondary_mean_absolute_error: `0.019644`
- primary_error_advantage: `-0.004111`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.026455`
- secondary_mean_absolute_error: `0.02702`
- primary_error_advantage: `0.000565`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.1375`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.03673`
- secondary_mean_absolute_error: `0.029725`
- primary_error_advantage: `-0.007005`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.4`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `-0.2`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.051535`
- secondary_mean_absolute_error: `0.035994`
- primary_error_advantage: `-0.015541`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.2125`
- secondary_hit_rate: `0.7875`
- primary_vs_secondary_accuracy_spread: `-0.575`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.053804`
- secondary_mean_absolute_error: `0.044444`
- primary_error_advantage: `-0.00936`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.018933`, as_primary `0`, as_primary_hit `None`, avg `7.8e-05`, median `0.000524`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.025469`, as_primary `0`, as_primary_hit `None`, avg `0.004333`, median `0.002463`
- 10d: sample `80`, direction_hit `0.5625`, path_mae `0.031155`, as_primary `0`, as_primary_hit `None`, avg `0.007817`, median `0.00541`
- 20d: sample `80`, direction_hit `0.6`, path_mae `0.035689`, as_primary `0`, as_primary_hit `None`, avg `0.011825`, median `0.008737`
- 60d: sample `80`, direction_hit `0.7875`, path_mae `0.043924`, as_primary `0`, as_primary_hit `None`, avg `0.051023`, median `0.061914`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.021237`, as_primary `0`, as_primary_hit `None`, avg `7.8e-05`, median `0.000524`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.030229`, as_primary `0`, as_primary_hit `None`, avg `0.004333`, median `0.002463`
- 10d: sample `80`, direction_hit `0.5625`, path_mae `0.037535`, as_primary `0`, as_primary_hit `None`, avg `0.007817`, median `0.00541`
- 20d: sample `80`, direction_hit `0.6`, path_mae `0.056068`, as_primary `0`, as_primary_hit `None`, avg `0.011825`, median `0.008737`
- 60d: sample `80`, direction_hit `0.7875`, path_mae `0.049249`, as_primary `0`, as_primary_hit `None`, avg `0.051023`, median `0.061914`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.023755`, as_primary `80`, as_primary_hit `0.5`, avg `7.8e-05`, median `0.000524`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.026455`, as_primary `80`, as_primary_hit `0.525`, avg `0.004333`, median `0.002463`
- 10d: sample `80`, direction_hit `0.425`, path_mae `0.03673`, as_primary `80`, as_primary_hit `0.5625`, avg `0.007817`, median `0.00541`
- 20d: sample `80`, direction_hit `0.4`, path_mae `0.051535`, as_primary `80`, as_primary_hit `0.6`, avg `0.011825`, median `0.008737`
- 60d: sample `80`, direction_hit `0.2125`, path_mae `0.053804`, as_primary `80`, as_primary_hit `0.7875`, avg `0.051023`, median `0.061914`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.018908`, as_primary `0`, as_primary_hit `None`, avg `7.8e-05`, median `0.000524`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.02381`, as_primary `0`, as_primary_hit `None`, avg `0.004333`, median `0.002463`
- 10d: sample `80`, direction_hit `0.5625`, path_mae `0.026875`, as_primary `0`, as_primary_hit `None`, avg `0.007817`, median `0.00541`
- 20d: sample `80`, direction_hit `0.6`, path_mae `0.032188`, as_primary `0`, as_primary_hit `None`, avg `0.011825`, median `0.008737`
- 60d: sample `80`, direction_hit `0.7875`, path_mae `0.044462`, as_primary `0`, as_primary_hit `None`, avg `0.051023`, median `0.061914`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.4`, primary_mae `0.023755`, avg `7.8e-05`, median `0.000524`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.026455`, avg `0.004333`, median `0.002463`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.425`, primary_mae `0.03673`, avg `0.007817`, median `0.00541`
- 20d: sample `80`, primary_hit `0.4`, primary_closer `0.35`, primary_mae `0.051535`, avg `0.011825`, median `0.008737`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.053804`, avg `0.051023`, median `0.061914`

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
- 3d: sample `20`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.024895`, avg `0.002474`, median `-6.6e-05`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.6`, primary_mae `0.034251`, avg `0.016652`, median `0.004709`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.25`, primary_mae `0.05971`, avg `0.002274`, median `0.006532`
- 20d: sample `20`, primary_hit `0.65`, primary_closer `0.25`, primary_mae `0.070681`, avg `-0.014274`, median `-0.011214`
- 60d: sample `20`, primary_hit `0.2`, primary_closer `0.45`, primary_mae `0.057095`, avg `0.054019`, median `0.072514`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5`, primary_closer `0.3833`, primary_mae `0.023374`, avg `-0.00072`, median `0.001731`
- 5d: sample `60`, primary_hit `0.5333`, primary_closer `0.4667`, primary_mae `0.023857`, avg `0.000227`, median `-0.002103`
- 10d: sample `60`, primary_hit `0.4167`, primary_closer `0.4833`, primary_mae `0.02907`, avg `0.009665`, median `0.004537`
- 20d: sample `60`, primary_hit `0.3167`, primary_closer `0.3833`, primary_mae `0.045153`, avg `0.020525`, median `0.015354`
- 60d: sample `60`, primary_hit `0.2167`, primary_closer `0.3167`, primary_mae `0.052707`, avg `0.050024`, median `0.061131`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.3833, 'primary_mean_absolute_error': 0.023374, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5333, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.023857, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.4167, 'primary_closer_than_secondary_rate': 0.4833, 'primary_mean_absolute_error': 0.02907, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.3167, 'primary_closer_than_secondary_rate': 0.3833, 'primary_mean_absolute_error': 0.045153, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.2167, 'primary_closer_than_secondary_rate': 0.3167, 'primary_mean_absolute_error': 0.052707, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018908, 'direction_hit_rate': 0.5}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023755, 'direction_hit_rate': 0.5}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.3833, 'primary_mean_absolute_error': 0.023374, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02381, 'direction_hit_rate': 0.525}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030229, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5333, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.023857, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.1375, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026875, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037535, 'direction_hit_rate': 0.5625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.4167, 'primary_closer_than_secondary_rate': 0.4833, 'primary_mean_absolute_error': 0.02907, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': -0.2, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.032188, 'direction_hit_rate': 0.6}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.056068, 'direction_hit_rate': 0.6}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.3167, 'primary_closer_than_secondary_rate': 0.3833, 'primary_mean_absolute_error': 0.045153, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.2125, 'secondary_hit_rate': 0.7875, 'primary_vs_secondary_accuracy_spread': -0.575, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.043924, 'direction_hit_rate': 0.7875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.053804, 'direction_hit_rate': 0.2125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.2167, 'primary_closer_than_secondary_rate': 0.3167, 'primary_mean_absolute_error': 0.052707, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.026931`, avg `-0.002017`, median `0.000795`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.019031`, avg `-0.006261`, median `-0.009908`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.75`, primary_mae `0.024573`, avg `0.008567`, median `0.003623`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.625`, primary_mae `0.031354`, avg `0.017817`, median `0.007363`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.5`, primary_mae `0.020599`, avg `0.076081`, median `0.072173`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.3125`, primary_mae `0.030604`, avg `0.002924`, median `0.006186`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.5625`, primary_mae `0.027659`, avg `0.004728`, median `0.001459`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.5625`, primary_mae `0.034157`, avg `0.01697`, median `0.008316`
- 20d: sample `16`, primary_hit `0.1875`, primary_closer `0.5`, primary_mae `0.042036`, avg `0.029147`, median `0.028667`
- 60d: sample `16`, primary_hit `0.125`, primary_closer `0.4375`, primary_mae `0.026591`, avg `0.060631`, median `0.061131`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.4375`, primary_mae `0.027144`, avg `0.002246`, median `-0.001797`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.625`, primary_mae `0.03357`, avg `0.012424`, median `0.004709`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.3125`, primary_mae `0.056525`, avg `-0.004257`, median `0.001054`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.3125`, primary_mae `0.070387`, avg `-0.015656`, median `-0.013159`
- 60d: sample `16`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.056433`, avg `0.045345`, median `0.05626`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.4`, primary_mae `0.023755`, avg `7.8e-05`, median `0.000524`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.026455`, avg `0.004333`, median `0.002463`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.425`, primary_mae `0.03673`, avg `0.007817`, median `0.00541`
- 20d: sample `80`, primary_hit `0.4`, primary_closer `0.35`, primary_mae `0.051535`, avg `0.011825`, median `0.008737`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.053804`, avg `0.051023`, median `0.061914`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.4`, primary_mae `0.023755`, avg `7.8e-05`, median `0.000524`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.026455`, avg `0.004333`, median `0.002463`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.425`, primary_mae `0.03673`, avg `0.007817`, median `0.00541`
- 20d: sample `80`, primary_hit `0.4`, primary_closer `0.35`, primary_mae `0.051535`, avg `0.011825`, median `0.008737`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.053804`, avg `0.051023`, median `0.061914`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.028664`, avg `0.000224`, median `0.004991`
- 5d: sample `20`, primary_hit `0.55`, primary_closer `0.6`, primary_mae `0.025522`, avg `0.00157`, median `-0.002181`
- 10d: sample `20`, primary_hit `0.35`, primary_closer `0.65`, primary_mae `0.030213`, avg `0.011482`, median `0.005964`
- 20d: sample `20`, primary_hit `0.2`, primary_closer `0.55`, primary_mae `0.038374`, avg `0.025979`, median `0.023949`
- 60d: sample `20`, primary_hit `0.1`, primary_closer `0.4`, primary_mae `0.025324`, avg `0.059359`, median `0.061131`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.55`, primary_closer `0.35`, primary_mae `0.023993`, avg `0.000109`, median `-0.001707`
- 5d: sample `40`, primary_hit `0.475`, primary_closer `0.475`, primary_mae `0.028578`, avg `0.005695`, median `0.002479`
- 10d: sample `40`, primary_hit `0.45`, primary_closer `0.3`, primary_mae `0.044706`, avg `0.005378`, median `0.005177`
- 20d: sample `40`, primary_hit `0.5`, primary_closer `0.275`, primary_mae `0.058049`, avg `0.000936`, median `7.7e-05`
- 60d: sample `40`, primary_hit `0.2`, primary_closer `0.325`, primary_mae `0.061722`, avg `0.055055`, median `0.073009`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.4`, primary_mae `0.023755`, avg `7.8e-05`, median `0.000524`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.026455`, avg `0.004333`, median `0.002463`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.425`, primary_mae `0.03673`, avg `0.007817`, median `0.00541`
- 20d: sample `80`, primary_hit `0.4`, primary_closer `0.35`, primary_mae `0.051535`, avg `0.011825`, median `0.008737`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.053804`, avg `0.051023`, median `0.061914`

### flow_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.4`, primary_mae `0.023755`, avg `7.8e-05`, median `0.000524`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.026455`, avg `0.004333`, median `0.002463`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.425`, primary_mae `0.03673`, avg `0.007817`, median `0.00541`
- 20d: sample `80`, primary_hit `0.4`, primary_closer `0.35`, primary_mae `0.051535`, avg `0.011825`, median `0.008737`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.053804`, avg `0.051023`, median `0.061914`

- data_enhancement_question: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
## Guardrails

- Historical replay is research evaluation only and cannot replace daily forward validation.
- Historical replay results must not be described as confirmed alpha.
- Forecast Accuracy Ledger remains immutable; this benchmark does not rewrite forecast_records.csv.
- No buy/sell, entry/exit, PnL, paper trading, or execution recommendation is produced.
- Alpha v1 threshold remains frozen at 0.32534311.
