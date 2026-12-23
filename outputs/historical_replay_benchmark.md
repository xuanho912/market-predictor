# Historical Replay Benchmark

Generated at: `2026-12-23T19:03:40.970529+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `WEAK`
Overfit warning: `{'level': 'medium', 'reasons': ['primary path is not closer than secondary path on most horizons', 'high signal confirmation is mixed or not better in historical replay'], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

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
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.5125`
- primary_mean_absolute_error: `0.020252`
- secondary_mean_absolute_error: `0.018495`
- primary_error_advantage: `-0.001757`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5125`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5875`
- secondary_hit_rate: `0.4125`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.028103`
- secondary_mean_absolute_error: `0.024419`
- primary_error_advantage: `-0.003684`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.475`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.043909`
- secondary_mean_absolute_error: `0.045645`
- primary_error_advantage: `0.001736`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4625`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.45`
- primary_vs_secondary_accuracy_spread: `0.1`
- primary_closer_than_secondary_rate: `0.5125`
- primary_mean_absolute_error: `0.079301`
- secondary_mean_absolute_error: `0.079574`
- primary_error_advantage: `0.000273`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5125`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.102964`
- secondary_mean_absolute_error: `0.098176`
- primary_error_advantage: `-0.004788`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4875`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.018328`, as_primary `0`, as_primary_hit `None`, avg `-0.00199`, median `-0.001483`
- 5d: sample `80`, direction_hit `0.4875`, path_mae `0.021655`, as_primary `0`, as_primary_hit `None`, avg `-0.002776`, median `-0.002161`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.032383`, as_primary `0`, as_primary_hit `None`, avg `-0.005306`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.051354`, as_primary `0`, as_primary_hit `None`, avg `-0.003259`, median `0.006707`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.07493`, as_primary `0`, as_primary_hit `None`, avg `0.003618`, median `0.00409`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.020151`, as_primary `60`, as_primary_hit `0.5167`, avg `-0.00199`, median `-0.001483`
- 5d: sample `80`, direction_hit `0.4875`, path_mae `0.027527`, as_primary `60`, as_primary_hit `0.55`, avg `-0.002776`, median `-0.002161`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.046982`, as_primary `60`, as_primary_hit `0.3667`, avg `-0.005306`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.077227`, as_primary `60`, as_primary_hit `0.55`, avg `-0.003259`, median `0.006707`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.10653`, as_primary `60`, as_primary_hit `0.55`, avg `0.003618`, median `0.00409`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.018596`, as_primary `20`, as_primary_hit `0.4`, avg `-0.00199`, median `-0.001483`
- 5d: sample `80`, direction_hit `0.5125`, path_mae `0.024995`, as_primary `20`, as_primary_hit `0.3`, avg `-0.002776`, median `-0.002161`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.042572`, as_primary `20`, as_primary_hit `0.35`, avg `-0.005306`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.081649`, as_primary `20`, as_primary_hit `0.45`, avg `-0.003259`, median `0.006707`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.09461`, as_primary `20`, as_primary_hit `0.4`, avg `0.003618`, median `0.00409`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.017228`, as_primary `0`, as_primary_hit `None`, avg `-0.00199`, median `-0.001483`
- 5d: sample `80`, direction_hit `0.4875`, path_mae `0.02057`, as_primary `0`, as_primary_hit `None`, avg `-0.002776`, median `-0.002161`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.030211`, as_primary `0`, as_primary_hit `None`, avg `-0.005306`, median `-0.010483`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.048547`, as_primary `0`, as_primary_hit `None`, avg `-0.003259`, median `0.006707`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.069665`, as_primary `0`, as_primary_hit `None`, avg `0.003618`, median `0.00409`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5375`, primary_closer `0.5125`, primary_mae `0.020252`, avg `-0.00199`, median `-0.001483`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.475`, primary_mae `0.028103`, avg `-0.002776`, median `-0.002161`
- 10d: sample `80`, primary_hit `0.4375`, primary_closer `0.4625`, primary_mae `0.043909`, avg `-0.005306`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.5125`, primary_mae `0.079301`, avg `-0.003259`, median `0.006707`
- 60d: sample `80`, primary_hit `0.5625`, primary_closer `0.4875`, primary_mae `0.102964`, avg `0.003618`, median `0.00409`

## Predictor Performance

### bounce_predictor
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5375`, primary_closer `0.5125`, primary_mae `0.020252`, avg `-0.00199`, median `-0.001483`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.475`, primary_mae `0.028103`, avg `-0.002776`, median `-0.002161`
- 10d: sample `80`, primary_hit `0.4375`, primary_closer `0.4625`, primary_mae `0.043909`, avg `-0.005306`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.5125`, primary_mae `0.079301`, avg `-0.003259`, median `0.006707`
- 60d: sample `80`, primary_hit `0.5625`, primary_closer `0.4875`, primary_mae `0.102964`, avg `0.003618`, median `0.00409`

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
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5375, 'primary_closer_than_secondary_rate': 0.5125, 'primary_mean_absolute_error': 0.020252, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.028103, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.043909, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 80, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.5125, 'primary_mean_absolute_error': 0.079301, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5625, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.102964, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.5125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017228, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020151, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5375, 'primary_closer_than_secondary_rate': 0.5125, 'primary_mean_absolute_error': 0.020252, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02057, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027527, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.028103, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030211, 'direction_hit_rate': 0.3625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046982, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.043909, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_vs_secondary_accuracy_spread': 0.1, 'primary_closer_than_secondary_rate': 0.5125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048547, 'direction_hit_rate': 0.525}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.081649, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 80, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.5125, 'primary_mean_absolute_error': 0.079301, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.069665, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.10653, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5625, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.102964, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.015913`, avg `-0.002589`, median `-0.003912`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.016148`, avg `0.002204`, median `-0.002011`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.032694`, avg `0.002367`, median `-0.016124`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.058397`, avg `0.008512`, median `0.017805`
- 60d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.117427`, avg `-0.008723`, median `-0.02547`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.01604`, avg `-0.00267`, median `-0.003912`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.625`, primary_mae `0.018097`, avg `-0.005106`, median `-0.003481`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.3125`, primary_mae `0.032317`, avg `-0.002368`, median `-0.010944`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.061882`, avg `0.003356`, median `0.016513`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.115395`, avg `-0.000985`, median `-0.012556`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.01604`, avg `-0.00267`, median `-0.003912`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.625`, primary_mae `0.018097`, avg `-0.005106`, median `-0.003481`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.3125`, primary_mae `0.032317`, avg `-0.002368`, median `-0.010944`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.061882`, avg `0.003356`, median `0.016513`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.115395`, avg `-0.000985`, median `-0.012556`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5375`, primary_closer `0.5125`, primary_mae `0.020252`, avg `-0.00199`, median `-0.001483`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.475`, primary_mae `0.028103`, avg `-0.002776`, median `-0.002161`
- 10d: sample `80`, primary_hit `0.4375`, primary_closer `0.4625`, primary_mae `0.043909`, avg `-0.005306`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.5125`, primary_mae `0.079301`, avg `-0.003259`, median `0.006707`
- 60d: sample `80`, primary_hit `0.5625`, primary_closer `0.4875`, primary_mae `0.102964`, avg `0.003618`, median `0.00409`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5375`, primary_closer `0.5125`, primary_mae `0.020252`, avg `-0.00199`, median `-0.001483`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.475`, primary_mae `0.028103`, avg `-0.002776`, median `-0.002161`
- 10d: sample `80`, primary_hit `0.4375`, primary_closer `0.4625`, primary_mae `0.043909`, avg `-0.005306`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.5125`, primary_mae `0.079301`, avg `-0.003259`, median `0.006707`
- 60d: sample `80`, primary_hit `0.5625`, primary_closer `0.4875`, primary_mae `0.102964`, avg `0.003618`, median `0.00409`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5167`, primary_closer `0.5667`, primary_mae `0.016251`, avg `-0.003321`, median `-0.003189`
- 5d: sample `60`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.020547`, avg `-0.004265`, median `-0.002989`
- 10d: sample `60`, primary_hit `0.4`, primary_closer `0.4333`, primary_mae `0.031806`, avg `-0.008609`, median `-0.01285`
- 20d: sample `60`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.064183`, avg `-0.009935`, median `0.003942`
- 60d: sample `60`, primary_hit `0.5`, primary_closer `0.4667`, primary_mae `0.086741`, avg `-0.00919`, median `-0.015624`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.6`, primary_closer `0.35`, primary_mae `0.032253`, avg `0.002004`, median `0.005095`
- 5d: sample `20`, primary_hit `0.55`, primary_closer `0.4`, primary_mae `0.050773`, avg `0.001691`, median `0.006343`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.080218`, avg `0.004603`, median `0.008953`
- 20d: sample `20`, primary_hit `0.55`, primary_closer `0.4`, primary_mae `0.124656`, avg `0.01677`, median `0.009573`
- 60d: sample `20`, primary_hit `0.75`, primary_closer `0.55`, primary_mae `0.151631`, avg `0.04204`, median `0.061283`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5375`, primary_closer `0.5125`, primary_mae `0.020252`, avg `-0.00199`, median `-0.001483`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.475`, primary_mae `0.028103`, avg `-0.002776`, median `-0.002161`
- 10d: sample `80`, primary_hit `0.4375`, primary_closer `0.4625`, primary_mae `0.043909`, avg `-0.005306`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.5125`, primary_mae `0.079301`, avg `-0.003259`, median `0.006707`
- 60d: sample `80`, primary_hit `0.5625`, primary_closer `0.4875`, primary_mae `0.102964`, avg `0.003618`, median `0.00409`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5375`, primary_closer `0.5125`, primary_mae `0.020252`, avg `-0.00199`, median `-0.001483`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.475`, primary_mae `0.028103`, avg `-0.002776`, median `-0.002161`
- 10d: sample `80`, primary_hit `0.4375`, primary_closer `0.4625`, primary_mae `0.043909`, avg `-0.005306`, median `-0.010483`
- 20d: sample `80`, primary_hit `0.55`, primary_closer `0.5125`, primary_mae `0.079301`, avg `-0.003259`, median `0.006707`
- 60d: sample `80`, primary_hit `0.5625`, primary_closer `0.4875`, primary_mae `0.102964`, avg `0.003618`, median `0.00409`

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
