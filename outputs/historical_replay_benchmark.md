# Historical Replay Benchmark

Generated at: `2026-12-19T01:59:00.584541+00:00`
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
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.023283`
- secondary_mean_absolute_error: `0.018812`
- primary_error_advantage: `-0.004471`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4375`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4125`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.030395`
- secondary_mean_absolute_error: `0.024886`
- primary_error_advantage: `-0.005509`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.055075`
- secondary_mean_absolute_error: `0.045782`
- primary_error_advantage: `-0.009293`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4375`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.070403`
- secondary_mean_absolute_error: `0.062756`
- primary_error_advantage: `-0.007647`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.675`
- primary_vs_secondary_accuracy_spread: `-0.225`
- primary_closer_than_secondary_rate: `0.5125`
- primary_mean_absolute_error: `0.05301`
- secondary_mean_absolute_error: `0.056498`
- primary_error_advantage: `0.003488`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5125`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6625`, path_mae `0.0173`, as_primary `0`, as_primary_hit `None`, avg `0.007219`, median `0.011719`
- 5d: sample `80`, direction_hit `0.6375`, path_mae `0.021715`, as_primary `0`, as_primary_hit `None`, avg `0.008777`, median `0.009975`
- 10d: sample `80`, direction_hit `0.625`, path_mae `0.035438`, as_primary `0`, as_primary_hit `None`, avg `0.011253`, median `0.020418`
- 20d: sample `80`, direction_hit `0.75`, path_mae `0.046976`, as_primary `0`, as_primary_hit `None`, avg `0.031601`, median `0.034974`
- 60d: sample `80`, direction_hit `0.9`, path_mae `0.044105`, as_primary `0`, as_primary_hit `None`, avg `0.083653`, median `0.093218`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6625`, path_mae `0.019948`, as_primary `40`, as_primary_hit `0.6`, avg `0.007219`, median `0.011719`
- 5d: sample `80`, direction_hit `0.6375`, path_mae `0.025768`, as_primary `40`, as_primary_hit `0.55`, avg `0.008777`, median `0.009975`
- 10d: sample `80`, direction_hit `0.625`, path_mae `0.045307`, as_primary `40`, as_primary_hit `0.6`, avg `0.011253`, median `0.020418`
- 20d: sample `80`, direction_hit `0.75`, path_mae `0.060215`, as_primary `40`, as_primary_hit `0.7`, avg `0.031601`, median `0.034974`
- 60d: sample `80`, direction_hit `0.9`, path_mae `0.054902`, as_primary `40`, as_primary_hit `0.85`, avg `0.083653`, median `0.093218`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3375`, path_mae `0.022659`, as_primary `40`, as_primary_hit `0.725`, avg `0.007219`, median `0.011719`
- 5d: sample `80`, direction_hit `0.3625`, path_mae `0.029986`, as_primary `40`, as_primary_hit `0.725`, avg `0.008777`, median `0.009975`
- 10d: sample `80`, direction_hit `0.375`, path_mae `0.058114`, as_primary `40`, as_primary_hit `0.65`, avg `0.011253`, median `0.020418`
- 20d: sample `80`, direction_hit `0.25`, path_mae `0.077441`, as_primary `40`, as_primary_hit `0.8`, avg `0.031601`, median `0.034974`
- 60d: sample `80`, direction_hit `0.1`, path_mae `0.062833`, as_primary `40`, as_primary_hit `0.95`, avg `0.083653`, median `0.093218`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6625`, path_mae `0.017401`, as_primary `0`, as_primary_hit `None`, avg `0.007219`, median `0.011719`
- 5d: sample `80`, direction_hit `0.6375`, path_mae `0.021605`, as_primary `0`, as_primary_hit `None`, avg `0.008777`, median `0.009975`
- 10d: sample `80`, direction_hit `0.625`, path_mae `0.035964`, as_primary `0`, as_primary_hit `None`, avg `0.011253`, median `0.020418`
- 20d: sample `80`, direction_hit `0.75`, path_mae `0.044868`, as_primary `0`, as_primary_hit `None`, avg `0.031601`, median `0.034974`
- 60d: sample `80`, direction_hit `0.9`, path_mae `0.044511`, as_primary `0`, as_primary_hit `None`, avg `0.083653`, median `0.093218`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.4333`, primary_closer `0.45`, primary_mae `0.020918`, avg `0.010965`, median `0.012678`
- 5d: sample `60`, primary_hit `0.4167`, primary_closer `0.4167`, primary_mae `0.030199`, avg `0.013254`, median `0.013403`
- 10d: sample `60`, primary_hit `0.45`, primary_closer `0.4667`, primary_mae `0.058337`, avg `0.013322`, median `0.020752`
- 20d: sample `60`, primary_hit `0.4`, primary_closer `0.55`, primary_mae `0.070404`, avg `0.038074`, median `0.037354`
- 60d: sample `60`, primary_hit `0.35`, primary_closer `0.5333`, primary_mae `0.04275`, avg `0.096733`, median `0.096822`

