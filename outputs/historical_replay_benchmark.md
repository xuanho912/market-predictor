# Historical Replay Benchmark

Generated at: `2026-12-25T00:28:54.710607+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `PROMISING`
Overfit warning: `{'level': 'low', 'reasons': [], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

> Historical replay is only a research benchmark. It is not forward validation and does not confirm alpha.

## Core Questions

- primary_scenario_beats_secondary: `yes_historical_replay`
- moderate_or_strong_edge_beats_no_edge: `insufficient_comparison_samples`
- signal_confirmation_high_samples_more_accurate: `historical_replay_supportive_but_not_forward_validated`
- data_enhancement_improves_prediction_quality: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
- forward_validation_required: `yes_daily_forward_validation_remains_decisive`

## Primary vs Secondary Scenario

### 3d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.014902`
- secondary_mean_absolute_error: `0.018151`
- primary_error_advantage: `0.003249`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.6125`
- primary_mean_absolute_error: `0.021943`
- secondary_mean_absolute_error: `0.029106`
- primary_error_advantage: `0.007163`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.039036`
- secondary_mean_absolute_error: `0.040188`
- primary_error_advantage: `0.001152`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.6`
- primary_mean_absolute_error: `0.067993`
- secondary_mean_absolute_error: `0.080538`
- primary_error_advantage: `0.012545`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.108918`
- secondary_mean_absolute_error: `0.098321`
- primary_error_advantage: `-0.010597`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.45`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.01445`, as_primary `0`, as_primary_hit `None`, avg `-0.0024`, median `-0.000773`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.020978`, as_primary `0`, as_primary_hit `None`, avg `-0.005983`, median `-0.00069`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.025042`, as_primary `0`, as_primary_hit `None`, avg `-0.009562`, median `-0.010971`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.042504`, as_primary `0`, as_primary_hit `None`, avg `-0.013889`, median `-0.001434`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.071437`, as_primary `0`, as_primary_hit `None`, avg `-0.020356`, median `-0.013644`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.015297`, as_primary `40`, as_primary_hit `0.55`, avg `-0.0024`, median `-0.000773`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.025339`, as_primary `40`, as_primary_hit `0.575`, avg `-0.005983`, median `-0.00069`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.040015`, as_primary `40`, as_primary_hit `0.375`, avg `-0.009562`, median `-0.010971`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.07018`, as_primary `40`, as_primary_hit `0.55`, avg `-0.013889`, median `-0.001434`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.104686`, as_primary `40`, as_primary_hit `0.5`, avg `-0.020356`, median `-0.013644`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.017757`, as_primary `40`, as_primary_hit `0.425`, avg `-0.0024`, median `-0.000773`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.02571`, as_primary `40`, as_primary_hit `0.425`, avg `-0.005983`, median `-0.00069`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.039209`, as_primary `40`, as_primary_hit `0.35`, avg `-0.009562`, median `-0.010971`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.07835`, as_primary `40`, as_primary_hit `0.4`, avg `-0.013889`, median `-0.001434`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.102553`, as_primary `40`, as_primary_hit `0.475`, avg `-0.020356`, median `-0.013644`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.014233`, as_primary `0`, as_primary_hit `None`, avg `-0.0024`, median `-0.000773`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.020051`, as_primary `0`, as_primary_hit `None`, avg `-0.005983`, median `-0.00069`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.024215`, as_primary `0`, as_primary_hit `None`, avg `-0.009562`, median `-0.010971`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.040663`, as_primary `0`, as_primary_hit `None`, avg `-0.013889`, median `-0.001434`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.070975`, as_primary `0`, as_primary_hit `None`, avg `-0.020356`, median `-0.013644`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5333`, primary_closer `0.55`, primary_mae `0.016138`, avg `-0.000996`, median `0.000684`
- 5d: sample `60`, primary_hit `0.5333`, primary_closer `0.6333`, primary_mae `0.02224`, avg `-0.00275`, median `0.001478`
- 10d: sample `60`, primary_hit `0.4`, primary_closer `0.4333`, primary_mae `0.043933`, avg `-0.002374`, median `-0.0067`
- 20d: sample `60`, primary_hit `0.5167`, primary_closer `0.6333`, primary_mae `0.06908`, avg `0.000133`, median `0.006707`
- 60d: sample `60`, primary_hit `0.4167`, primary_closer `0.4167`, primary_mae `0.115657`, avg `-0.004516`, median `0.009193`

### WEAK_EDGE
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.65`, primary_closer `0.55`, primary_mae `0.011197`, avg `-0.00661`, median `-0.003773`
- 5d: sample `20`, primary_hit `0.7`, primary_closer `0.55`, primary_mae `0.021052`, avg `-0.01568`, median `-0.011667`
- 10d: sample `20`, primary_hit `0.85`, primary_closer `0.7`, primary_mae `0.024347`, avg `-0.031127`, median `-0.029007`
- 20d: sample `20`, primary_hit `0.75`, primary_closer `0.5`, primary_mae `0.064731`, avg `-0.055958`, median `-0.054545`
- 60d: sample `20`, primary_hit `0.8`, primary_closer `0.65`, primary_mae `0.088703`, avg `-0.067877`, median `-0.075784`

## Predictor Performance

### bounce_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.55`, primary_closer `0.575`, primary_mae `0.013762`, avg `-0.001838`, median `0.000684`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.675`, primary_mae `0.016354`, avg `-0.002382`, median `0.001499`
- 10d: sample `40`, primary_hit `0.375`, primary_closer `0.45`, primary_mae `0.029528`, avg `-0.003892`, median `-0.010148`
- 20d: sample `40`, primary_hit `0.55`, primary_closer `0.7`, primary_mae `0.048238`, avg `-0.003854`, median `0.005331`
- 60d: sample `40`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.096589`, avg `-0.015234`, median `0.000361`

### downside_continuation_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.575`, primary_closer `0.525`, primary_mae `0.016043`, avg `-0.002961`, median `-0.003501`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.55`, primary_mae `0.027531`, avg `-0.009583`, median `-0.004222`
- 10d: sample `40`, primary_hit `0.65`, primary_closer `0.55`, primary_mae `0.048545`, avg `-0.015232`, median `-0.017412`
- 20d: sample `40`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.087748`, avg `-0.023925`, median `-0.016535`
- 60d: sample `40`, primary_hit `0.525`, primary_closer `0.45`, primary_mae `0.121248`, avg `-0.025479`, median `-0.02653`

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

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.013762, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.675, 'primary_mean_absolute_error': 0.016354, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.375, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.029528, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.7, 'primary_mean_absolute_error': 0.048238, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.096589, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.014233, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017757, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.013762, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.6125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020051, 'direction_hit_rate': 0.5}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02571, 'direction_hit_rate': 0.5}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.675, 'primary_mean_absolute_error': 0.016354, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024215, 'direction_hit_rate': 0.3625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.040015, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.375, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.029528, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.6, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.040663, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.07835, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.7, 'primary_mean_absolute_error': 0.048238, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.070975, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.104686, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.096589, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.020042`, avg `-0.005093`, median `-0.006844`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.029127`, avg `-0.002657`, median `0.006695`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.040897`, avg `0.005167`, median `0.000886`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.06679`, avg `-0.004506`, median `0.012057`
- 60d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.149426`, avg `-0.03281`, median `-0.064021`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.625`, primary_mae `0.014376`, avg `-0.001499`, median `0.002672`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.6875`, primary_mae `0.020253`, avg `-0.000156`, median `0.00171`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.03579`, avg `0.002266`, median `-0.001904`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.062077`, avg `-0.004355`, median `-0.000101`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.137227`, avg `-0.028706`, median `-0.034556`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.6875`, primary_closer `0.5625`, primary_mae `0.010042`, avg `-0.00622`, median `-0.003773`
- 5d: sample `16`, primary_hit `0.6875`, primary_closer `0.5`, primary_mae `0.020529`, avg `-0.012783`, median `-0.007204`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.6875`, primary_mae `0.023477`, avg `-0.025851`, median `-0.02639`
- 20d: sample `16`, primary_hit `0.6875`, primary_closer `0.5`, primary_mae `0.066768`, avg `-0.054545`, median `-0.058259`
- 60d: sample `16`, primary_hit `0.8125`, primary_closer `0.625`, primary_mae `0.08754`, avg `-0.065449`, median `-0.075784`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.55`, primary_mae `0.014902`, avg `-0.0024`, median `-0.000773`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.6125`, primary_mae `0.021943`, avg `-0.005983`, median `-0.00069`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.5`, primary_mae `0.039036`, avg `-0.009562`, median `-0.010971`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.6`, primary_mae `0.067993`, avg `-0.013889`, median `-0.001434`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.108918`, avg `-0.020356`, median `-0.013644`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.55`, primary_mae `0.014902`, avg `-0.0024`, median `-0.000773`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.6125`, primary_mae `0.021943`, avg `-0.005983`, median `-0.00069`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.5`, primary_mae `0.039036`, avg `-0.009562`, median `-0.010971`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.6`, primary_mae `0.067993`, avg `-0.013889`, median `-0.001434`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.108918`, avg `-0.020356`, median `-0.013644`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.55`, primary_closer `0.575`, primary_mae `0.013762`, avg `-0.001838`, median `0.000684`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.675`, primary_mae `0.016354`, avg `-0.002382`, median `0.001499`
- 10d: sample `40`, primary_hit `0.375`, primary_closer `0.45`, primary_mae `0.029528`, avg `-0.003892`, median `-0.010148`
- 20d: sample `40`, primary_hit `0.55`, primary_closer `0.7`, primary_mae `0.048238`, avg `-0.003854`, median `0.005331`
- 60d: sample `40`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.096589`, avg `-0.015234`, median `0.000361`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.575`, primary_closer `0.525`, primary_mae `0.016043`, avg `-0.002961`, median `-0.003501`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.55`, primary_mae `0.027531`, avg `-0.009583`, median `-0.004222`
- 10d: sample `40`, primary_hit `0.65`, primary_closer `0.55`, primary_mae `0.048545`, avg `-0.015232`, median `-0.017412`
- 20d: sample `40`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.087748`, avg `-0.023925`, median `-0.016535`
- 60d: sample `40`, primary_hit `0.525`, primary_closer `0.45`, primary_mae `0.121248`, avg `-0.025479`, median `-0.02653`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.55`, primary_mae `0.014902`, avg `-0.0024`, median `-0.000773`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.6125`, primary_mae `0.021943`, avg `-0.005983`, median `-0.00069`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.5`, primary_mae `0.039036`, avg `-0.009562`, median `-0.010971`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.6`, primary_mae `0.067993`, avg `-0.013889`, median `-0.001434`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.108918`, avg `-0.020356`, median `-0.013644`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.55`, primary_mae `0.014902`, avg `-0.0024`, median `-0.000773`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.6125`, primary_mae `0.021943`, avg `-0.005983`, median `-0.00069`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.5`, primary_mae `0.039036`, avg `-0.009562`, median `-0.010971`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.6`, primary_mae `0.067993`, avg `-0.013889`, median `-0.001434`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.108918`, avg `-0.020356`, median `-0.013644`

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
