# Historical Replay Benchmark

Generated at: `2026-12-31T02:06:30.957997+00:00`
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
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.018539`
- secondary_mean_absolute_error: `0.015559`
- primary_error_advantage: `-0.00298`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.6`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.021357`
- secondary_mean_absolute_error: `0.018339`
- primary_error_advantage: `-0.003018`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.059522`
- secondary_mean_absolute_error: `0.045851`
- primary_error_advantage: `-0.013671`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.5125`
- primary_mean_absolute_error: `0.068495`
- secondary_mean_absolute_error: `0.066783`
- primary_error_advantage: `-0.001712`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.575`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.6`
- secondary_hit_rate: `0.625`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.064856`
- secondary_mean_absolute_error: `0.073881`
- primary_error_advantage: `0.009025`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.675`, path_mae `0.014798`, as_primary `0`, as_primary_hit `None`, avg `0.006226`, median `0.009346`
- 5d: sample `80`, direction_hit `0.5875`, path_mae `0.017716`, as_primary `0`, as_primary_hit `None`, avg `0.006497`, median `0.0075`
- 10d: sample `80`, direction_hit `0.5625`, path_mae `0.035686`, as_primary `0`, as_primary_hit `None`, avg `0.005913`, median `0.011325`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.048402`, as_primary `0`, as_primary_hit `None`, avg `0.022955`, median `0.033512`
- 60d: sample `80`, direction_hit `0.75`, path_mae `0.056468`, as_primary `0`, as_primary_hit `None`, avg `0.067558`, median `0.08585`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.675`, path_mae `0.01498`, as_primary `40`, as_primary_hit `0.75`, avg `0.006226`, median `0.009346`
- 5d: sample `80`, direction_hit `0.5875`, path_mae `0.020317`, as_primary `40`, as_primary_hit `0.625`, avg `0.006497`, median `0.0075`
- 10d: sample `80`, direction_hit `0.5625`, path_mae `0.045272`, as_primary `40`, as_primary_hit `0.575`, avg `0.005913`, median `0.011325`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.07017`, as_primary `40`, as_primary_hit `0.65`, avg `0.022955`, median `0.033512`
- 60d: sample `80`, direction_hit `0.75`, path_mae `0.072127`, as_primary `40`, as_primary_hit `0.85`, avg `0.067558`, median `0.08585`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.325`, path_mae `0.021503`, as_primary `40`, as_primary_hit `0.6`, avg `0.006226`, median `0.009346`
- 5d: sample `80`, direction_hit `0.4125`, path_mae `0.023153`, as_primary `40`, as_primary_hit `0.55`, avg `0.006497`, median `0.0075`
- 10d: sample `80`, direction_hit `0.4375`, path_mae `0.067427`, as_primary `40`, as_primary_hit `0.55`, avg `0.005913`, median `0.011325`
- 20d: sample `80`, direction_hit `0.3875`, path_mae `0.0845`, as_primary `40`, as_primary_hit `0.575`, avg `0.022955`, median `0.033512`
- 60d: sample `80`, direction_hit `0.25`, path_mae `0.074387`, as_primary `40`, as_primary_hit `0.65`, avg `0.067558`, median `0.08585`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.675`, path_mae `0.014992`, as_primary `0`, as_primary_hit `None`, avg `0.006226`, median `0.009346`
- 5d: sample `80`, direction_hit `0.5875`, path_mae `0.01772`, as_primary `0`, as_primary_hit `None`, avg `0.006497`, median `0.0075`
- 10d: sample `80`, direction_hit `0.5625`, path_mae `0.03576`, as_primary `0`, as_primary_hit `None`, avg `0.005913`, median `0.011325`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.047567`, as_primary `0`, as_primary_hit `None`, avg `0.022955`, median `0.033512`
- 60d: sample `80`, direction_hit `0.75`, path_mae `0.054304`, as_primary `0`, as_primary_hit `None`, avg `0.067558`, median `0.08585`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.018539`, avg `0.006226`, median `0.009346`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.45`, primary_mae `0.021357`, avg `0.006497`, median `0.0075`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.425`, primary_mae `0.059522`, avg `0.005913`, median `0.011325`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5125`, primary_mae `0.068495`, avg `0.022955`, median `0.033512`
- 60d: sample `80`, primary_hit `0.6`, primary_closer `0.475`, primary_mae `0.064856`, avg `0.067558`, median `0.08585`

## Predictor Performance

### bounce_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.7`, primary_closer `0.6`, primary_mae `0.016166`, avg `0.008305`, median `0.016278`
- 5d: sample `20`, primary_hit `0.65`, primary_closer `0.45`, primary_mae `0.024696`, avg `0.010035`, median `0.011781`
- 10d: sample `20`, primary_hit `0.6`, primary_closer `0.4`, primary_mae `0.040294`, avg `0.008472`, median `0.016702`
- 20d: sample `20`, primary_hit `0.65`, primary_closer `0.5`, primary_mae `0.061585`, avg `0.022542`, median `0.050926`
- 60d: sample `20`, primary_hit `0.95`, primary_closer `0.35`, primary_mae `0.032656`, avg `0.090978`, median `0.09828`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.7`, primary_closer `0.65`, primary_mae `0.014654`, avg `-0.009269`, median `-0.009146`
- 5d: sample `20`, primary_hit `0.8`, primary_closer `0.6`, primary_mae `0.01204`, avg `-0.014816`, median `-0.016485`
- 10d: sample `20`, primary_hit `0.75`, primary_closer `0.6`, primary_mae `0.059705`, avg `-0.020975`, median `-0.022726`
- 20d: sample `20`, primary_hit `0.7`, primary_closer `0.75`, primary_mae `0.056646`, avg `-0.016345`, median `-0.036977`
- 60d: sample `20`, primary_hit `0.6`, primary_closer `0.75`, primary_mae `0.070099`, avg `-0.008279`, median `-0.046234`

### trend_reversal_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.375`, primary_mae `0.021669`, avg `0.012934`, median `0.012626`
- 5d: sample `40`, primary_hit `0.35`, primary_closer `0.375`, primary_mae `0.024345`, avg `0.015385`, median `0.014859`
- 10d: sample `40`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.069044`, avg `0.018077`, median `0.020644`
- 20d: sample `40`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.077875`, avg `0.042813`, median `0.044061`
- 60d: sample `40`, primary_hit `0.425`, primary_closer `0.4`, primary_mae `0.078334`, avg `0.093767`, median `0.093703`