### STRONG_EDGE
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.030381`, avg `-0.00402`, median `-0.008143`
- 5d: sample `20`, primary_hit `0.4`, primary_closer `0.35`, primary_mae `0.030982`, avg `-0.004653`, median `-0.009887`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.35`, primary_mae `0.045288`, avg `0.005043`, median `0.010301`
- 20d: sample `20`, primary_hit `0.6`, primary_closer `0.35`, primary_mae `0.0704`, avg `0.012184`, median `0.007177`
- 60d: sample `20`, primary_hit `0.75`, primary_closer `0.45`, primary_mae `0.083789`, avg `0.04441`, median `0.069591`

## Predictor Performance

### bounce_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.75`, primary_closer `0.55`, primary_mae `0.013562`, avg `0.01093`, median `0.01387`
- 5d: sample `20`, primary_hit `0.7`, primary_closer `0.5`, primary_mae `0.022467`, avg `0.012168`, median `0.012047`
- 10d: sample `20`, primary_hit `0.65`, primary_closer `0.6`, primary_mae `0.041274`, avg `0.007492`, median `0.017166`
- 20d: sample `20`, primary_hit `0.8`, primary_closer `0.75`, primary_mae `0.047212`, avg `0.036915`, median `0.050926`
- 60d: sample `20`, primary_hit `0.95`, primary_closer `0.6`, primary_mae `0.029057`, avg `0.094246`, median `0.096338`

