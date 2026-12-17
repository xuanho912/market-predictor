# Historical Replay Benchmark

Generated at: `2026-12-17T17:57:51.077293+00:00`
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
- primary_hit_rate: `0.6625`
- secondary_hit_rate: `0.3375`
- primary_vs_secondary_accuracy_spread: `0.325`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.015022`
- secondary_mean_absolute_error: `0.014662`
- primary_error_advantage: `-0.00036`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.6375`
- secondary_hit_rate: `0.3625`
- primary_vs_secondary_accuracy_spread: `0.275`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.020157`
- secondary_mean_absolute_error: `0.017663`
- primary_error_advantage: `-0.002494`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5`
- secondary_hit_rate: `0.5`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.028607`
- secondary_mean_absolute_error: `0.021309`
- primary_error_advantage: `-0.007298`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.3875`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `-0.225`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.060871`
- secondary_mean_absolute_error: `0.043328`
- primary_error_advantage: `-0.017543`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.45`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.35`
- secondary_hit_rate: `0.65`
- primary_vs_secondary_accuracy_spread: `-0.3`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.095644`
- secondary_mean_absolute_error: `0.083319`
- primary_error_advantage: `-0.012325`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.325`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3375`, path_mae `0.014059`, as_primary `0`, as_primary_hit `None`, avg `-0.005496`, median `-0.006321`
- 5d: sample `80`, direction_hit `0.3625`, path_mae `0.01695`, as_primary `0`, as_primary_hit `None`, avg `-0.008739`, median `-0.007723`
- 10d: sample `80`, direction_hit `0.5`, path_mae `0.020789`, as_primary `0`, as_primary_hit `None`, avg `-0.001102`, median `-0.000663`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.037255`, as_primary `0`, as_primary_hit `None`, avg `0.008359`, median `0.015528`
- 60d: sample `80`, direction_hit `0.65`, path_mae `0.073859`, as_primary `0`, as_primary_hit `None`, avg `0.028343`, median `0.06237`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3375`, path_mae `0.014721`, as_primary `0`, as_primary_hit `None`, avg `-0.005496`, median `-0.006321`
- 5d: sample `80`, direction_hit `0.3625`, path_mae `0.017219`, as_primary `0`, as_primary_hit `None`, avg `-0.008739`, median `-0.007723`
- 10d: sample `80`, direction_hit `0.5`, path_mae `0.021308`, as_primary `0`, as_primary_hit `None`, avg `-0.001102`, median `-0.000663`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.05301`, as_primary `0`, as_primary_hit `None`, avg `0.008359`, median `0.015528`
- 60d: sample `80`, direction_hit `0.65`, path_mae `0.087253`, as_primary `0`, as_primary_hit `None`, avg `0.028343`, median `0.06237`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6625`, path_mae `0.015022`, as_primary `80`, as_primary_hit `0.3375`, avg `-0.005496`, median `-0.006321`
- 5d: sample `80`, direction_hit `0.6375`, path_mae `0.020157`, as_primary `80`, as_primary_hit `0.3625`, avg `-0.008739`, median `-0.007723`
- 10d: sample `80`, direction_hit `0.5`, path_mae `0.028607`, as_primary `80`, as_primary_hit `0.5`, avg `-0.001102`, median `-0.000663`
- 20d: sample `80`, direction_hit `0.3875`, path_mae `0.060871`, as_primary `80`, as_primary_hit `0.6125`, avg `0.008359`, median `0.015528`
- 60d: sample `80`, direction_hit `0.35`, path_mae `0.095644`, as_primary `80`, as_primary_hit `0.65`, avg `0.028343`, median `0.06237`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3375`, path_mae `0.013946`, as_primary `0`, as_primary_hit `None`, avg `-0.005496`, median `-0.006321`
- 5d: sample `80`, direction_hit `0.3625`, path_mae `0.016635`, as_primary `0`, as_primary_hit `None`, avg `-0.008739`, median `-0.007723`
- 10d: sample `80`, direction_hit `0.5`, path_mae `0.020595`, as_primary `0`, as_primary_hit `None`, avg `-0.001102`, median `-0.000663`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.037172`, as_primary `0`, as_primary_hit `None`, avg `0.008359`, median `0.015528`
- 60d: sample `80`, direction_hit `0.65`, path_mae `0.075949`, as_primary `0`, as_primary_hit `None`, avg `0.028343`, median `0.06237`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6625`, primary_closer `0.475`, primary_mae `0.015022`, avg `-0.005496`, median `-0.006321`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.425`, primary_mae `0.020157`, avg `-0.008739`, median `-0.007723`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.3875`, primary_mae `0.028607`, avg `-0.001102`, median `-0.000663`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.375`, primary_mae `0.060871`, avg `0.008359`, median `0.015528`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3625`, primary_mae `0.095644`, avg `0.028343`, median `0.06237`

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
- 3d: sample `80`, primary_hit `0.6625`, primary_closer `0.475`, primary_mae `0.015022`, avg `-0.005496`, median `-0.006321`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.425`, primary_mae `0.020157`, avg `-0.008739`, median `-0.007723`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.3875`, primary_mae `0.028607`, avg `-0.001102`, median `-0.000663`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.375`, primary_mae `0.060871`, avg `0.008359`, median `0.015528`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3625`, primary_mae `0.095644`, avg `0.028343`, median `0.06237`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6625, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.015022, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6375, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.020157, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.028607, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.060871, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.095644, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.3375, 'primary_vs_secondary_accuracy_spread': 0.325, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.013946, 'direction_hit_rate': 0.3375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.015022, 'direction_hit_rate': 0.6625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6625, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.015022, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6375, 'secondary_hit_rate': 0.3625, 'primary_vs_secondary_accuracy_spread': 0.275, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.016635, 'direction_hit_rate': 0.3625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020157, 'direction_hit_rate': 0.6375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6375, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.020157, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020595, 'direction_hit_rate': 0.5}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028607, 'direction_hit_rate': 0.5}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.028607, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': -0.225, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037172, 'direction_hit_rate': 0.6125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.060871, 'direction_hit_rate': 0.3875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.060871, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.65, 'primary_vs_secondary_accuracy_spread': -0.3, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.073859, 'direction_hit_rate': 0.65}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.095644, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.095644, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.25`, primary_mae `0.011405`, avg `-0.002398`, median `-0.002042`
- 5d: sample `8`, primary_hit `0.375`, primary_closer `0.125`, primary_mae `0.030847`, avg `0.008374`, median `0.007925`
- 10d: sample `8`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.037539`, avg `0.006459`, median `0.012527`
- 20d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.081069`, avg `0.017494`, median `0.028182`
- 60d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.131578`, avg `0.050645`, median `0.09154`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.6875`, primary_closer `0.5`, primary_mae `0.010583`, avg `-0.004877`, median `-0.005383`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.024115`, avg `-0.006048`, median `-0.002619`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.033422`, avg `-0.004944`, median `-0.00139`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.068911`, avg `-0.00263`, median `-0.006075`
- 60d: sample `16`, primary_hit `0.375`, primary_closer `0.4375`, primary_mae `0.11283`, avg `0.031253`, median `0.065793`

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
- 3d: sample `80`, primary_hit `0.6625`, primary_closer `0.475`, primary_mae `0.015022`, avg `-0.005496`, median `-0.006321`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.425`, primary_mae `0.020157`, avg `-0.008739`, median `-0.007723`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.3875`, primary_mae `0.028607`, avg `-0.001102`, median `-0.000663`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.375`, primary_mae `0.060871`, avg `0.008359`, median `0.015528`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3625`, primary_mae `0.095644`, avg `0.028343`, median `0.06237`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6625`, primary_closer `0.475`, primary_mae `0.015022`, avg `-0.005496`, median `-0.006321`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.425`, primary_mae `0.020157`, avg `-0.008739`, median `-0.007723`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.3875`, primary_mae `0.028607`, avg `-0.001102`, median `-0.000663`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.375`, primary_mae `0.060871`, avg `0.008359`, median `0.015528`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3625`, primary_mae `0.095644`, avg `0.028343`, median `0.06237`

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
- 3d: sample `60`, primary_hit `0.6667`, primary_closer `0.4667`, primary_mae `0.015877`, avg `-0.005523`, median `-0.007617`
- 5d: sample `60`, primary_hit `0.65`, primary_closer `0.4167`, primary_mae `0.01917`, avg `-0.009775`, median `-0.008751`
- 10d: sample `60`, primary_hit `0.5`, primary_closer `0.35`, primary_mae `0.026638`, avg `-0.000407`, median `-0.000663`
- 20d: sample `60`, primary_hit `0.3667`, primary_closer `0.35`, primary_mae `0.056698`, avg `0.009998`, median `0.017568`
- 60d: sample `60`, primary_hit `0.3333`, primary_closer `0.3333`, primary_mae `0.088568`, avg `0.026136`, median `0.061914`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6625`, primary_closer `0.475`, primary_mae `0.015022`, avg `-0.005496`, median `-0.006321`
- 5d: sample `80`, primary_hit `0.6375`, primary_closer `0.425`, primary_mae `0.020157`, avg `-0.008739`, median `-0.007723`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.3875`, primary_mae `0.028607`, avg `-0.001102`, median `-0.000663`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.375`, primary_mae `0.060871`, avg `0.008359`, median `0.015528`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.3625`, primary_mae `0.095644`, avg `0.028343`, median `0.06237`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.6333`, primary_closer `0.4667`, primary_mae `0.01607`, avg `-0.004965`, median `-0.006321`
- 5d: sample `60`, primary_hit `0.5833`, primary_closer `0.3833`, primary_mae `0.023256`, avg `-0.007275`, median `-0.004648`
- 10d: sample `60`, primary_hit `0.5167`, primary_closer `0.35`, primary_mae `0.033964`, avg `-0.000727`, median `-0.001722`
- 20d: sample `60`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.069206`, avg `0.005314`, median `0.013825`
- 60d: sample `60`, primary_hit `0.4167`, primary_closer `0.4167`, primary_mae `0.105532`, avg `0.018142`, median `0.045759`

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
