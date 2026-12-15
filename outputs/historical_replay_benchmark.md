# Historical Replay Benchmark

Generated at: `2026-12-15T20:23:33.639044+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `FAIL`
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
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.3125`
- primary_mean_absolute_error: `0.025144`
- secondary_mean_absolute_error: `0.019109`
- primary_error_advantage: `-0.006035`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.02983`
- secondary_mean_absolute_error: `0.024181`
- primary_error_advantage: `-0.005649`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.3625`
- secondary_hit_rate: `0.6375`
- primary_vs_secondary_accuracy_spread: `-0.275`
- primary_closer_than_secondary_rate: `0.3125`
- primary_mean_absolute_error: `0.042856`
- secondary_mean_absolute_error: `0.029174`
- primary_error_advantage: `-0.013682`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.275`
- secondary_hit_rate: `0.725`
- primary_vs_secondary_accuracy_spread: `-0.45`
- primary_closer_than_secondary_rate: `0.325`
- primary_mean_absolute_error: `0.055453`
- secondary_mean_absolute_error: `0.03735`
- primary_error_advantage: `-0.018103`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.0625`
- secondary_hit_rate: `0.9375`
- primary_vs_secondary_accuracy_spread: `-0.875`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.048659`
- secondary_mean_absolute_error: `0.04109`
- primary_error_advantage: `-0.007569`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.019792`, as_primary `0`, as_primary_hit `None`, avg `0.003428`, median `0.004899`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.026512`, as_primary `0`, as_primary_hit `None`, avg `0.007125`, median `0.003925`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.031767`, as_primary `0`, as_primary_hit `None`, avg `0.013244`, median `0.011364`
- 20d: sample `80`, direction_hit `0.725`, path_mae `0.04223`, as_primary `0`, as_primary_hit `None`, avg `0.027109`, median `0.024938`
- 60d: sample `80`, direction_hit `0.9375`, path_mae `0.042774`, as_primary `0`, as_primary_hit `None`, avg `0.080914`, median `0.07359`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.021352`, as_primary `0`, as_primary_hit `None`, avg `0.003428`, median `0.004899`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.032144`, as_primary `0`, as_primary_hit `None`, avg `0.007125`, median `0.003925`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.039372`, as_primary `0`, as_primary_hit `None`, avg `0.013244`, median `0.011364`
- 20d: sample `80`, direction_hit `0.725`, path_mae `0.0622`, as_primary `0`, as_primary_hit `None`, avg `0.027109`, median `0.024938`
- 60d: sample `80`, direction_hit `0.9375`, path_mae `0.050208`, as_primary `0`, as_primary_hit `None`, avg `0.080914`, median `0.07359`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.025144`, as_primary `80`, as_primary_hit `0.575`, avg `0.003428`, median `0.004899`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.02983`, as_primary `80`, as_primary_hit `0.525`, avg `0.007125`, median `0.003925`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.042856`, as_primary `80`, as_primary_hit `0.6375`, avg `0.013244`, median `0.011364`
- 20d: sample `80`, direction_hit `0.275`, path_mae `0.055453`, as_primary `80`, as_primary_hit `0.725`, avg `0.027109`, median `0.024938`
- 60d: sample `80`, direction_hit `0.0625`, path_mae `0.048659`, as_primary `80`, as_primary_hit `0.9375`, avg `0.080914`, median `0.07359`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.019109`, as_primary `0`, as_primary_hit `None`, avg `0.003428`, median `0.004899`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.024181`, as_primary `0`, as_primary_hit `None`, avg `0.007125`, median `0.003925`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.029174`, as_primary `0`, as_primary_hit `None`, avg `0.013244`, median `0.011364`
- 20d: sample `80`, direction_hit `0.725`, path_mae `0.03735`, as_primary `0`, as_primary_hit `None`, avg `0.027109`, median `0.024938`
- 60d: sample `80`, direction_hit `0.9375`, path_mae `0.04109`, as_primary `0`, as_primary_hit `None`, avg `0.080914`, median `0.07359`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.3125`, primary_mae `0.025144`, avg `0.003428`, median `0.004899`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.02983`, avg `0.007125`, median `0.003925`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.3125`, primary_mae `0.042856`, avg `0.013244`, median `0.011364`
- 20d: sample `80`, primary_hit `0.275`, primary_closer `0.325`, primary_mae `0.055453`, avg `0.027109`, median `0.024938`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.3875`, primary_mae `0.048659`, avg `0.080914`, median `0.07359`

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
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.3125`, primary_mae `0.025144`, avg `0.003428`, median `0.004899`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.02983`, avg `0.007125`, median `0.003925`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.3125`, primary_mae `0.042856`, avg `0.013244`, median `0.011364`
- 20d: sample `80`, primary_hit `0.275`, primary_closer `0.325`, primary_mae `0.055453`, avg `0.027109`, median `0.024938`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.3875`, primary_mae `0.048659`, avg `0.080914`, median `0.07359`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.3125, 'primary_mean_absolute_error': 0.025144, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.02983, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3625, 'primary_closer_than_secondary_rate': 0.3125, 'primary_mean_absolute_error': 0.042856, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.275, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.055453, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.0625, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.048659, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.3125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019109, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025144, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.3125, 'primary_mean_absolute_error': 0.025144, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024181, 'direction_hit_rate': 0.525}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.032144, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.02983, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_vs_secondary_accuracy_spread': -0.275, 'primary_closer_than_secondary_rate': 0.3125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029174, 'direction_hit_rate': 0.6375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.042856, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3625, 'primary_closer_than_secondary_rate': 0.3125, 'primary_mean_absolute_error': 0.042856, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.275, 'secondary_hit_rate': 0.725, 'primary_vs_secondary_accuracy_spread': -0.45, 'primary_closer_than_secondary_rate': 0.325, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.03735, 'direction_hit_rate': 0.725}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.0622, 'direction_hit_rate': 0.725}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.275, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.055453, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.0625, 'secondary_hit_rate': 0.9375, 'primary_vs_secondary_accuracy_spread': -0.875, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.04109, 'direction_hit_rate': 0.9375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.050208, 'direction_hit_rate': 0.9375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.0625, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.048659, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.019759`, avg `0.001611`, median `0.00457`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.028838`, avg `0.001319`, median `0.003817`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.06536`, avg `0.000341`, median `0.00702`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.052843`, avg `0.036299`, median `0.024076`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.375`, primary_mae `0.059711`, avg `0.089016`, median `0.077953`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.021441`, avg `0.002625`, median `0.00564`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.027762`, avg `0.001178`, median `-4.8e-05`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.069814`, avg `0.006636`, median `0.016414`
- 20d: sample `16`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.054241`, avg `0.039522`, median `0.024076`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.5`, primary_mae `0.06359`, avg `0.087798`, median `0.066094`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.3125`, primary_closer `0.3125`, primary_mae `0.036146`, avg `0.005682`, median `0.017403`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.039109`, avg `0.019314`, median `0.010244`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.042836`, avg `0.018695`, median `0.020415`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.375`, primary_mae `0.064164`, avg `-0.002689`, median `-0.013772`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.375`, primary_mae `0.045714`, avg `0.095092`, median `0.100553`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.3125`, primary_mae `0.025144`, avg `0.003428`, median `0.004899`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.02983`, avg `0.007125`, median `0.003925`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.3125`, primary_mae `0.042856`, avg `0.013244`, median `0.011364`
- 20d: sample `80`, primary_hit `0.275`, primary_closer `0.325`, primary_mae `0.055453`, avg `0.027109`, median `0.024938`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.3875`, primary_mae `0.048659`, avg `0.080914`, median `0.07359`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.3125`, primary_mae `0.025144`, avg `0.003428`, median `0.004899`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.02983`, avg `0.007125`, median `0.003925`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.3125`, primary_mae `0.042856`, avg `0.013244`, median `0.011364`
- 20d: sample `80`, primary_hit `0.275`, primary_closer `0.325`, primary_mae `0.055453`, avg `0.027109`, median `0.024938`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.3875`, primary_mae `0.048659`, avg `0.080914`, median `0.07359`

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
- 3d: sample `60`, primary_hit `0.4333`, primary_closer `0.2833`, primary_mae `0.026238`, avg `0.003234`, median `0.003184`
- 5d: sample `60`, primary_hit `0.4833`, primary_closer `0.3833`, primary_mae `0.029075`, avg `0.007294`, median `0.003925`
- 10d: sample `60`, primary_hit `0.3833`, primary_closer `0.35`, primary_mae `0.03167`, avg `0.012072`, median `0.007021`
- 20d: sample `60`, primary_hit `0.3`, primary_closer `0.2833`, primary_mae `0.053506`, avg `0.020431`, median `0.023818`
- 60d: sample `60`, primary_hit `0.0667`, primary_closer `0.3667`, primary_mae `0.041183`, avg `0.075715`, median `0.07359`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.3125`, primary_mae `0.025144`, avg `0.003428`, median `0.004899`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.02983`, avg `0.007125`, median `0.003925`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.3125`, primary_mae `0.042856`, avg `0.013244`, median `0.011364`
- 20d: sample `80`, primary_hit `0.275`, primary_closer `0.325`, primary_mae `0.055453`, avg `0.027109`, median `0.024938`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.3875`, primary_mae `0.048659`, avg `0.080914`, median `0.07359`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.3125`, primary_mae `0.025144`, avg `0.003428`, median `0.004899`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.02983`, avg `0.007125`, median `0.003925`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.3125`, primary_mae `0.042856`, avg `0.013244`, median `0.011364`
- 20d: sample `80`, primary_hit `0.275`, primary_closer `0.325`, primary_mae `0.055453`, avg `0.027109`, median `0.024938`
- 60d: sample `80`, primary_hit `0.0625`, primary_closer `0.3875`, primary_mae `0.048659`, avg `0.080914`, median `0.07359`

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