### downside_continuation_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### trend_reversal_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.030381`, avg `-0.00402`, median `-0.008143`
- 5d: sample `20`, primary_hit `0.4`, primary_closer `0.35`, primary_mae `0.030982`, avg `-0.004653`, median `-0.009887`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.35`, primary_mae `0.045288`, avg `0.005043`, median `0.010301`
- 20d: sample `20`, primary_hit `0.6`, primary_closer `0.35`, primary_mae `0.0704`, avg `0.012184`, median `0.007177`
- 60d: sample `20`, primary_hit `0.75`, primary_closer `0.45`, primary_mae `0.083789`, avg `0.04441`, median `0.069591`

### risk_expansion_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.275`, primary_closer `0.4`, primary_mae `0.024595`, avg `0.010982`, median `0.012133`
- 5d: sample `40`, primary_hit `0.275`, primary_closer `0.375`, primary_mae `0.034065`, avg `0.013797`, median `0.013945`
- 10d: sample `40`, primary_hit `0.35`, primary_closer `0.4`, primary_mae `0.066868`, avg `0.016238`, median `0.022101`
- 20d: sample `40`, primary_hit `0.2`, primary_closer `0.45`, primary_mae `0.082`, avg `0.038653`, median `0.034974`
- 60d: sample `40`, primary_hit `0.05`, primary_closer `0.5`, primary_mae `0.049597`, avg `0.097977`, median `0.097779`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.013562, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.022467, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.041274, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.75, 'primary_mean_absolute_error': 0.047212, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.95, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.029057, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.0173, 'direction_hit_rate': 0.6625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.022659, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.013562, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021605, 'direction_hit_rate': 0.6375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029986, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.022467, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.035438, 'direction_hit_rate': 0.625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.058114, 'direction_hit_rate': 0.375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.041274, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.044868, 'direction_hit_rate': 0.75}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.077441, 'direction_hit_rate': 0.25}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.75, 'primary_mean_absolute_error': 0.047212, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.675, 'primary_vs_secondary_accuracy_spread': -0.225, 'primary_closer_than_secondary_rate': 0.5125, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.044105, 'direction_hit_rate': 0.9}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.062833, 'direction_hit_rate': 0.1}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.95, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.029057, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.015395`, avg `0.012287`, median `0.021989`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.020712`, avg `0.017124`, median `0.026166`
- 10d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.02643`, avg `0.02662`, median `0.033393`
- 20d: sample `8`, primary_hit `1.0`, primary_closer `1.0`, primary_mae `0.017032`, avg `0.068245`, median `0.076146`
- 60d: sample `8`, primary_hit `1.0`, primary_closer `0.75`, primary_mae `0.021979`, avg `0.104954`, median `0.098383`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.01356`, avg `0.01223`, median `0.016278`
- 5d: sample `16`, primary_hit `0.75`, primary_closer `0.5625`, primary_mae `0.021706`, avg `0.014965`, median `0.017098`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.5625`, primary_mae `0.041391`, avg `0.008831`, median `0.019404`
- 20d: sample `16`, primary_hit `0.8125`, primary_closer `0.75`, primary_mae `0.048307`, avg `0.03612`, median `0.050926`
- 60d: sample `16`, primary_hit `0.9375`, primary_closer `0.5625`, primary_mae `0.031836`, avg `0.090345`, median `0.093013`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.1875`, primary_closer `0.25`, primary_mae `0.035319`, avg `0.018429`, median `0.027825`
- 5d: sample `16`, primary_hit `0.1875`, primary_closer `0.3125`, primary_mae `0.045547`, avg `0.02388`, median `0.035753`
- 10d: sample `16`, primary_hit `0.1875`, primary_closer `0.375`, primary_mae `0.088355`, avg `0.039311`, median `0.060085`
- 20d: sample `16`, primary_hit `0.125`, primary_closer `0.5625`, primary_mae `0.089767`, avg `0.075893`, median `0.069859`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.5625`, primary_mae `0.061818`, avg `0.141975`, median `0.144066`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.023283`, avg `0.007219`, median `0.011719`
- 5d: sample `80`, primary_hit `0.4125`, primary_closer `0.4`, primary_mae `0.030395`, avg `0.008777`, median `0.009975`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.4375`, primary_mae `0.055075`, avg `0.011253`, median `0.020418`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.070403`, avg `0.031601`, median `0.034974`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.5125`, primary_mae `0.05301`, avg `0.083653`, median `0.093218`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.023283`, avg `0.007219`, median `0.011719`
- 5d: sample `80`, primary_hit `0.4125`, primary_closer `0.4`, primary_mae `0.030395`, avg `0.008777`, median `0.009975`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.4375`, primary_mae `0.055075`, avg `0.011253`, median `0.020418`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.070403`, avg `0.031601`, median `0.034974`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.5125`, primary_mae `0.05301`, avg `0.083653`, median `0.093218`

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
- 3d: sample `60`, primary_hit `0.4333`, primary_closer `0.45`, primary_mae `0.020918`, avg `0.010965`, median `0.012678`
- 5d: sample `60`, primary_hit `0.4167`, primary_closer `0.4167`, primary_mae `0.030199`, avg `0.013254`, median `0.013403`
- 10d: sample `60`, primary_hit `0.45`, primary_closer `0.4667`, primary_mae `0.058337`, avg `0.013322`, median `0.020752`
- 20d: sample `60`, primary_hit `0.4`, primary_closer `0.55`, primary_mae `0.070404`, avg `0.038074`, median `0.037354`
- 60d: sample `60`, primary_hit `0.35`, primary_closer `0.5333`, primary_mae `0.04275`, avg `0.096733`, median `0.096822`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.023283`, avg `0.007219`, median `0.011719`
- 5d: sample `80`, primary_hit `0.4125`, primary_closer `0.4`, primary_mae `0.030395`, avg `0.008777`, median `0.009975`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.4375`, primary_mae `0.055075`, avg `0.011253`, median `0.020418`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.070403`, avg `0.031601`, median `0.034974`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.5125`, primary_mae `0.05301`, avg `0.083653`, median `0.093218`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.023283`, avg `0.007219`, median `0.011719`
- 5d: sample `80`, primary_hit `0.4125`, primary_closer `0.4`, primary_mae `0.030395`, avg `0.008777`, median `0.009975`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.4375`, primary_mae `0.055075`, avg `0.011253`, median `0.020418`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.070403`, avg `0.031601`, median `0.034974`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.5125`, primary_mae `0.05301`, avg `0.083653`, median `0.093218`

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
