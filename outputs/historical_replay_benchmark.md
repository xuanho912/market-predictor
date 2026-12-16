# Historical Replay Benchmark

Generated at: `2026-12-16T09:50:05.786213+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `WEAK`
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
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.019895`
- secondary_mean_absolute_error: `0.018461`
- primary_error_advantage: `-0.001434`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.026968`
- secondary_mean_absolute_error: `0.023347`
- primary_error_advantage: `-0.003621`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.625`
- secondary_hit_rate: `0.375`
- primary_vs_secondary_accuracy_spread: `0.25`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.047196`
- secondary_mean_absolute_error: `0.038149`
- primary_error_advantage: `-0.009047`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.6125`
- secondary_hit_rate: `0.3875`
- primary_vs_secondary_accuracy_spread: `0.225`
- primary_closer_than_secondary_rate: `0.3375`
- primary_mean_absolute_error: `0.070141`
- secondary_mean_absolute_error: `0.046994`
- primary_error_advantage: `-0.023147`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.175`
- secondary_hit_rate: `0.825`
- primary_vs_secondary_accuracy_spread: `-0.65`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.047227`
- secondary_mean_absolute_error: `0.043996`
- primary_error_advantage: `-0.003231`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.019278`, as_primary `0`, as_primary_hit `None`, avg `-9e-05`, median `0.006711`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.024769`, as_primary `0`, as_primary_hit `None`, avg `-0.000597`, median `-0.006345`
- 10d: sample `80`, direction_hit `0.375`, path_mae `0.039239`, as_primary `0`, as_primary_hit `None`, avg `-0.006375`, median `-0.016332`
- 20d: sample `80`, direction_hit `0.3875`, path_mae `0.049064`, as_primary `0`, as_primary_hit `None`, avg `-0.013544`, median `-0.029487`
- 60d: sample `80`, direction_hit `0.825`, path_mae `0.0487`, as_primary `0`, as_primary_hit `None`, avg `0.06476`, median `0.065936`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.019827`, as_primary `0`, as_primary_hit `None`, avg `-9e-05`, median `0.006711`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.025903`, as_primary `0`, as_primary_hit `None`, avg `-0.000597`, median `-0.006345`
- 10d: sample `80`, direction_hit `0.375`, path_mae `0.04935`, as_primary `0`, as_primary_hit `None`, avg `-0.006375`, median `-0.016332`
- 20d: sample `80`, direction_hit `0.3875`, path_mae `0.078562`, as_primary `0`, as_primary_hit `None`, avg `-0.013544`, median `-0.029487`
- 60d: sample `80`, direction_hit `0.825`, path_mae `0.067895`, as_primary `0`, as_primary_hit `None`, avg `0.06476`, median `0.065936`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.019895`, as_primary `80`, as_primary_hit `0.575`, avg `-9e-05`, median `0.006711`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.026968`, as_primary `80`, as_primary_hit `0.4625`, avg `-0.000597`, median `-0.006345`
- 10d: sample `80`, direction_hit `0.625`, path_mae `0.047196`, as_primary `80`, as_primary_hit `0.375`, avg `-0.006375`, median `-0.016332`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.070141`, as_primary `80`, as_primary_hit `0.3875`, avg `-0.013544`, median `-0.029487`
- 60d: sample `80`, direction_hit `0.175`, path_mae `0.047227`, as_primary `80`, as_primary_hit `0.825`, avg `0.06476`, median `0.065936`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.018461`, as_primary `0`, as_primary_hit `None`, avg `-9e-05`, median `0.006711`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.023347`, as_primary `0`, as_primary_hit `None`, avg `-0.000597`, median `-0.006345`
- 10d: sample `80`, direction_hit `0.375`, path_mae `0.038149`, as_primary `0`, as_primary_hit `None`, avg `-0.006375`, median `-0.016332`
- 20d: sample `80`, direction_hit `0.3875`, path_mae `0.046994`, as_primary `0`, as_primary_hit `None`, avg `-0.013544`, median `-0.029487`
- 60d: sample `80`, direction_hit `0.825`, path_mae `0.043996`, as_primary `0`, as_primary_hit `None`, avg `0.06476`, median `0.065936`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.019895`, avg `-9e-05`, median `0.006711`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.4375`, primary_mae `0.026968`, avg `-0.000597`, median `-0.006345`
- 10d: sample `80`, primary_hit `0.625`, primary_closer `0.4125`, primary_mae `0.047196`, avg `-0.006375`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.6125`, primary_closer `0.3375`, primary_mae `0.070141`, avg `-0.013544`, median `-0.029487`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.45`, primary_mae `0.047227`, avg `0.06476`, median `0.065936`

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
- 3d: sample `20`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.013414`, avg `-0.003333`, median `-0.001145`
- 5d: sample `20`, primary_hit `0.65`, primary_closer `0.6`, primary_mae `0.016277`, avg `-0.006212`, median `-0.011633`
- 10d: sample `20`, primary_hit `0.65`, primary_closer `0.55`, primary_mae `0.024652`, avg `-0.016763`, median `-0.021857`
- 20d: sample `20`, primary_hit `0.75`, primary_closer `0.25`, primary_mae `0.051245`, avg `-0.024765`, median `-0.029518`
- 60d: sample `20`, primary_hit `0.25`, primary_closer `0.45`, primary_mae `0.037527`, avg `0.030024`, median `0.02915`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.4`, primary_closer `0.4167`, primary_mae `0.022055`, avg `0.000991`, median `0.007587`
- 5d: sample `60`, primary_hit `0.5`, primary_closer `0.3833`, primary_mae `0.030532`, avg `0.001275`, median `-0.001013`
- 10d: sample `60`, primary_hit `0.6167`, primary_closer `0.3667`, primary_mae `0.05471`, avg `-0.002912`, median `-0.013582`
- 20d: sample `60`, primary_hit `0.5667`, primary_closer `0.3667`, primary_mae `0.07644`, avg `-0.009803`, median `-0.029292`
- 60d: sample `60`, primary_hit `0.15`, primary_closer `0.45`, primary_mae `0.05046`, avg `0.076338`, median `0.085443`

## Best Predictor By Horizon

- 3d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.013414, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.016277, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.024652, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.051245, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.037527, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018461, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019895, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.013414, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023347, 'direction_hit_rate': 0.4625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026968, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.016277, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.625, 'secondary_hit_rate': 0.375, 'primary_vs_secondary_accuracy_spread': 0.25, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.038149, 'direction_hit_rate': 0.375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.04935, 'direction_hit_rate': 0.375}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.024652, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6125, 'secondary_hit_rate': 0.3875, 'primary_vs_secondary_accuracy_spread': 0.225, 'primary_closer_than_secondary_rate': 0.3375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046994, 'direction_hit_rate': 0.3875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.078562, 'direction_hit_rate': 0.3875}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.051245, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.175, 'secondary_hit_rate': 0.825, 'primary_vs_secondary_accuracy_spread': -0.65, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.043996, 'direction_hit_rate': 0.825}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.067895, 'direction_hit_rate': 0.825}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.037527, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.019239`, avg `-0.003007`, median `-0.007814`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.027967`, avg `-0.005605`, median `-0.010462`
- 10d: sample `8`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.04816`, avg `0.001768`, median `-0.020033`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.25`, primary_mae `0.075892`, avg `-0.007427`, median `-0.02913`
- 60d: sample `8`, primary_hit `0.125`, primary_closer `0.5`, primary_mae `0.038558`, avg `0.052162`, median `0.050344`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.02164`, avg `0.000954`, median `0.007638`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.027736`, avg `-0.000659`, median `-0.004615`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.04869`, avg `-0.001986`, median `-0.016669`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.071514`, avg `-0.017412`, median `-0.02913`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.5`, primary_mae `0.032951`, avg `0.057881`, median `0.062627`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.02164`, avg `0.000954`, median `0.007638`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.027736`, avg `-0.000659`, median `-0.004615`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.04869`, avg `-0.001986`, median `-0.016669`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.071514`, avg `-0.017412`, median `-0.02913`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.5`, primary_mae `0.032951`, avg `0.057881`, median `0.062627`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.019895`, avg `-9e-05`, median `0.006711`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.4375`, primary_mae `0.026968`, avg `-0.000597`, median `-0.006345`
- 10d: sample `80`, primary_hit `0.625`, primary_closer `0.4125`, primary_mae `0.047196`, avg `-0.006375`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.6125`, primary_closer `0.3375`, primary_mae `0.070141`, avg `-0.013544`, median `-0.029487`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.45`, primary_mae `0.047227`, avg `0.06476`, median `0.065936`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.019895`, avg `-9e-05`, median `0.006711`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.4375`, primary_mae `0.026968`, avg `-0.000597`, median `-0.006345`
- 10d: sample `80`, primary_hit `0.625`, primary_closer `0.4125`, primary_mae `0.047196`, avg `-0.006375`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.6125`, primary_closer `0.3375`, primary_mae `0.070141`, avg `-0.013544`, median `-0.029487`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.45`, primary_mae `0.047227`, avg `0.06476`, median `0.065936`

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
- 3d: sample `60`, primary_hit `0.3833`, primary_closer `0.4333`, primary_mae `0.018696`, avg `0.00328`, median `0.00739`
- 5d: sample `60`, primary_hit `0.4667`, primary_closer `0.4667`, primary_mae `0.027758`, avg `0.00397`, median `0.002517`
- 10d: sample `60`, primary_hit `0.55`, primary_closer `0.4167`, primary_mae `0.050362`, avg `0.001047`, median `-0.007937`
- 20d: sample `60`, primary_hit `0.5833`, primary_closer `0.3333`, primary_mae `0.071425`, avg `-0.008196`, median `-0.026328`
- 60d: sample `60`, primary_hit `0.1`, primary_closer `0.4167`, primary_mae `0.040975`, avg `0.073315`, median `0.078073`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.019895`, avg `-9e-05`, median `0.006711`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.4375`, primary_mae `0.026968`, avg `-0.000597`, median `-0.006345`
- 10d: sample `80`, primary_hit `0.625`, primary_closer `0.4125`, primary_mae `0.047196`, avg `-0.006375`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.6125`, primary_closer `0.3375`, primary_mae `0.070141`, avg `-0.013544`, median `-0.029487`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.45`, primary_mae `0.047227`, avg `0.06476`, median `0.065936`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.4375`, primary_mae `0.019895`, avg `-9e-05`, median `0.006711`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.4375`, primary_mae `0.026968`, avg `-0.000597`, median `-0.006345`
- 10d: sample `80`, primary_hit `0.625`, primary_closer `0.4125`, primary_mae `0.047196`, avg `-0.006375`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.6125`, primary_closer `0.3375`, primary_mae `0.070141`, avg `-0.013544`, median `-0.029487`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.45`, primary_mae `0.047227`, avg `0.06476`, median `0.065936`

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
