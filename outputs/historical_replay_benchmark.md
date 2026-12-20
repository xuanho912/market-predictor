# Historical Replay Benchmark

Generated at: `2026-12-20T17:23:08.576568+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `WEAK`
Overfit warning: `{'level': 'medium', 'reasons': ['primary path is not closer than secondary path on most horizons'], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

> Historical replay is only a research benchmark. It is not forward validation and does not confirm alpha.

## Core Questions

- primary_scenario_beats_secondary: `yes_historical_replay`
- moderate_or_strong_edge_beats_no_edge: `insufficient_comparison_samples`
- signal_confirmation_high_samples_more_accurate: `historical_replay_supportive_but_not_forward_validated`
- data_enhancement_improves_prediction_quality: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
- forward_validation_required: `yes_daily_forward_validation_remains_decisive`

## Primary vs Secondary Scenario

### 3d
- sample_size: `80`
- primary_hit_rate: `0.3`
- secondary_hit_rate: `0.7`
- primary_vs_secondary_accuracy_spread: `-0.4`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.015554`
- secondary_mean_absolute_error: `0.015667`
- primary_error_advantage: `0.000113`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4625`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.3625`
- secondary_hit_rate: `0.6375`
- primary_vs_secondary_accuracy_spread: `-0.275`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.024072`
- secondary_mean_absolute_error: `0.023837`
- primary_error_advantage: `-0.000235`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4375`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.037321`
- secondary_mean_absolute_error: `0.032928`
- primary_error_advantage: `-0.004393`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.067684`
- secondary_mean_absolute_error: `0.072543`
- primary_error_advantage: `0.004859`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5375`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.111808`
- secondary_mean_absolute_error: `0.093908`
- primary_error_advantage: `-0.0179`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.45`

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
- 3d: sample `80`, direction_hit `0.4`, path_mae `0.015997`, as_primary `60`, as_primary_hit `0.3`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, direction_hit `0.4125`, path_mae `0.026157`, as_primary `60`, as_primary_hit `0.35`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.037297`, as_primary `60`, as_primary_hit `0.4333`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.068482`, as_primary `60`, as_primary_hit `0.5667`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.100595`, as_primary `60`, as_primary_hit `0.5167`, avg `0.013211`, median `0.029075`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6`, path_mae `0.015223`, as_primary `20`, as_primary_hit `0.7`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, direction_hit `0.5875`, path_mae `0.021752`, as_primary `20`, as_primary_hit `0.6`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, direction_hit `0.525`, path_mae `0.032951`, as_primary `20`, as_primary_hit `0.6`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.4375`, path_mae `0.071745`, as_primary `20`, as_primary_hit `0.55`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, direction_hit `0.4375`, path_mae `0.105121`, as_primary `20`, as_primary_hit `0.7`, avg `0.013211`, median `0.029075`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4`, path_mae `0.013812`, as_primary `0`, as_primary_hit `None`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, direction_hit `0.4125`, path_mae `0.019709`, as_primary `0`, as_primary_hit `None`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, direction_hit `0.475`, path_mae `0.025496`, as_primary `0`, as_primary_hit `None`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.04295`, as_primary `0`, as_primary_hit `None`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, direction_hit `0.5625`, path_mae `0.077467`, as_primary `0`, as_primary_hit `None`, avg `0.013211`, median `0.029075`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.275`, primary_closer `0.425`, primary_mae `0.015028`, avg `-0.005772`, median `-0.008853`
- 5d: sample `40`, primary_hit `0.325`, primary_closer `0.4`, primary_mae `0.019953`, avg `-0.009305`, median `-0.012995`
- 10d: sample `40`, primary_hit `0.45`, primary_closer `0.375`, primary_mae `0.024137`, avg `-0.000246`, median `-0.005071`
- 20d: sample `40`, primary_hit `0.65`, primary_closer `0.6`, primary_mae `0.040085`, avg `0.011459`, median `0.016114`
- 60d: sample `40`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.073477`, avg `0.014771`, median `0.014082`

### WEAK_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.325`, primary_closer `0.5`, primary_mae `0.01608`, avg `0.001445`, median `0.001493`
- 5d: sample `40`, primary_hit `0.4`, primary_closer `0.475`, primary_mae `0.028192`, avg `-0.001194`, median `-0.000565`
- 10d: sample `40`, primary_hit `0.4`, primary_closer `0.425`, primary_mae `0.050505`, avg `-0.002592`, median `-0.000226`
- 20d: sample `40`, primary_hit `0.425`, primary_closer `0.475`, primary_mae `0.095283`, avg `-0.001919`, median `-0.00754`
- 60d: sample `40`, primary_hit `0.375`, primary_closer `0.35`, primary_mae `0.150138`, avg `0.01165`, median `0.035003`

## Predictor Performance

### bounce_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.3`, primary_closer `0.4333`, primary_mae `0.014091`, avg `-0.005192`, median `-0.006588`
- 5d: sample `60`, primary_hit `0.35`, primary_closer `0.4`, primary_mae `0.021961`, avg `-0.007978`, median `-0.01118`
- 10d: sample `60`, primary_hit `0.4333`, primary_closer `0.3833`, primary_mae `0.030423`, avg `-0.003818`, median `-0.005954`
- 20d: sample `60`, primary_hit `0.5667`, primary_closer `0.55`, primary_mae `0.052853`, avg `0.000577`, median `0.007383`
- 60d: sample `60`, primary_hit `0.5167`, primary_closer `0.5`, primary_mae `0.092554`, avg `0.008813`, median `0.00409`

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
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.55`, primary_mae `0.019941`, avg `0.006921`, median `0.008501`
- 5d: sample `20`, primary_hit `0.4`, primary_closer `0.55`, primary_mae `0.030408`, avg `0.002937`, median `0.005438`
- 10d: sample `20`, primary_hit `0.4`, primary_closer `0.45`, primary_mae `0.058015`, avg `0.005779`, median `0.011033`
- 20d: sample `20`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.112178`, avg `0.017349`, median `0.020777`
- 60d: sample `20`, primary_hit `0.3`, primary_closer `0.3`, primary_mae `0.169569`, avg `0.026403`, median `0.047091`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.3, 'primary_closer_than_secondary_rate': 0.4333, 'primary_mean_absolute_error': 0.014091, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.021961, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.4333, 'primary_closer_than_secondary_rate': 0.3833, 'primary_mean_absolute_error': 0.030423, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5667, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.052853, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5167, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.092554, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3, 'secondary_hit_rate': 0.7, 'primary_vs_secondary_accuracy_spread': -0.4, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.013812, 'direction_hit_rate': 0.4}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.015997, 'direction_hit_rate': 0.4}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.3, 'primary_closer_than_secondary_rate': 0.4333, 'primary_mean_absolute_error': 0.014091, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_vs_secondary_accuracy_spread': -0.275, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019709, 'direction_hit_rate': 0.4125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026157, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.021961, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025496, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037297, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.4333, 'primary_closer_than_secondary_rate': 0.3833, 'primary_mean_absolute_error': 0.030423, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.04295, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.071745, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5667, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.052853, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.077467, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.105121, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5167, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.092554, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.25`, primary_closer `0.625`, primary_mae `0.014981`, avg `-0.009856`, median `-0.010064`
- 5d: sample `8`, primary_hit `0.125`, primary_closer `0.375`, primary_mae `0.017454`, avg `-0.010226`, median `-0.017664`
- 10d: sample `8`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.027879`, avg `6e-06`, median `-0.008236`
- 20d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.038909`, avg `0.030407`, median `0.033181`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.075279`, avg `0.041916`, median `0.037982`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.014549`, avg `-0.009221`, median `-0.011081`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.5`, primary_mae `0.018089`, avg `-0.008447`, median `-0.008972`
- 10d: sample `16`, primary_hit `0.3125`, primary_closer `0.3125`, primary_mae `0.026564`, avg `-0.002289`, median `-0.008236`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.05057`, avg `0.011914`, median `0.017805`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.100984`, avg `0.004184`, median `-0.012556`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.625`, primary_mae `0.021003`, avg `0.002632`, median `0.005617`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.5625`, primary_mae `0.031498`, avg `0.000139`, median `0.005438`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.061933`, avg `0.007117`, median `0.015002`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.116148`, avg `0.020942`, median `0.020777`
- 60d: sample `16`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.181031`, avg `0.032311`, median `0.056744`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3`, primary_closer `0.4625`, primary_mae `0.015554`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, primary_hit `0.3625`, primary_closer `0.4375`, primary_mae `0.024072`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.4`, primary_mae `0.037321`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5375`, primary_mae `0.067684`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, primary_hit `0.4625`, primary_closer `0.45`, primary_mae `0.111808`, avg `0.013211`, median `0.029075`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3`, primary_closer `0.4625`, primary_mae `0.015554`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, primary_hit `0.3625`, primary_closer `0.4375`, primary_mae `0.024072`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.4`, primary_mae `0.037321`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5375`, primary_mae `0.067684`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, primary_hit `0.4625`, primary_closer `0.45`, primary_mae `0.111808`, avg `0.013211`, median `0.029075`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.275`, primary_closer `0.425`, primary_mae `0.015028`, avg `-0.005772`, median `-0.008853`
- 5d: sample `40`, primary_hit `0.325`, primary_closer `0.4`, primary_mae `0.019953`, avg `-0.009305`, median `-0.012995`
- 10d: sample `40`, primary_hit `0.45`, primary_closer `0.375`, primary_mae `0.024137`, avg `-0.000246`, median `-0.005071`
- 20d: sample `40`, primary_hit `0.65`, primary_closer `0.6`, primary_mae `0.040085`, avg `0.011459`, median `0.016114`
- 60d: sample `40`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.073477`, avg `0.014771`, median `0.014082`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.55`, primary_mae `0.019941`, avg `0.006921`, median `0.008501`
- 5d: sample `20`, primary_hit `0.4`, primary_closer `0.55`, primary_mae `0.030408`, avg `0.002937`, median `0.005438`
- 10d: sample `20`, primary_hit `0.4`, primary_closer `0.45`, primary_mae `0.058015`, avg `0.005779`, median `0.011033`
- 20d: sample `20`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.112178`, avg `0.017349`, median `0.020777`
- 60d: sample `20`, primary_hit `0.3`, primary_closer `0.3`, primary_mae `0.169569`, avg `0.026403`, median `0.047091`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3`, primary_closer `0.4625`, primary_mae `0.015554`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, primary_hit `0.3625`, primary_closer `0.4375`, primary_mae `0.024072`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.4`, primary_mae `0.037321`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5375`, primary_mae `0.067684`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, primary_hit `0.4625`, primary_closer `0.45`, primary_mae `0.111808`, avg `0.013211`, median `0.029075`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3`, primary_closer `0.4625`, primary_mae `0.015554`, avg `-0.002164`, median `-0.003773`
- 5d: sample `80`, primary_hit `0.3625`, primary_closer `0.4375`, primary_mae `0.024072`, avg `-0.005249`, median `-0.004924`
- 10d: sample `80`, primary_hit `0.425`, primary_closer `0.4`, primary_mae `0.037321`, avg `-0.001419`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.5375`, primary_mae `0.067684`, avg `0.00477`, median `0.00831`
- 60d: sample `80`, primary_hit `0.4625`, primary_closer `0.45`, primary_mae `0.111808`, avg `0.013211`, median `0.029075`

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