### risk_expansion_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

## Best Predictor By Horizon

- 3d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.014654, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.01204, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.040294, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.75, 'primary_mean_absolute_error': 0.056646, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.95, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.032656, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.014798, 'direction_hit_rate': 0.675}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021503, 'direction_hit_rate': 0.325}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.014654, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017716, 'direction_hit_rate': 0.5875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023153, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.01204, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.035686, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.067427, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.040294, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.5125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.047567, 'direction_hit_rate': 0.6125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.0845, 'direction_hit_rate': 0.3875}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.75, 'primary_mean_absolute_error': 0.056646, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.625, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.054304, 'direction_hit_rate': 0.75}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.074387, 'direction_hit_rate': 0.25}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.95, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.032656, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.016894`, avg `0.009847`, median `0.019515`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.024192`, avg `0.012025`, median `0.011781`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.03989`, avg `0.01316`, median `0.012206`
- 20d: sample `8`, primary_hit `0.875`, primary_closer `0.75`, primary_mae `0.032371`, avg `0.052906`, median `0.069475`
- 60d: sample `8`, primary_hit `1.0`, primary_closer `0.375`, primary_mae `0.022511`, avg `0.105888`, median `0.099778`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.625`, primary_closer `0.5625`, primary_mae `0.01894`, avg `0.007323`, median `0.019166`
- 5d: sample `16`, primary_hit `0.625`, primary_closer `0.4375`, primary_mae `0.026809`, avg `0.008748`, median `0.011781`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.4375`, primary_mae `0.044522`, avg `0.004559`, median `0.012206`
- 20d: sample `16`, primary_hit `0.6875`, primary_closer `0.5`, primary_mae `0.064295`, avg `0.019806`, median `0.050926`
- 60d: sample `16`, primary_hit `0.9375`, primary_closer `0.25`, primary_mae `0.038368`, avg `0.084914`, median `0.093013`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.015432`, avg `-0.010975`, median `-0.009456`
- 5d: sample `16`, primary_hit `0.8125`, primary_closer `0.5625`, primary_mae `0.012959`, avg `-0.015572`, median `-0.016853`
- 10d: sample `16`, primary_hit `0.6875`, primary_closer `0.5`, primary_mae `0.063965`, avg `-0.014623`, median `-0.015038`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.6875`, primary_mae `0.063062`, avg `-0.006787`, median `-0.036977`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.6875`, primary_mae `0.080874`, avg `-0.000951`, median `-0.044646`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.018539`, avg `0.006226`, median `0.009346`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.45`, primary_mae `0.021357`, avg `0.006497`, median `0.0075`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.425`, primary_mae `0.059522`, avg `0.005913`, median `0.011325`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5125`, primary_mae `0.068495`, avg `0.022955`, median `0.033512`
- 60d: sample `80`, primary_hit `0.6`, primary_closer `0.475`, primary_mae `0.064856`, avg `0.067558`, median `0.08585`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.018539`, avg `0.006226`, median `0.009346`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.45`, primary_mae `0.021357`, avg `0.006497`, median `0.0075`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.425`, primary_mae `0.059522`, avg `0.005913`, median `0.011325`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5125`, primary_mae `0.068495`, avg `0.022955`, median `0.033512`
- 60d: sample `80`, primary_hit `0.6`, primary_closer `0.475`, primary_mae `0.064856`, avg `0.067558`, median `0.08585`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.75`, primary_closer `0.6`, primary_mae `0.014021`, avg `0.00704`, median `0.0112`
- 5d: sample `40`, primary_hit `0.625`, primary_closer `0.475`, primary_mae `0.020005`, avg `0.007358`, median `0.00805`
- 10d: sample `40`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.036033`, avg `0.001795`, median `0.009853`
- 20d: sample `40`, primary_hit `0.65`, primary_closer `0.575`, primary_mae `0.053975`, avg `0.017632`, median `0.030209`
- 60d: sample `40`, primary_hit `0.85`, primary_closer `0.475`, primary_mae `0.041669`, avg `0.070823`, median `0.08585`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.023058`, avg `0.005411`, median `0.00676`
- 5d: sample `40`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.022708`, avg `0.005637`, median `0.004268`
- 10d: sample `40`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.083011`, avg `0.010031`, median `0.019107`
- 20d: sample `40`, primary_hit `0.425`, primary_closer `0.45`, primary_mae `0.083015`, avg `0.028279`, median `0.043975`
- 60d: sample `40`, primary_hit `0.35`, primary_closer `0.475`, primary_mae `0.088042`, avg `0.064294`, median `0.083293`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.018539`, avg `0.006226`, median `0.009346`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.45`, primary_mae `0.021357`, avg `0.006497`, median `0.0075`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.425`, primary_mae `0.059522`, avg `0.005913`, median `0.011325`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5125`, primary_mae `0.068495`, avg `0.022955`, median `0.033512`
- 60d: sample `80`, primary_hit `0.6`, primary_closer `0.475`, primary_mae `0.064856`, avg `0.067558`, median `0.08585`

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
