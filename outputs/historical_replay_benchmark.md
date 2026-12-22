# Historical Replay Benchmark

Generated at: `2026-12-22T19:23:12.719453+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `WEAK`
Overfit warning: `{'level': 'medium', 'reasons': ['high signal confirmation is mixed or not better in historical replay'], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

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
- primary_hit_rate: `0.5`
- secondary_hit_rate: `0.5`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.575`
- primary_mean_absolute_error: `0.019337`
- secondary_mean_absolute_error: `0.021011`
- primary_error_advantage: `0.001674`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.575`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5`
- secondary_hit_rate: `0.5`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.5125`
- primary_mean_absolute_error: `0.023004`
- secondary_mean_absolute_error: `0.027126`
- primary_error_advantage: `0.004122`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5125`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.6`
- secondary_hit_rate: `0.4`
- primary_vs_secondary_accuracy_spread: `0.2`
- primary_closer_than_secondary_rate: `0.6`
- primary_mean_absolute_error: `0.041679`
- secondary_mean_absolute_error: `0.049227`
- primary_error_advantage: `0.007548`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.6`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.077895`
- secondary_mean_absolute_error: `0.077345`
- primary_error_advantage: `-0.00055`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.475`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.098559`
- secondary_mean_absolute_error: `0.095432`
- primary_error_advantage: `-0.003127`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.475`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.018602`, as_primary `0`, as_primary_hit `None`, avg `-0.00303`, median `-4.2e-05`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.021594`, as_primary `0`, as_primary_hit `None`, avg `-0.004859`, median `-0.004193`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.032292`, as_primary `0`, as_primary_hit `None`, avg `-0.006587`, median `-0.01303`
- 20d: sample `80`, direction_hit `0.5375`, path_mae `0.050412`, as_primary `0`, as_primary_hit `None`, avg `-0.000893`, median `0.00878`
- 60d: sample `80`, direction_hit `0.55`, path_mae `0.072393`, as_primary `0`, as_primary_hit `None`, avg `0.011909`, median `0.017924`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.019922`, as_primary `20`, as_primary_hit `0.5`, avg `-0.00303`, median `-4.2e-05`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.026013`, as_primary `20`, as_primary_hit `0.35`, avg `-0.004859`, median `-0.004193`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.046628`, as_primary `20`, as_primary_hit `0.4`, avg `-0.006587`, median `-0.01303`
- 20d: sample `80`, direction_hit `0.5375`, path_mae `0.072758`, as_primary `20`, as_primary_hit `0.5`, avg `-0.000893`, median `0.00878`
- 60d: sample `80`, direction_hit `0.55`, path_mae `0.098625`, as_primary `20`, as_primary_hit `0.45`, avg `0.011909`, median `0.017924`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.020426`, as_primary `60`, as_primary_hit `0.5`, avg `-0.00303`, median `-4.2e-05`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.024117`, as_primary `60`, as_primary_hit `0.45`, avg `-0.004859`, median `-0.004193`
- 10d: sample `80`, direction_hit `0.65`, path_mae `0.044278`, as_primary `60`, as_primary_hit `0.3333`, avg `-0.006587`, median `-0.01303`
- 20d: sample `80`, direction_hit `0.4625`, path_mae `0.082482`, as_primary `60`, as_primary_hit `0.55`, avg `-0.000893`, median `0.00878`
- 60d: sample `80`, direction_hit `0.45`, path_mae `0.095366`, as_primary `60`, as_primary_hit `0.5833`, avg `0.011909`, median `0.017924`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5`, path_mae `0.01749`, as_primary `0`, as_primary_hit `None`, avg `-0.00303`, median `-4.2e-05`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.019481`, as_primary `0`, as_primary_hit `None`, avg `-0.004859`, median `-0.004193`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.029773`, as_primary `0`, as_primary_hit `None`, avg `-0.006587`, median `-0.01303`
- 20d: sample `80`, direction_hit `0.5375`, path_mae `0.048881`, as_primary `0`, as_primary_hit `None`, avg `-0.000893`, median `0.00878`
- 60d: sample `80`, direction_hit `0.55`, path_mae `0.069417`, as_primary `0`, as_primary_hit `None`, avg `0.011909`, median `0.017924`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.019337`, avg `-0.00303`, median `-4.2e-05`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.5125`, primary_mae `0.023004`, avg `-0.004859`, median `-0.004193`
- 10d: sample `80`, primary_hit `0.6`, primary_closer `0.6`, primary_mae `0.041679`, avg `-0.006587`, median `-0.01303`
- 20d: sample `80`, primary_hit `0.4625`, primary_closer `0.475`, primary_mae `0.077895`, avg `-0.000893`, median `0.00878`
- 60d: sample `80`, primary_hit `0.425`, primary_closer `0.475`, primary_mae `0.098559`, avg `0.011909`, median `0.017924`

## Predictor Performance

### bounce_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5167`, primary_closer `0.5667`, primary_mae `0.01692`, avg `-0.003961`, median `-0.000816`
- 5d: sample `60`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.02013`, avg `-0.006798`, median `-0.004648`
- 10d: sample `60`, primary_hit `0.65`, primary_closer `0.6167`, primary_mae `0.031198`, avg `-0.010477`, median `-0.014953`
- 20d: sample `60`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.067047`, avg `-0.011014`, median `0.002609`
- 60d: sample `60`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.076035`, avg `0.001648`, median `-0.008887`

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
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.6`, primary_mae `0.026589`, avg `-0.000237`, median `0.00309`
- 5d: sample `20`, primary_hit `0.5`, primary_closer `0.7`, primary_mae `0.031626`, avg `0.000959`, median `-0.000554`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.55`, primary_mae `0.073123`, avg `0.005082`, median `0.011033`
- 20d: sample `20`, primary_hit `0.35`, primary_closer `0.55`, primary_mae `0.110438`, avg `0.029469`, median `0.021625`
- 60d: sample `20`, primary_hit `0.2`, primary_closer `0.4`, primary_mae `0.166131`, avg `0.042689`, median `0.065181`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5167, 'primary_closer_than_secondary_rate': 0.5667, 'primary_mean_absolute_error': 0.01692, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.02013, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.6167, 'primary_mean_absolute_error': 0.031198, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.067047, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.076035, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.575, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01749, 'direction_hit_rate': 0.5}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020426, 'direction_hit_rate': 0.5}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5167, 'primary_closer_than_secondary_rate': 0.5667, 'primary_mean_absolute_error': 0.01692, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.5125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019481, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026013, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.02013, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.4, 'primary_vs_secondary_accuracy_spread': 0.2, 'primary_closer_than_secondary_rate': 0.6, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029773, 'direction_hit_rate': 0.35}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046628, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.6167, 'primary_mean_absolute_error': 0.031198, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048881, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.082482, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.067047, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.069417, 'direction_hit_rate': 0.55}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.098625, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.076035, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.024306`, avg `-0.002335`, median `-0.003912`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.035222`, avg `4.1e-05`, median `-0.002011`
- 10d: sample `8`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.038196`, avg `0.003756`, median `-0.01057`
- 20d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.082115`, avg `0.015217`, median `0.019745`
- 60d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.102051`, avg `0.013132`, median `0.004851`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.024347`, avg `-0.003085`, median `-0.003912`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.375`, primary_mae `0.03072`, avg `-0.005402`, median `-0.004713`
- 10d: sample `16`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.03134`, avg `-0.004969`, median `-0.013277`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.375`, primary_mae `0.075085`, avg `0.008188`, median `0.016513`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.097953`, avg `0.01074`, median `-0.004019`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.024347`, avg `-0.003085`, median `-0.003912`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.375`, primary_mae `0.03072`, avg `-0.005402`, median `-0.004713`
- 10d: sample `16`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.03134`, avg `-0.004969`, median `-0.013277`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.375`, primary_mae `0.075085`, avg `0.008188`, median `0.016513`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.097953`, avg `0.01074`, median `-0.004019`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.019337`, avg `-0.00303`, median `-4.2e-05`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.5125`, primary_mae `0.023004`, avg `-0.004859`, median `-0.004193`
- 10d: sample `80`, primary_hit `0.6`, primary_closer `0.6`, primary_mae `0.041679`, avg `-0.006587`, median `-0.01303`
- 20d: sample `80`, primary_hit `0.4625`, primary_closer `0.475`, primary_mae `0.077895`, avg `-0.000893`, median `0.00878`
- 60d: sample `80`, primary_hit `0.425`, primary_closer `0.475`, primary_mae `0.098559`, avg `0.011909`, median `0.017924`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.019337`, avg `-0.00303`, median `-4.2e-05`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.5125`, primary_mae `0.023004`, avg `-0.004859`, median `-0.004193`
- 10d: sample `80`, primary_hit `0.6`, primary_closer `0.6`, primary_mae `0.041679`, avg `-0.006587`, median `-0.01303`
- 20d: sample `80`, primary_hit `0.4625`, primary_closer `0.475`, primary_mae `0.077895`, avg `-0.000893`, median `0.00878`
- 60d: sample `80`, primary_hit `0.425`, primary_closer `0.475`, primary_mae `0.098559`, avg `0.011909`, median `0.017924`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5167`, primary_closer `0.5667`, primary_mae `0.01692`, avg `-0.003961`, median `-0.000816`
- 5d: sample `60`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.02013`, avg `-0.006798`, median `-0.004648`
- 10d: sample `60`, primary_hit `0.65`, primary_closer `0.6167`, primary_mae `0.031198`, avg `-0.010477`, median `-0.014953`
- 20d: sample `60`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.067047`, avg `-0.011014`, median `0.002609`
- 60d: sample `60`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.076035`, avg `0.001648`, median `-0.008887`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.6`, primary_mae `0.026589`, avg `-0.000237`, median `0.00309`
- 5d: sample `20`, primary_hit `0.5`, primary_closer `0.7`, primary_mae `0.031626`, avg `0.000959`, median `-0.000554`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.55`, primary_mae `0.073123`, avg `0.005082`, median `0.011033`
- 20d: sample `20`, primary_hit `0.35`, primary_closer `0.55`, primary_mae `0.110438`, avg `0.029469`, median `0.021625`
- 60d: sample `20`, primary_hit `0.2`, primary_closer `0.4`, primary_mae `0.166131`, avg `0.042689`, median `0.065181`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.019337`, avg `-0.00303`, median `-4.2e-05`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.5125`, primary_mae `0.023004`, avg `-0.004859`, median `-0.004193`
- 10d: sample `80`, primary_hit `0.6`, primary_closer `0.6`, primary_mae `0.041679`, avg `-0.006587`, median `-0.01303`
- 20d: sample `80`, primary_hit `0.4625`, primary_closer `0.475`, primary_mae `0.077895`, avg `-0.000893`, median `0.00878`
- 60d: sample `80`, primary_hit `0.425`, primary_closer `0.475`, primary_mae `0.098559`, avg `0.011909`, median `0.017924`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.019337`, avg `-0.00303`, median `-4.2e-05`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.5125`, primary_mae `0.023004`, avg `-0.004859`, median `-0.004193`
- 10d: sample `80`, primary_hit `0.6`, primary_closer `0.6`, primary_mae `0.041679`, avg `-0.006587`, median `-0.01303`
- 20d: sample `80`, primary_hit `0.4625`, primary_closer `0.475`, primary_mae `0.077895`, avg `-0.000893`, median `0.00878`
- 60d: sample `80`, primary_hit `0.425`, primary_closer `0.475`, primary_mae `0.098559`, avg `0.011909`, median `0.017924`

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
