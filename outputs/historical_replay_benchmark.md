# Historical Replay Benchmark

Generated at: `2026-12-15T15:41:46.523360+00:00`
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
- primary_hit_rate: `0.3875`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `-0.225`
- primary_closer_than_secondary_rate: `0.25`
- primary_mean_absolute_error: `0.028384`
- secondary_mean_absolute_error: `0.018181`
- primary_error_advantage: `-0.010203`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.031533`
- secondary_mean_absolute_error: `0.024289`
- primary_error_advantage: `-0.007244`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.375`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `-0.2375`
- primary_closer_than_secondary_rate: `0.3`
- primary_mean_absolute_error: `0.044004`
- secondary_mean_absolute_error: `0.028817`
- primary_error_advantage: `-0.015187`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.2875`
- secondary_hit_rate: `0.7125`
- primary_vs_secondary_accuracy_spread: `-0.425`
- primary_closer_than_secondary_rate: `0.325`
- primary_mean_absolute_error: `0.055275`
- secondary_mean_absolute_error: `0.037573`
- primary_error_advantage: `-0.017702`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.075`
- secondary_hit_rate: `0.925`
- primary_vs_secondary_accuracy_spread: `-0.85`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.045332`
- secondary_mean_absolute_error: `0.039956`
- primary_error_advantage: `-0.005376`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6125`, path_mae `0.018437`, as_primary `0`, as_primary_hit `None`, avg `0.004212`, median `0.0059`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.02612`, as_primary `0`, as_primary_hit `None`, avg `0.007052`, median `0.003925`
- 10d: sample `80`, direction_hit `0.6125`, path_mae `0.030787`, as_primary `0`, as_primary_hit `None`, avg `0.012371`, median `0.008243`
- 20d: sample `80`, direction_hit `0.7125`, path_mae `0.042009`, as_primary `0`, as_primary_hit `None`, avg `0.025118`, median `0.023818`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.041879`, as_primary `0`, as_primary_hit `None`, avg `0.07648`, median `0.072627`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6125`, path_mae `0.020143`, as_primary `0`, as_primary_hit `None`, avg `0.004212`, median `0.0059`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.03229`, as_primary `0`, as_primary_hit `None`, avg `0.007052`, median `0.003925`
- 10d: sample `80`, direction_hit `0.6125`, path_mae `0.038433`, as_primary `0`, as_primary_hit `None`, avg `0.012371`, median `0.008243`
- 20d: sample `80`, direction_hit `0.7125`, path_mae `0.061282`, as_primary `0`, as_primary_hit `None`, avg `0.025118`, median `0.023818`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.048464`, as_primary `0`, as_primary_hit `None`, avg `0.07648`, median `0.072627`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3875`, path_mae `0.028384`, as_primary `80`, as_primary_hit `0.6125`, avg `0.004212`, median `0.0059`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.031533`, as_primary `80`, as_primary_hit `0.525`, avg `0.007052`, median `0.003925`
- 10d: sample `80`, direction_hit `0.375`, path_mae `0.044004`, as_primary `80`, as_primary_hit `0.6125`, avg `0.012371`, median `0.008243`
- 20d: sample `80`, direction_hit `0.2875`, path_mae `0.055275`, as_primary `80`, as_primary_hit `0.7125`, avg `0.025118`, median `0.023818`
- 60d: sample `80`, direction_hit `0.075`, path_mae `0.045332`, as_primary `80`, as_primary_hit `0.925`, avg `0.07648`, median `0.072627`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6125`, path_mae `0.018181`, as_primary `0`, as_primary_hit `None`, avg `0.004212`, median `0.0059`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.024289`, as_primary `0`, as_primary_hit `None`, avg `0.007052`, median `0.003925`
- 10d: sample `80`, direction_hit `0.6125`, path_mae `0.028817`, as_primary `0`, as_primary_hit `None`, avg `0.012371`, median `0.008243`
- 20d: sample `80`, direction_hit `0.7125`, path_mae `0.037573`, as_primary `0`, as_primary_hit `None`, avg `0.025118`, median `0.023818`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.039956`, as_primary `0`, as_primary_hit `None`, avg `0.07648`, median `0.072627`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3875`, primary_closer `0.25`, primary_mae `0.028384`, avg `0.004212`, median `0.0059`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.031533`, avg `0.007052`, median `0.003925`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.3`, primary_mae `0.044004`, avg `0.012371`, median `0.008243`
- 20d: sample `80`, primary_hit `0.2875`, primary_closer `0.325`, primary_mae `0.055275`, avg `0.025118`, median `0.023818`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3625`, primary_mae `0.045332`, avg `0.07648`, median `0.072627`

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
- 3d: sample `80`, primary_hit `0.3875`, primary_closer `0.25`, primary_mae `0.028384`, avg `0.004212`, median `0.0059`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.031533`, avg `0.007052`, median `0.003925`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.3`, primary_mae `0.044004`, avg `0.012371`, median `0.008243`
- 20d: sample `80`, primary_hit `0.2875`, primary_closer `0.325`, primary_mae `0.055275`, avg `0.025118`, median `0.023818`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3625`, primary_mae `0.045332`, avg `0.07648`, median `0.072627`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.028384, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.031533, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.375, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.044004, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.2875, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.055275, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.075, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.045332, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': -0.225, 'primary_closer_than_secondary_rate': 0.25, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018181, 'direction_hit_rate': 0.6125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028384, 'direction_hit_rate': 0.3875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.028384, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024289, 'direction_hit_rate': 0.525}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.03229, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.031533, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.375, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': -0.2375, 'primary_closer_than_secondary_rate': 0.3, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028817, 'direction_hit_rate': 0.6125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.044004, 'direction_hit_rate': 0.375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.375, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.044004, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.2875, 'secondary_hit_rate': 0.7125, 'primary_vs_secondary_accuracy_spread': -0.425, 'primary_closer_than_secondary_rate': 0.325, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037573, 'direction_hit_rate': 0.7125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.061282, 'direction_hit_rate': 0.7125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.2875, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.055275, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.075, 'secondary_hit_rate': 0.925, 'primary_vs_secondary_accuracy_spread': -0.85, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.039956, 'direction_hit_rate': 0.925}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048464, 'direction_hit_rate': 0.925}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.075, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.045332, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.020684`, avg `0.001632`, median `0.00457`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.031616`, avg `0.002447`, median `0.003817`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.067679`, avg `0.016304`, median `0.012703`
- 20d: sample `8`, primary_hit `0.125`, primary_closer `0.375`, primary_mae `0.055523`, avg `0.038295`, median `0.024076`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.375`, primary_mae `0.056672`, avg `0.089993`, median `0.077953`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.375`, primary_mae `0.019336`, avg `0.000382`, median `0.00564`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.030782`, avg `0.000485`, median `-4.8e-05`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.072093`, avg `0.004553`, median `0.011784`
- 20d: sample `16`, primary_hit `0.25`, primary_closer `0.4375`, primary_mae `0.051177`, avg `0.035774`, median `0.016362`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.5625`, primary_mae `0.050914`, avg `0.076483`, median `0.06018`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.3125`, primary_closer `0.25`, primary_mae `0.040004`, avg `0.00749`, median `0.023218`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.4375`, primary_mae `0.042684`, avg `0.022889`, median `0.03073`
- 10d: sample `16`, primary_hit `0.1875`, primary_closer `0.3125`, primary_mae `0.043589`, avg `0.024619`, median `0.032798`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.4375`, primary_mae `0.071132`, avg `0.004279`, median `-0.013772`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.375`, primary_mae `0.051309`, avg `0.089498`, median `0.100553`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3875`, primary_closer `0.25`, primary_mae `0.028384`, avg `0.004212`, median `0.0059`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.031533`, avg `0.007052`, median `0.003925`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.3`, primary_mae `0.044004`, avg `0.012371`, median `0.008243`
- 20d: sample `80`, primary_hit `0.2875`, primary_closer `0.325`, primary_mae `0.055275`, avg `0.025118`, median `0.023818`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3625`, primary_mae `0.045332`, avg `0.07648`, median `0.072627`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3875`, primary_closer `0.25`, primary_mae `0.028384`, avg `0.004212`, median `0.0059`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.031533`, avg `0.007052`, median `0.003925`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.3`, primary_mae `0.044004`, avg `0.012371`, median `0.008243`
- 20d: sample `80`, primary_hit `0.2875`, primary_closer `0.325`, primary_mae `0.055275`, avg `0.025118`, median `0.023818`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3625`, primary_mae `0.045332`, avg `0.07648`, median `0.072627`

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
- 3d: sample `60`, primary_hit `0.3833`, primary_closer `0.2167`, primary_mae `0.030855`, avg `0.004482`, median `0.007017`
- 5d: sample `60`, primary_hit `0.4833`, primary_closer `0.3833`, primary_mae `0.029773`, avg `0.007378`, median `0.003925`
- 10d: sample `60`, primary_hit `0.3833`, primary_closer `0.3333`, primary_mae `0.032452`, avg `0.01171`, median `0.006532`
- 20d: sample `60`, primary_hit `0.3`, primary_closer `0.3`, primary_mae `0.054339`, avg `0.019092`, median `0.023818`
- 60d: sample `60`, primary_hit `0.0833`, primary_closer `0.3167`, primary_mae `0.04018`, avg `0.071898`, median `0.07289`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3875`, primary_closer `0.25`, primary_mae `0.028384`, avg `0.004212`, median `0.0059`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.031533`, avg `0.007052`, median `0.003925`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.3`, primary_mae `0.044004`, avg `0.012371`, median `0.008243`
- 20d: sample `80`, primary_hit `0.2875`, primary_closer `0.325`, primary_mae `0.055275`, avg `0.025118`, median `0.023818`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3625`, primary_mae `0.045332`, avg `0.07648`, median `0.072627`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3875`, primary_closer `0.25`, primary_mae `0.028384`, avg `0.004212`, median `0.0059`
- 5d: sample `80`, primary_hit `0.475`, primary_closer `0.375`, primary_mae `0.031533`, avg `0.007052`, median `0.003925`
- 10d: sample `80`, primary_hit `0.375`, primary_closer `0.3`, primary_mae `0.044004`, avg `0.012371`, median `0.008243`
- 20d: sample `80`, primary_hit `0.2875`, primary_closer `0.325`, primary_mae `0.055275`, avg `0.025118`, median `0.023818`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3625`, primary_mae `0.045332`, avg `0.07648`, median `0.072627`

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
