# Historical Replay Benchmark

Generated at: `2026-12-16T06:17:15.168697+00:00`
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
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.020437`
- secondary_mean_absolute_error: `0.019121`
- primary_error_advantage: `-0.001316`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.026664`
- secondary_mean_absolute_error: `0.023147`
- primary_error_advantage: `-0.003517`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.65`
- secondary_hit_rate: `0.35`
- primary_vs_secondary_accuracy_spread: `0.3`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.044944`
- secondary_mean_absolute_error: `0.037329`
- primary_error_advantage: `-0.007615`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.6375`
- secondary_hit_rate: `0.3625`
- primary_vs_secondary_accuracy_spread: `0.275`
- primary_closer_than_secondary_rate: `0.3375`
- primary_mean_absolute_error: `0.067789`
- secondary_mean_absolute_error: `0.045637`
- primary_error_advantage: `-0.022152`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.1875`
- secondary_hit_rate: `0.8125`
- primary_vs_secondary_accuracy_spread: `-0.625`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.046588`
- secondary_mean_absolute_error: `0.043024`
- primary_error_advantage: `-0.003564`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.55`, path_mae `0.019672`, as_primary `0`, as_primary_hit `None`, avg `-0.001518`, median `0.002709`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.024478`, as_primary `0`, as_primary_hit `None`, avg `-0.002562`, median `-0.009466`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.037639`, as_primary `0`, as_primary_hit `None`, avg `-0.008626`, median `-0.017096`
- 20d: sample `80`, direction_hit `0.3625`, path_mae `0.04733`, as_primary `0`, as_primary_hit `None`, avg `-0.015896`, median `-0.03079`
- 60d: sample `80`, direction_hit `0.8125`, path_mae `0.0485`, as_primary `0`, as_primary_hit `None`, avg `0.062122`, median `0.064669`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.55`, path_mae `0.020026`, as_primary `0`, as_primary_hit `None`, avg `-0.001518`, median `0.002709`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.02548`, as_primary `0`, as_primary_hit `None`, avg `-0.002562`, median `-0.009466`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.046843`, as_primary `0`, as_primary_hit `None`, avg `-0.008626`, median `-0.017096`
- 20d: sample `80`, direction_hit `0.3625`, path_mae `0.076075`, as_primary `0`, as_primary_hit `None`, avg `-0.015896`, median `-0.03079`
- 60d: sample `80`, direction_hit `0.8125`, path_mae `0.069435`, as_primary `0`, as_primary_hit `None`, avg `0.062122`, median `0.064669`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.45`, path_mae `0.020437`, as_primary `80`, as_primary_hit `0.55`, avg `-0.001518`, median `0.002709`
- 5d: sample `80`, direction_hit `0.5625`, path_mae `0.026664`, as_primary `80`, as_primary_hit `0.4375`, avg `-0.002562`, median `-0.009466`
- 10d: sample `80`, direction_hit `0.65`, path_mae `0.044944`, as_primary `80`, as_primary_hit `0.35`, avg `-0.008626`, median `-0.017096`
- 20d: sample `80`, direction_hit `0.6375`, path_mae `0.067789`, as_primary `80`, as_primary_hit `0.3625`, avg `-0.015896`, median `-0.03079`
- 60d: sample `80`, direction_hit `0.1875`, path_mae `0.046588`, as_primary `80`, as_primary_hit `0.8125`, avg `0.062122`, median `0.064669`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.55`, path_mae `0.019121`, as_primary `0`, as_primary_hit `None`, avg `-0.001518`, median `0.002709`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.023147`, as_primary `0`, as_primary_hit `None`, avg `-0.002562`, median `-0.009466`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.037329`, as_primary `0`, as_primary_hit `None`, avg `-0.008626`, median `-0.017096`
- 20d: sample `80`, direction_hit `0.3625`, path_mae `0.045637`, as_primary `0`, as_primary_hit `None`, avg `-0.015896`, median `-0.03079`
- 60d: sample `80`, direction_hit `0.8125`, path_mae `0.043024`, as_primary `0`, as_primary_hit `None`, avg `0.062122`, median `0.064669`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.020437`, avg `-0.001518`, median `0.002709`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.026664`, avg `-0.002562`, median `-0.009466`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.425`, primary_mae `0.044944`, avg `-0.008626`, median `-0.017096`
- 20d: sample `80`, primary_hit `0.6375`, primary_closer `0.3375`, primary_mae `0.067789`, avg `-0.015896`, median `-0.03079`
- 60d: sample `80`, primary_hit `0.1875`, primary_closer `0.4125`, primary_mae `0.046588`, avg `0.062122`, median `0.064669`

## Predictor Performance

