# Historical Replay Benchmark

Generated at: `2026-12-03T20:38:16.828554+00:00`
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
- primary_hit_rate: `0.5875`
- secondary_hit_rate: `0.4125`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.019808`
- secondary_mean_absolute_error: `0.019701`
- primary_error_advantage: `-0.000107`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5167`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.022933`
- secondary_mean_absolute_error: `0.022391`
- primary_error_advantage: `-0.000542`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5667`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.65`
- secondary_hit_rate: `0.35`
- primary_vs_secondary_accuracy_spread: `0.3`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.038181`
- secondary_mean_absolute_error: `0.035484`
- primary_error_advantage: `-0.002697`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.3833`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.063826`
- secondary_mean_absolute_error: `0.063559`
- primary_error_advantage: `-0.000267`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4833`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.107944`
- secondary_mean_absolute_error: `0.116395`
- primary_error_advantage: `0.008451`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5667`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.018375`, as_primary `0`, as_primary_hit `None`, avg `-0.000783`, median `-0.005753`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.020758`, as_primary `0`, as_primary_hit `None`, avg `-0.002647`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.032183`, as_primary `0`, as_primary_hit `None`, avg `-0.003114`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.049759`, as_primary `0`, as_primary_hit `None`, avg `0.015204`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.093379`, as_primary `0`, as_primary_hit `None`, avg `0.016514`, median `0.007761`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.019189`, as_primary `0`, as_primary_hit `None`, avg `-0.000783`, median `-0.005753`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.023608`, as_primary `0`, as_primary_hit `None`, avg `-0.002647`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.040003`, as_primary `0`, as_primary_hit `None`, avg `-0.003114`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.072302`, as_primary `0`, as_primary_hit `None`, avg `0.015204`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.127249`, as_primary `0`, as_primary_hit `None`, avg `0.016514`, median `0.007761`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.019808`, as_primary `80`, as_primary_hit `0.4125`, avg `-0.000783`, median `-0.005753`
- 5d: sample `80`, direction_hit `0.5625`, path_mae `0.022933`, as_primary `80`, as_primary_hit `0.4375`, avg `-0.002647`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.65`, path_mae `0.038181`, as_primary `80`, as_primary_hit `0.35`, avg `-0.003114`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.063826`, as_primary `80`, as_primary_hit `0.4875`, avg `0.015204`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.4375`, path_mae `0.107944`, as_primary `80`, as_primary_hit `0.5625`, avg `0.016514`, median `0.007761`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.018608`, as_primary `0`, as_primary_hit `None`, avg `-0.000783`, median `-0.005753`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.020579`, as_primary `0`, as_primary_hit `None`, avg `-0.002647`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.031103`, as_primary `0`, as_primary_hit `None`, avg `-0.003114`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.047346`, as_primary `0`, as_primary_hit `None`, avg `0.015204`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.08943`, as_primary `0`, as_primary_hit `None`, avg `0.016514`, median `0.007761`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.4875`, primary_mae `0.019808`, avg `-0.000783`, median `-0.005753`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.5`, primary_mae `0.022933`, avg `-0.002647`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.3875`, primary_mae `0.038181`, avg `-0.003114`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.063826`, avg `0.015204`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.107944`, avg `0.016514`, median `0.007761`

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
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.4875`, primary_mae `0.019808`, avg `-0.000783`, median `-0.005753`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.5`, primary_mae `0.022933`, avg `-0.002647`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.3875`, primary_mae `0.038181`, avg `-0.003114`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.063826`, avg `0.015204`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.107944`, avg `0.016514`, median `0.007761`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.019808, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5625, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.022933, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.038181, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.063826, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.107944, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018375, 'direction_hit_rate': 0.4125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019808, 'direction_hit_rate': 0.5875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.019808, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020579, 'direction_hit_rate': 0.4375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023608, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5625, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.022933, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.65, 'secondary_hit_rate': 0.35, 'primary_vs_secondary_accuracy_spread': 0.3, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.031103, 'direction_hit_rate': 0.35}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.040003, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.038181, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.047346, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.072302, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.063826, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.08943, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.127249, 'direction_hit_rate': 0.5625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.107944, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.016853`, avg `-0.002071`, median `-0.007445`
- 5d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.021896`, avg `-7.3e-05`, median `-0.005203`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.030074`, avg `-0.002864`, median `-0.013146`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.050055`, avg `0.002971`, median `-0.008081`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.102438`, avg `-0.038957`, median `-0.05826`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.017335`, avg `0.000158`, median `-0.002737`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.02238`, avg `-0.000767`, median `-0.004222`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.033942`, avg `-0.000172`, median `-0.010742`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.5625`, primary_mae `0.062137`, avg `0.016487`, median `0.004361`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.625`, primary_mae `0.108572`, avg `-0.023583`, median `-0.05826`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.3125`, primary_closer `0.4375`, primary_mae `0.023496`, avg `0.012738`, median `0.025164`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.375`, primary_mae `0.031896`, avg `0.015657`, median `0.018155`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.052475`, avg `0.025046`, median `0.034436`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.072228`, avg `0.043083`, median `0.017568`
- 60d: sample `16`, primary_hit `0.375`, primary_closer `0.3125`, primary_mae `0.166418`, avg `0.038474`, median `0.038454`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.4875`, primary_mae `0.019808`, avg `-0.000783`, median `-0.005753`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.5`, primary_mae `0.022933`, avg `-0.002647`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.3875`, primary_mae `0.038181`, avg `-0.003114`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.063826`, avg `0.015204`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.107944`, avg `0.016514`, median `0.007761`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.4875`, primary_mae `0.019808`, avg `-0.000783`, median `-0.005753`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.5`, primary_mae `0.022933`, avg `-0.002647`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.3875`, primary_mae `0.038181`, avg `-0.003114`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.063826`, avg `0.015204`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.107944`, avg `0.016514`, median `0.007761`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.6833`, primary_closer `0.5167`, primary_mae `0.018521`, avg `-0.006118`, median `-0.008299`
- 5d: sample `60`, primary_hit `0.6667`, primary_closer `0.5667`, primary_mae `0.019193`, avg `-0.010593`, median `-0.016563`
- 10d: sample `60`, primary_hit `0.7333`, primary_closer `0.3833`, primary_mae `0.033727`, avg `-0.012854`, median `-0.016662`
- 20d: sample `60`, primary_hit `0.5333`, primary_closer `0.4833`, primary_mae `0.061255`, avg `0.005952`, median `-0.001739`
- 60d: sample `60`, primary_hit `0.4667`, primary_closer `0.5667`, primary_mae `0.092224`, avg `0.008847`, median `0.005352`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.4`, primary_mae `0.02367`, avg `0.015222`, median `0.028008`
- 5d: sample `20`, primary_hit `0.25`, primary_closer `0.3`, primary_mae `0.034154`, avg `0.021189`, median `0.03387`
- 10d: sample `20`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.05154`, avg `0.026104`, median `0.035423`
- 20d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.071539`, avg `0.04296`, median `0.017568`
- 60d: sample `20`, primary_hit `0.35`, primary_closer `0.3`, primary_mae `0.155106`, avg `0.039517`, median `0.061939`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.4875`, primary_mae `0.019808`, avg `-0.000783`, median `-0.005753`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.5`, primary_mae `0.022933`, avg `-0.002647`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.3875`, primary_mae `0.038181`, avg `-0.003114`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.063826`, avg `0.015204`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.107944`, avg `0.016514`, median `0.007761`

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
