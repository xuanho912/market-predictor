# Historical Replay Benchmark

Generated at: `2026-12-03T21:11:07.741640+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `PROMISING`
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
- primary_hit_rate: `0.6125`
- secondary_hit_rate: `0.3875`
- primary_vs_secondary_accuracy_spread: `0.225`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.019123`
- secondary_mean_absolute_error: `0.019186`
- primary_error_advantage: `6.3e-05`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5333`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.525`
- primary_mean_absolute_error: `0.022678`
- secondary_mean_absolute_error: `0.022753`
- primary_error_advantage: `7.5e-05`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.6`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.65`
- secondary_hit_rate: `0.35`
- primary_vs_secondary_accuracy_spread: `0.3`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.039479`
- secondary_mean_absolute_error: `0.035583`
- primary_error_advantage: `-0.003896`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.064436`
- secondary_mean_absolute_error: `0.064096`
- primary_error_advantage: `-0.00034`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4833`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.5125`
- primary_mean_absolute_error: `0.105746`
- secondary_mean_absolute_error: `0.115181`
- primary_error_advantage: `0.009435`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5833`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3875`, path_mae `0.017631`, as_primary `0`, as_primary_hit `None`, avg `-0.001615`, median `-0.007334`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.02084`, as_primary `0`, as_primary_hit `None`, avg `-0.002891`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.032602`, as_primary `0`, as_primary_hit `None`, avg `-0.003401`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.051096`, as_primary `0`, as_primary_hit `None`, avg `0.01466`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.092463`, as_primary `0`, as_primary_hit `None`, avg `0.016667`, median `0.007761`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3875`, path_mae `0.018675`, as_primary `0`, as_primary_hit `None`, avg `-0.001615`, median `-0.007334`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.024067`, as_primary `0`, as_primary_hit `None`, avg `-0.002891`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.040551`, as_primary `0`, as_primary_hit `None`, avg `-0.003401`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.07405`, as_primary `0`, as_primary_hit `None`, avg `0.01466`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.125602`, as_primary `0`, as_primary_hit `None`, avg `0.016667`, median `0.007761`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6125`, path_mae `0.019123`, as_primary `80`, as_primary_hit `0.3875`, avg `-0.001615`, median `-0.007334`
- 5d: sample `80`, direction_hit `0.5625`, path_mae `0.022678`, as_primary `80`, as_primary_hit `0.4375`, avg `-0.002891`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.65`, path_mae `0.039479`, as_primary `80`, as_primary_hit `0.35`, avg `-0.003401`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.064436`, as_primary `80`, as_primary_hit `0.4875`, avg `0.01466`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.4375`, path_mae `0.105746`, as_primary `80`, as_primary_hit `0.5625`, avg `0.016667`, median `0.007761`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3875`, path_mae `0.017897`, as_primary `0`, as_primary_hit `None`, avg `-0.001615`, median `-0.007334`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.020483`, as_primary `0`, as_primary_hit `None`, avg `-0.002891`, median `-0.005719`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.031378`, as_primary `0`, as_primary_hit `None`, avg `-0.003401`, median `-0.013695`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.047808`, as_primary `0`, as_primary_hit `None`, avg `0.01466`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.087557`, as_primary `0`, as_primary_hit `None`, avg `0.016667`, median `0.007761`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6125`, primary_closer `0.5`, primary_mae `0.019123`, avg `-0.001615`, median `-0.007334`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.525`, primary_mae `0.022678`, avg `-0.002891`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.4`, primary_mae `0.039479`, avg `-0.003401`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4875`, primary_mae `0.064436`, avg `0.01466`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.5125`, primary_mae `0.105746`, avg `0.016667`, median `0.007761`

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
- 3d: sample `80`, primary_hit `0.6125`, primary_closer `0.5`, primary_mae `0.019123`, avg `-0.001615`, median `-0.007334`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.525`, primary_mae `0.022678`, avg `-0.002891`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.4`, primary_mae `0.039479`, avg `-0.003401`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4875`, primary_mae `0.064436`, avg `0.01466`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.5125`, primary_mae `0.105746`, avg `0.016667`, median `0.007761`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6125, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.019123, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5625, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.022678, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.039479, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.064436, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.5125, 'primary_mean_absolute_error': 0.105746, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6125, 'secondary_hit_rate': 0.3875, 'primary_vs_secondary_accuracy_spread': 0.225, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017631, 'direction_hit_rate': 0.3875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019123, 'direction_hit_rate': 0.6125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6125, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.019123, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.525, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020483, 'direction_hit_rate': 0.4375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024067, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5625, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.022678, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.65, 'secondary_hit_rate': 0.35, 'primary_vs_secondary_accuracy_spread': 0.3, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.031378, 'direction_hit_rate': 0.35}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.040551, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.039479, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.047808, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.07405, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.064436, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.5125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.087557, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.125602, 'direction_hit_rate': 0.5625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.5125, 'primary_mean_absolute_error': 0.105746, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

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
- 3d: sample `80`, primary_hit `0.6125`, primary_closer `0.5`, primary_mae `0.019123`, avg `-0.001615`, median `-0.007334`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.525`, primary_mae `0.022678`, avg `-0.002891`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.4`, primary_mae `0.039479`, avg `-0.003401`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4875`, primary_mae `0.064436`, avg `0.01466`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.5125`, primary_mae `0.105746`, avg `0.016667`, median `0.007761`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6125`, primary_closer `0.5`, primary_mae `0.019123`, avg `-0.001615`, median `-0.007334`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.525`, primary_mae `0.022678`, avg `-0.002891`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.4`, primary_mae `0.039479`, avg `-0.003401`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4875`, primary_mae `0.064436`, avg `0.01466`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.5125`, primary_mae `0.105746`, avg `0.016667`, median `0.007761`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.7167`, primary_closer `0.5333`, primary_mae `0.017605`, avg `-0.007229`, median `-0.009708`
- 5d: sample `60`, primary_hit `0.6667`, primary_closer `0.6`, primary_mae `0.018925`, avg `-0.010846`, median `-0.017944`
- 10d: sample `60`, primary_hit `0.7333`, primary_closer `0.4`, primary_mae `0.035792`, avg `-0.012903`, median `-0.016078`
- 20d: sample `60`, primary_hit `0.5167`, primary_closer `0.4833`, primary_mae `0.063636`, avg `0.006795`, median `-0.001364`
- 60d: sample `60`, primary_hit `0.4667`, primary_closer `0.5833`, primary_mae `0.088988`, avg `0.008746`, median `0.005352`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.4`, primary_mae `0.023677`, avg `0.015228`, median `0.028008`
- 5d: sample `20`, primary_hit `0.25`, primary_closer `0.3`, primary_mae `0.033937`, avg `0.020973`, median `0.03387`
- 10d: sample `20`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.050541`, avg `0.025105`, median `0.033512`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.066835`, avg `0.038256`, median `0.004127`
- 60d: sample `20`, primary_hit `0.35`, primary_closer `0.3`, primary_mae `0.156018`, avg `0.040429`, median `0.07049`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6125`, primary_closer `0.5`, primary_mae `0.019123`, avg `-0.001615`, median `-0.007334`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.525`, primary_mae `0.022678`, avg `-0.002891`, median `-0.005719`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.4`, primary_mae `0.039479`, avg `-0.003401`, median `-0.013695`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4875`, primary_mae `0.064436`, avg `0.01466`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.5125`, primary_mae `0.105746`, avg `0.016667`, median `0.007761`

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