### bounce_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### downside_continuation_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.55`, primary_closer `0.425`, primary_mae `0.017614`, avg `-0.007481`, median `-0.003994`
- 5d: sample `40`, primary_hit `0.725`, primary_closer `0.45`, primary_mae `0.020538`, avg `-0.011569`, median `-0.014691`
- 10d: sample `40`, primary_hit `0.775`, primary_closer `0.475`, primary_mae `0.029366`, avg `-0.024511`, median `-0.021857`
- 20d: sample `40`, primary_hit `0.75`, primary_closer `0.275`, primary_mae `0.055576`, avg `-0.030369`, median `-0.032638`
- 60d: sample `40`, primary_hit `0.35`, primary_closer `0.425`, primary_mae `0.049354`, avg `0.030407`, median `0.024071`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.35`, primary_closer `0.475`, primary_mae `0.02326`, avg `0.004445`, median `0.012487`
- 5d: sample `40`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.032791`, avg `0.006444`, median `0.003255`
- 10d: sample `40`, primary_hit `0.525`, primary_closer `0.375`, primary_mae `0.060522`, avg `0.007258`, median `-0.00424`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.4`, primary_mae `0.080002`, avg `-0.001424`, median `-0.024922`
- 60d: sample `40`, primary_hit `0.025`, primary_closer `0.4`, primary_mae `0.043823`, avg `0.093836`, median `0.096083`

## Best Predictor By Horizon

- 3d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.017614, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 40, 'primary_hit_rate': 0.725, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.020538, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 40, 'primary_hit_rate': 0.775, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.029366, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 40, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.275, 'primary_mean_absolute_error': 0.055576, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 40, 'primary_hit_rate': 0.025, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.043823, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019121, 'direction_hit_rate': 0.55}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020437, 'direction_hit_rate': 0.45}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.017614, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023147, 'direction_hit_rate': 0.4375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026664, 'direction_hit_rate': 0.5625}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 40, 'primary_hit_rate': 0.725, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.020538, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.65, 'secondary_hit_rate': 0.35, 'primary_vs_secondary_accuracy_spread': 0.3, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037329, 'direction_hit_rate': 0.35}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046843, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 40, 'primary_hit_rate': 0.775, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.029366, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6375, 'secondary_hit_rate': 0.3625, 'primary_vs_secondary_accuracy_spread': 0.275, 'primary_closer_than_secondary_rate': 0.3375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.045637, 'direction_hit_rate': 0.3625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.076075, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 40, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.275, 'primary_mean_absolute_error': 0.055576, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.1875, 'secondary_hit_rate': 0.8125, 'primary_vs_secondary_accuracy_spread': -0.625, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.043024, 'direction_hit_rate': 0.8125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.069435, 'direction_hit_rate': 0.8125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 40, 'primary_hit_rate': 0.025, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.043823, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.0196`, avg `-0.003367`, median `-0.007814`
- 5d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.027326`, avg `-0.008472`, median `-0.021928`
- 10d: sample `8`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.040547`, avg `-0.005845`, median `-0.024095`
- 20d: sample `8`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.063174`, avg `-0.029979`, median `-0.036239`
- 60d: sample `8`, primary_hit `0.125`, primary_closer `0.625`, primary_mae `0.035331`, avg `0.045298`, median `0.034972`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.375`, primary_mae `0.022628`, avg `0.001166`, median `0.007638`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.028319`, avg `-7.6e-05`, median `-0.004615`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.049665`, avg `-0.001011`, median `-0.016669`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.073859`, avg `-0.015066`, median `-0.02913`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.5`, primary_mae `0.034619`, avg `0.059549`, median `0.062627`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.375`, primary_mae `0.022628`, avg `0.001166`, median `0.007638`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.028319`, avg `-7.6e-05`, median `-0.004615`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.049665`, avg `-0.001011`, median `-0.016669`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.073859`, avg `-0.015066`, median `-0.02913`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.5`, primary_mae `0.034619`, avg `0.059549`, median `0.062627`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.020437`, avg `-0.001518`, median `0.002709`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.026664`, avg `-0.002562`, median `-0.009466`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.425`, primary_mae `0.044944`, avg `-0.008626`, median `-0.017096`
- 20d: sample `80`, primary_hit `0.6375`, primary_closer `0.3375`, primary_mae `0.067789`, avg `-0.015896`, median `-0.03079`
- 60d: sample `80`, primary_hit `0.1875`, primary_closer `0.4125`, primary_mae `0.046588`, avg `0.062122`, median `0.064669`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.020437`, avg `-0.001518`, median `0.002709`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.026664`, avg `-0.002562`, median `-0.009466`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.425`, primary_mae `0.044944`, avg `-0.008626`, median `-0.017096`
- 20d: sample `80`, primary_hit `0.6375`, primary_closer `0.3375`, primary_mae `0.067789`, avg `-0.015896`, median `-0.03079`
- 60d: sample `80`, primary_hit `0.1875`, primary_closer `0.4125`, primary_mae `0.046588`, avg `0.062122`, median `0.064669`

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
- 3d: sample `60`, primary_hit `0.4`, primary_closer `0.45`, primary_mae `0.020065`, avg `0.001852`, median `0.007339`
- 5d: sample `60`, primary_hit `0.4833`, primary_closer `0.4667`, primary_mae `0.027286`, avg `0.002226`, median `0.001314`
- 10d: sample `60`, primary_hit `0.5667`, primary_closer `0.4333`, primary_mae `0.048566`, avg `-0.000749`, median `-0.011232`
- 20d: sample `60`, primary_hit `0.6`, primary_closer `0.35`, primary_mae `0.070416`, avg `-0.009204`, median `-0.027902`
- 60d: sample `60`, primary_hit `0.1`, primary_closer `0.4167`, primary_mae `0.041725`, avg `0.072565`, median `0.075295`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.020437`, avg `-0.001518`, median `0.002709`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.026664`, avg `-0.002562`, median `-0.009466`
- 10d: sample `80`, primary_hit `0.65`, primary_closer `0.425`, primary_mae `0.044944`, avg `-0.008626`, median `-0.017096`
- 20d: sample `80`, primary_hit `0.6375`, primary_closer `0.3375`, primary_mae `0.067789`, avg `-0.015896`, median `-0.03079`
- 60d: sample `80`, primary_hit `0.1875`, primary_closer `0.4125`, primary_mae `0.046588`, avg `0.062122`, median `0.064669`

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
