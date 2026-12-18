# Historical Replay Benchmark

Generated at: `2026-12-18T23:49:00.442384+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `PROMISING`
Overfit warning: `{'level': 'low', 'reasons': [], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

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
- primary_hit_rate: `0.6`
- secondary_hit_rate: `0.4`
- primary_vs_secondary_accuracy_spread: `0.2`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.015223`
- secondary_mean_absolute_error: `0.015554`
- primary_error_advantage: `0.000331`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.55`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5875`
- secondary_hit_rate: `0.4125`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.021752`
- secondary_mean_absolute_error: `0.023119`
- primary_error_advantage: `0.001367`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.6`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.032951`
- secondary_mean_absolute_error: `0.032309`
- primary_error_advantage: `-0.000642`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.6`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.071745`
- secondary_mean_absolute_error: `0.057334`
- primary_error_advantage: `-0.014411`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.55`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.105121`
- secondary_mean_absolute_error: `0.094551`
- primary_error_advantage: `-0.01057`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.6`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4`, path_mae `0.014743`, as_primary `0`, as_primary_hit `None`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, direction_hit `0.4125`, path_mae `0.020894`, as_primary `0`, as_primary_hit `None`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.026482`, as_primary `0`, as_primary_hit `None`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.044048`, as_primary `0`, as_primary_hit `None`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.077988`, as_primary `0`, as_primary_hit `None`, avg `0.013211`, median `0.029075`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4`, path_mae `0.015997`, as_primary `0`, as_primary_hit `None`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, direction_hit `0.4125`, path_mae `0.026157`, as_primary `0`, as_primary_hit `None`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.037297`, as_primary `0`, as_primary_hit `None`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.068482`, as_primary `0`, as_primary_hit `None`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.100595`, as_primary `0`, as_primary_hit `None`, avg `0.013211`, median `0.029075`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6`, path_mae `0.015223`, as_primary `80`, as_primary_hit `0.4`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, direction_hit `0.5875`, path_mae `0.021752`, as_primary `80`, as_primary_hit `0.4125`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, direction_hit `0.525`, path_mae `0.032951`, as_primary `80`, as_primary_hit `0.475`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.4375`, path_mae `0.071745`, as_primary `80`, as_primary_hit `0.5625`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, direction_hit `0.4375`, path_mae `0.105121`, as_primary `80`, as_primary_hit `0.5625`, avg `0.013211`, median `0.029075`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4`, path_mae `0.013812`, as_primary `0`, as_primary_hit `None`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, direction_hit `0.4125`, path_mae `0.019709`, as_primary `0`, as_primary_hit `None`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.025496`, as_primary `0`, as_primary_hit `None`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.04295`, as_primary `0`, as_primary_hit `None`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.077467`, as_primary `0`, as_primary_hit `None`, avg `0.013211`, median `0.029075`

## Edge Status Performance

### RISK_WARNING
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.525`, primary_closer `0.45`, primary_mae `0.017113`, avg `-0.000194`, median `-0.001715`
- 5d: sample `40`, primary_hit `0.55`, primary_closer `0.45`, primary_mae `0.024482`, avg `-0.003267`, median `-0.004193`
- 10d: sample `40`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.040046`, avg `0.003248`, median `-0.000226`
- 20d: sample `40`, primary_hit `0.425`, primary_closer `0.375`, primary_mae `0.079649`, avg `0.014296`, median `0.012779`
- 60d: sample `40`, primary_hit `0.4`, primary_closer `0.375`, primary_mae `0.137268`, avg `0.017234`, median `0.037031`

### WEAK_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.675`, primary_closer `0.65`, primary_mae `0.013334`, avg `-0.004133`, median `-0.005503`
- 5d: sample `40`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.019023`, avg `-0.007232`, median `-0.007934`
- 10d: sample `40`, primary_hit `0.55`, primary_closer `0.625`, primary_mae `0.025857`, avg `-0.006086`, median `-0.007041`
- 20d: sample `40`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.06384`, avg `-0.004756`, median `0.007085`
- 60d: sample `40`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.072974`, avg `0.009187`, median `0.00409`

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
- 3d: sample `80`, primary_hit `0.6`, primary_closer `0.55`, primary_mae `0.015223`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.021752`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.032951`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.071745`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.105121`, avg `0.013211`, median `0.029075`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.015223, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.5375, 'primary_mean_absolute_error': 0.021752, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.5375, 'primary_mean_absolute_error': 0.032951, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.071745, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.4375, 'primary_mean_absolute_error': 0.105121, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6, 'secondary_hit_rate': 0.4, 'primary_vs_secondary_accuracy_spread': 0.2, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.013812, 'direction_hit_rate': 0.4}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.015997, 'direction_hit_rate': 0.4}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.015223, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019709, 'direction_hit_rate': 0.4125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026157, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.5375, 'primary_mean_absolute_error': 0.021752, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025496, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037297, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.5375, 'primary_mean_absolute_error': 0.032951, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.04295, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.071745, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.071745, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.077467, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.105121, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.4375, 'primary_mean_absolute_error': 0.105121, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.01483`, avg `-0.009856`, median `-0.010064`
- 5d: sample `8`, primary_hit `0.875`, primary_closer `0.625`, primary_mae `0.015535`, avg `-0.010226`, median `-0.017664`
- 10d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.019649`, avg `6e-06`, median `-0.008236`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.063407`, avg `0.030407`, median `0.033181`
- 60d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.122522`, avg `0.041916`, median `0.037982`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.75`, primary_closer `0.5`, primary_mae `0.013771`, avg `-0.009221`, median `-0.011081`
- 5d: sample `16`, primary_hit `0.6875`, primary_closer `0.5`, primary_mae `0.018285`, avg `-0.008447`, median `-0.008972`
- 10d: sample `16`, primary_hit `0.6875`, primary_closer `0.6875`, primary_mae `0.02066`, avg `-0.002289`, median `-0.008236`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.048533`, avg `0.011914`, median `0.017805`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.096899`, avg `0.004184`, median `-0.012556`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.4375`, primary_mae `0.021003`, avg `0.002632`, median `0.005617`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.031498`, avg `0.000139`, median `0.005438`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.061933`, avg `0.007117`, median `0.015002`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.25`, primary_mae `0.116148`, avg `0.020942`, median `0.020777`
- 60d: sample `16`, primary_hit `0.25`, primary_closer `0.1875`, primary_mae `0.181031`, avg `0.032311`, median `0.056744`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6`, primary_closer `0.55`, primary_mae `0.015223`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.021752`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.032951`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.071745`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.105121`, avg `0.013211`, median `0.029075`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6`, primary_closer `0.55`, primary_mae `0.015223`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.021752`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.032951`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.071745`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.105121`, avg `0.013211`, median `0.029075`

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
- 3d: sample `60`, primary_hit `0.5833`, primary_closer `0.55`, primary_mae `0.016313`, avg `-0.001541`, median `-0.004182`
- 5d: sample `60`, primary_hit `0.5833`, primary_closer `0.5167`, primary_mae `0.020956`, avg `-0.005224`, median `-0.005726`
- 10d: sample `60`, primary_hit `0.5`, primary_closer `0.5167`, primary_mae `0.032233`, avg `0.001762`, median `-0.000753`
- 20d: sample `60`, primary_hit `0.3833`, primary_closer `0.35`, primary_mae `0.070221`, avg `0.013422`, median `0.016114`
- 60d: sample `60`, primary_hit `0.4`, primary_closer `0.3833`, primary_mae `0.113209`, avg `0.018648`, median `0.029497`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6`, primary_closer `0.55`, primary_mae `0.015223`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.021752`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.032951`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.071745`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.105121`, avg `0.013211`, median `0.029075`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.6`, primary_closer `0.55`, primary_mae `0.015223`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, primary_hit `0.5875`, primary_closer `0.5375`, primary_mae `0.021752`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.032951`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.071745`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.105121`, avg `0.013211`, median `0.029075`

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
