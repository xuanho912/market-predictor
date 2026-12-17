# Historical Replay Benchmark

Generated at: `2026-12-17T02:22:22.922570+00:00`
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
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.019703`
- secondary_mean_absolute_error: `0.018982`
- primary_error_advantage: `-0.000721`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5875`
- secondary_hit_rate: `0.4125`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.024517`
- secondary_mean_absolute_error: `0.02254`
- primary_error_advantage: `-0.001977`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.6375`
- secondary_hit_rate: `0.3625`
- primary_vs_secondary_accuracy_spread: `0.275`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.043821`
- secondary_mean_absolute_error: `0.035483`
- primary_error_advantage: `-0.008338`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.3125`
- primary_mean_absolute_error: `0.071248`
- secondary_mean_absolute_error: `0.049088`
- primary_error_advantage: `-0.02216`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.175`
- secondary_hit_rate: `0.825`
- primary_vs_secondary_accuracy_spread: `-0.65`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.052622`
- secondary_mean_absolute_error: `0.049589`
- primary_error_advantage: `-0.003033`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5375`, path_mae `0.019245`, as_primary `0`, as_primary_hit `None`, avg `-0.000869`, median `0.001618`
- 5d: sample `80`, direction_hit `0.4125`, path_mae `0.023591`, as_primary `0`, as_primary_hit `None`, avg `-0.003261`, median `-0.009635`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.036358`, as_primary `0`, as_primary_hit `None`, avg `-0.009084`, median `-0.016332`
- 20d: sample `80`, direction_hit `0.425`, path_mae `0.051494`, as_primary `0`, as_primary_hit `None`, avg `-0.008584`, median `-0.026328`
- 60d: sample `80`, direction_hit `0.825`, path_mae `0.054868`, as_primary `0`, as_primary_hit `None`, avg `0.069858`, median `0.071282`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5375`, path_mae `0.019843`, as_primary `0`, as_primary_hit `None`, avg `-0.000869`, median `0.001618`
- 5d: sample `80`, direction_hit `0.4125`, path_mae `0.026364`, as_primary `0`, as_primary_hit `None`, avg `-0.003261`, median `-0.009635`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.045715`, as_primary `0`, as_primary_hit `None`, avg `-0.009084`, median `-0.016332`
- 20d: sample `80`, direction_hit `0.425`, path_mae `0.080639`, as_primary `0`, as_primary_hit `None`, avg `-0.008584`, median `-0.026328`
- 60d: sample `80`, direction_hit `0.825`, path_mae `0.078065`, as_primary `0`, as_primary_hit `None`, avg `0.069858`, median `0.071282`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.019703`, as_primary `80`, as_primary_hit `0.5375`, avg `-0.000869`, median `0.001618`
- 5d: sample `80`, direction_hit `0.5875`, path_mae `0.024517`, as_primary `80`, as_primary_hit `0.4125`, avg `-0.003261`, median `-0.009635`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.043821`, as_primary `80`, as_primary_hit `0.3625`, avg `-0.009084`, median `-0.016332`
- 20d: sample `80`, direction_hit `0.575`, path_mae `0.071248`, as_primary `80`, as_primary_hit `0.425`, avg `-0.008584`, median `-0.026328`
- 60d: sample `80`, direction_hit `0.175`, path_mae `0.052622`, as_primary `80`, as_primary_hit `0.825`, avg `0.069858`, median `0.071282`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5375`, path_mae `0.018982`, as_primary `0`, as_primary_hit `None`, avg `-0.000869`, median `0.001618`
- 5d: sample `80`, direction_hit `0.4125`, path_mae `0.02254`, as_primary `0`, as_primary_hit `None`, avg `-0.003261`, median `-0.009635`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.035483`, as_primary `0`, as_primary_hit `None`, avg `-0.009084`, median `-0.016332`
- 20d: sample `80`, direction_hit `0.425`, path_mae `0.049088`, as_primary `0`, as_primary_hit `None`, avg `-0.008584`, median `-0.026328`
- 60d: sample `80`, direction_hit `0.825`, path_mae `0.049589`, as_primary `0`, as_primary_hit `None`, avg `0.069858`, median `0.071282`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4625`, primary_mae `0.019703`, avg `-0.000869`, median `0.001618`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.375`, primary_mae `0.024517`, avg `-0.003261`, median `-0.009635`
- 10d: sample `80`, primary_hit `0.6375`, primary_closer `0.3875`, primary_mae `0.043821`, avg `-0.009084`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.3125`, primary_mae `0.071248`, avg `-0.008584`, median `-0.026328`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.4375`, primary_mae `0.052622`, avg `0.069858`, median `0.071282`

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
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4625`, primary_mae `0.019703`, avg `-0.000869`, median `0.001618`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.375`, primary_mae `0.024517`, avg `-0.003261`, median `-0.009635`
- 10d: sample `80`, primary_hit `0.6375`, primary_closer `0.3875`, primary_mae `0.043821`, avg `-0.009084`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.3125`, primary_mae `0.071248`, avg `-0.008584`, median `-0.026328`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.4375`, primary_mae `0.052622`, avg `0.069858`, median `0.071282`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.019703, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.024517, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6375, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.043821, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.3125, 'primary_mean_absolute_error': 0.071248, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.175, 'primary_closer_than_secondary_rate': 0.4375, 'primary_mean_absolute_error': 0.052622, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018982, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019843, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.019703, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02254, 'direction_hit_rate': 0.4125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026364, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.024517, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6375, 'secondary_hit_rate': 0.3625, 'primary_vs_secondary_accuracy_spread': 0.275, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.035483, 'direction_hit_rate': 0.3625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.045715, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6375, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.043821, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.3125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.049088, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.080639, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.3125, 'primary_mean_absolute_error': 0.071248, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.175, 'secondary_hit_rate': 0.825, 'primary_vs_secondary_accuracy_spread': -0.65, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.049589, 'direction_hit_rate': 0.825}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.078065, 'direction_hit_rate': 0.825}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.175, 'primary_closer_than_secondary_rate': 0.4375, 'primary_mean_absolute_error': 0.052622, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.0171`, avg `-0.005866`, median `-0.007814`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.019658`, avg `-0.016363`, median `-0.021928`
- 10d: sample `8`, primary_hit `0.875`, primary_closer `0.75`, primary_mae `0.033798`, avg `-0.028968`, median `-0.027965`
- 20d: sample `8`, primary_hit `0.875`, primary_closer `0.625`, primary_mae `0.045989`, avg `-0.048543`, median `-0.05232`
- 60d: sample `8`, primary_hit `0.125`, primary_closer `0.75`, primary_mae `0.030722`, avg `0.040688`, median `0.034972`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.019238`, avg `0.002117`, median `0.007638`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.024278`, avg `-0.002776`, median `-0.012075`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.4375`, primary_mae `0.048769`, avg `-0.001907`, median `-0.009312`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.082639`, avg `-0.006287`, median `-0.003714`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.4375`, primary_mae `0.040591`, avg `0.070361`, median `0.067424`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.018938`, avg `0.007083`, median `0.00861`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.3125`, primary_mae `0.032621`, avg `0.00845`, median `0.006638`
- 10d: sample `16`, primary_hit `0.5625`, primary_closer `0.375`, primary_mae `0.060408`, avg `-0.00035`, median `-0.006867`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.082061`, avg `0.006163`, median `-0.028587`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.3125`, primary_mae `0.054228`, avg `0.126698`, median `0.119703`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4625`, primary_mae `0.019703`, avg `-0.000869`, median `0.001618`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.375`, primary_mae `0.024517`, avg `-0.003261`, median `-0.009635`
- 10d: sample `80`, primary_hit `0.6375`, primary_closer `0.3875`, primary_mae `0.043821`, avg `-0.009084`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.3125`, primary_mae `0.071248`, avg `-0.008584`, median `-0.026328`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.4375`, primary_mae `0.052622`, avg `0.069858`, median `0.071282`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4625`, primary_mae `0.019703`, avg `-0.000869`, median `0.001618`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.375`, primary_mae `0.024517`, avg `-0.003261`, median `-0.009635`
- 10d: sample `80`, primary_hit `0.6375`, primary_closer `0.3875`, primary_mae `0.043821`, avg `-0.009084`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.3125`, primary_mae `0.071248`, avg `-0.008584`, median `-0.026328`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.4375`, primary_mae `0.052622`, avg `0.069858`, median `0.071282`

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
- 3d: sample `60`, primary_hit `0.4333`, primary_closer `0.4667`, primary_mae `0.017954`, avg `0.000885`, median `0.004361`
- 5d: sample `60`, primary_hit `0.5333`, primary_closer `0.3833`, primary_mae `0.025422`, avg `-0.000157`, median `-0.005383`
- 10d: sample `60`, primary_hit `0.5833`, primary_closer `0.3833`, primary_mae `0.044231`, avg `-0.003708`, median `-0.011232`
- 20d: sample `60`, primary_hit `0.55`, primary_closer `0.3167`, primary_mae `0.072033`, avg `-0.003228`, median `-0.022787`
- 60d: sample `60`, primary_hit `0.1`, primary_closer `0.4`, primary_mae `0.046778`, avg `0.07872`, median `0.081541`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4625`, primary_mae `0.019703`, avg `-0.000869`, median `0.001618`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.375`, primary_mae `0.024517`, avg `-0.003261`, median `-0.009635`
- 10d: sample `80`, primary_hit `0.6375`, primary_closer `0.3875`, primary_mae `0.043821`, avg `-0.009084`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.3125`, primary_mae `0.071248`, avg `-0.008584`, median `-0.026328`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.4375`, primary_mae `0.052622`, avg `0.069858`, median `0.071282`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4625`, primary_closer `0.4625`, primary_mae `0.019703`, avg `-0.000869`, median `0.001618`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.375`, primary_mae `0.024517`, avg `-0.003261`, median `-0.009635`
- 10d: sample `80`, primary_hit `0.6375`, primary_closer `0.3875`, primary_mae `0.043821`, avg `-0.009084`, median `-0.016332`
- 20d: sample `80`, primary_hit `0.575`, primary_closer `0.3125`, primary_mae `0.071248`, avg `-0.008584`, median `-0.026328`
- 60d: sample `80`, primary_hit `0.175`, primary_closer `0.4375`, primary_mae `0.052622`, avg `0.069858`, median `0.071282`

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
