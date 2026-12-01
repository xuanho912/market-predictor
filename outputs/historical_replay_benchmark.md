# Historical Replay Benchmark

Generated at: `2026-12-01T11:18:24.470611+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `PROMISING`
Overfit warning: `{'level': 'medium', 'reasons': ['high signal confirmation is mixed or not better in historical replay'], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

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
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.525`
- primary_mean_absolute_error: `0.023873`
- secondary_mean_absolute_error: `0.022652`
- primary_error_advantage: `-0.001221`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.65`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5`
- secondary_hit_rate: `0.5`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.575`
- primary_mean_absolute_error: `0.027059`
- secondary_mean_absolute_error: `0.026955`
- primary_error_advantage: `-0.000104`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.7`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.5875`
- primary_mean_absolute_error: `0.031714`
- secondary_mean_absolute_error: `0.037869`
- primary_error_advantage: `0.006155`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.6`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.057893`
- secondary_mean_absolute_error: `0.054422`
- primary_error_advantage: `-0.003471`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.45`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.45`
- primary_vs_secondary_accuracy_spread: `0.1`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.089609`
- secondary_mean_absolute_error: `0.101658`
- primary_error_advantage: `0.012049`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.475`, path_mae `0.020422`, as_primary `0`, as_primary_hit `None`, avg `0.001469`, median `-0.003137`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.022537`, as_primary `0`, as_primary_hit `None`, avg `0.00117`, median `-4.9e-05`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.030575`, as_primary `0`, as_primary_hit `None`, avg `0.007104`, median `-0.001965`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.042327`, as_primary `0`, as_primary_hit `None`, avg `0.009366`, median `0.005521`
- 60d: sample `80`, direction_hit `0.45`, path_mae `0.087613`, as_primary `0`, as_primary_hit `None`, avg `-0.000947`, median `-0.006884`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.475`, path_mae `0.022652`, as_primary `0`, as_primary_hit `None`, avg `0.001469`, median `-0.003137`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.027912`, as_primary `0`, as_primary_hit `None`, avg `0.00117`, median `-4.9e-05`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.04158`, as_primary `0`, as_primary_hit `None`, avg `0.007104`, median `-0.001965`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.067984`, as_primary `0`, as_primary_hit `None`, avg `0.009366`, median `0.005521`
- 60d: sample `80`, direction_hit `0.45`, path_mae `0.109991`, as_primary `0`, as_primary_hit `None`, avg `-0.000947`, median `-0.006884`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.525`, path_mae `0.023873`, as_primary `80`, as_primary_hit `0.475`, avg `0.001469`, median `-0.003137`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.027059`, as_primary `80`, as_primary_hit `0.5`, avg `0.00117`, median `-4.9e-05`
- 10d: sample `80`, direction_hit `0.525`, path_mae `0.031714`, as_primary `80`, as_primary_hit `0.475`, avg `0.007104`, median `-0.001965`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.057893`, as_primary `80`, as_primary_hit `0.525`, avg `0.009366`, median `0.005521`
- 60d: sample `80`, direction_hit `0.55`, path_mae `0.089609`, as_primary `80`, as_primary_hit `0.45`, avg `-0.000947`, median `-0.006884`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.475`, path_mae `0.019117`, as_primary `0`, as_primary_hit `None`, avg `0.001469`, median `-0.003137`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.021068`, as_primary `0`, as_primary_hit `None`, avg `0.00117`, median `-4.9e-05`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.027479`, as_primary `0`, as_primary_hit `None`, avg `0.007104`, median `-0.001965`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.038536`, as_primary `0`, as_primary_hit `None`, avg `0.009366`, median `0.005521`
- 60d: sample `80`, direction_hit `0.45`, path_mae `0.078299`, as_primary `0`, as_primary_hit `None`, avg `-0.000947`, median `-0.006884`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.525`, primary_closer `0.525`, primary_mae `0.023873`, avg `0.001469`, median `-0.003137`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.027059`, avg `0.00117`, median `-4.9e-05`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5875`, primary_mae `0.031714`, avg `0.007104`, median `-0.001965`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.4625`, primary_mae `0.057893`, avg `0.009366`, median `0.005521`
- 60d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.089609`, avg `-0.000947`, median `-0.006884`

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
- 3d: sample `80`, primary_hit `0.525`, primary_closer `0.525`, primary_mae `0.023873`, avg `0.001469`, median `-0.003137`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.027059`, avg `0.00117`, median `-4.9e-05`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5875`, primary_mae `0.031714`, avg `0.007104`, median `-0.001965`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.4625`, primary_mae `0.057893`, avg `0.009366`, median `0.005521`
- 60d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.089609`, avg `-0.000947`, median `-0.006884`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.023873, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.027059, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.5875, 'primary_mean_absolute_error': 0.031714, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.057893, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.089609, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.525, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019117, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023873, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.023873, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.575, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021068, 'direction_hit_rate': 0.5}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027912, 'direction_hit_rate': 0.5}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.027059, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.5875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027479, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.04158, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.5875, 'primary_mean_absolute_error': 0.031714, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.038536, 'direction_hit_rate': 0.525}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.067984, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.057893, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_vs_secondary_accuracy_spread': 0.1, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.078299, 'direction_hit_rate': 0.45}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.109991, 'direction_hit_rate': 0.45}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.089609, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.038621`, avg `0.005528`, median `0.014823`
- 5d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.03761`, avg `0.002674`, median `0.013291`
- 10d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.031235`, avg `0.008798`, median `-0.005827`
- 20d: sample `8`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.036856`, avg `-0.021091`, median `-0.018312`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.092132`, avg `-0.055212`, median `-0.017031`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.3125`, primary_mae `0.038412`, avg `0.005767`, median `0.006067`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.3125`, primary_mae `0.04275`, avg `0.011611`, median `0.01539`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.045822`, avg `0.020907`, median `0.011219`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.076699`, avg `0.017317`, median `-0.012734`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.375`, primary_mae `0.107236`, avg `0.017963`, median `0.004007`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.018964`, avg `-0.003305`, median `-0.004194`
- 5d: sample `16`, primary_hit `0.625`, primary_closer `0.75`, primary_mae `0.019408`, avg `-0.004487`, median `-0.006463`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.8125`, primary_mae `0.02466`, avg `-0.005654`, median `-0.011819`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.6875`, primary_mae `0.044538`, avg `-0.006082`, median `-0.01327`
- 60d: sample `16`, primary_hit `0.875`, primary_closer `0.875`, primary_mae `0.066999`, avg `-0.047689`, median `-0.035129`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.525`, primary_closer `0.525`, primary_mae `0.023873`, avg `0.001469`, median `-0.003137`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.027059`, avg `0.00117`, median `-4.9e-05`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5875`, primary_mae `0.031714`, avg `0.007104`, median `-0.001965`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.4625`, primary_mae `0.057893`, avg `0.009366`, median `0.005521`
- 60d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.089609`, avg `-0.000947`, median `-0.006884`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.525`, primary_closer `0.525`, primary_mae `0.023873`, avg `0.001469`, median `-0.003137`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.027059`, avg `0.00117`, median `-4.9e-05`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5875`, primary_mae `0.031714`, avg `0.007104`, median `-0.001965`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.4625`, primary_mae `0.057893`, avg `0.009366`, median `0.005521`
- 60d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.089609`, avg `-0.000947`, median `-0.006884`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.6`, primary_closer `0.6167`, primary_mae `0.017521`, avg `-0.001974`, median `-0.004667`
- 5d: sample `60`, primary_hit `0.5833`, primary_closer `0.6833`, primary_mae `0.020235`, avg `-0.00432`, median `-0.004648`
- 10d: sample `60`, primary_hit `0.5667`, primary_closer `0.6333`, primary_mae `0.026101`, avg `0.000507`, median `-0.005071`
- 20d: sample `60`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.05212`, avg `0.006707`, median `0.007944`
- 60d: sample `60`, primary_hit `0.5667`, primary_closer `0.5833`, primary_mae `0.081402`, avg `0.003609`, median `-0.006884`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.25`, primary_mae `0.04293`, avg `0.011798`, median `0.01914`
- 5d: sample `20`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.047531`, avg `0.017642`, median `0.019597`
- 10d: sample `20`, primary_hit `0.4`, primary_closer `0.45`, primary_mae `0.048555`, avg `0.026895`, median `0.020204`
- 20d: sample `20`, primary_hit `0.55`, primary_closer `0.35`, primary_mae `0.075213`, avg `0.017344`, median `-0.006676`
- 60d: sample `20`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.114231`, avg `-0.014617`, median `-0.004011`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.525`, primary_closer `0.525`, primary_mae `0.023873`, avg `0.001469`, median `-0.003137`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.027059`, avg `0.00117`, median `-4.9e-05`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5875`, primary_mae `0.031714`, avg `0.007104`, median `-0.001965`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.4625`, primary_mae `0.057893`, avg `0.009366`, median `0.005521`
- 60d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.089609`, avg `-0.000947`, median `-0.006884`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.525`, primary_closer `0.525`, primary_mae `0.023873`, avg `0.001469`, median `-0.003137`
- 5d: sample `80`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.027059`, avg `0.00117`, median `-4.9e-05`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5875`, primary_mae `0.031714`, avg `0.007104`, median `-0.001965`
- 20d: sample `80`, primary_hit `0.475`, primary_closer `0.4625`, primary_mae `0.057893`, avg `0.009366`, median `0.005521`
- 60d: sample `80`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.089609`, avg `-0.000947`, median `-0.006884`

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
