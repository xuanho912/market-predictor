# Historical Replay Benchmark

Generated at: `2026-12-31T11:37:14.448380+00:00`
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
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.018465`
- secondary_mean_absolute_error: `0.015342`
- primary_error_advantage: `-0.003123`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.425`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1125`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.022662`
- secondary_mean_absolute_error: `0.017955`
- primary_error_advantage: `-0.004707`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.036457`
- secondary_mean_absolute_error: `0.027387`
- primary_error_advantage: `-0.00907`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.6`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.067624`
- secondary_mean_absolute_error: `0.047804`
- primary_error_advantage: `-0.01982`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.325`
- secondary_hit_rate: `0.675`
- primary_vs_secondary_accuracy_spread: `-0.35`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.087229`
- secondary_mean_absolute_error: `0.06961`
- primary_error_advantage: `-0.017619`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.425`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.015757`, as_primary `0`, as_primary_hit `None`, avg `-0.003938`, median `-0.005536`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.019042`, as_primary `0`, as_primary_hit `None`, avg `-0.005077`, median `-0.003237`
- 10d: sample `80`, direction_hit `0.45`, path_mae `0.025373`, as_primary `0`, as_primary_hit `None`, avg `-0.002486`, median `-0.005954`
- 20d: sample `80`, direction_hit `0.625`, path_mae `0.041257`, as_primary `0`, as_primary_hit `None`, avg `0.010817`, median `0.019233`
- 60d: sample `80`, direction_hit `0.675`, path_mae `0.069105`, as_primary `0`, as_primary_hit `None`, avg `0.036644`, median `0.044781`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.016795`, as_primary `20`, as_primary_hit `0.3`, avg `-0.003938`, median `-0.005536`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.023128`, as_primary `20`, as_primary_hit `0.3`, avg `-0.005077`, median `-0.003237`
- 10d: sample `80`, direction_hit `0.45`, path_mae `0.034847`, as_primary `20`, as_primary_hit `0.35`, avg `-0.002486`, median `-0.005954`
- 20d: sample `80`, direction_hit `0.625`, path_mae `0.060481`, as_primary `20`, as_primary_hit `0.65`, avg `0.010817`, median `0.019233`
- 60d: sample `80`, direction_hit `0.675`, path_mae `0.084192`, as_primary `20`, as_primary_hit `0.5`, avg `0.036644`, median `0.044781`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.018809`, as_primary `60`, as_primary_hit `0.45`, avg `-0.003938`, median `-0.005536`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.022573`, as_primary `60`, as_primary_hit `0.5`, avg `-0.005077`, median `-0.003237`
- 10d: sample `80`, direction_hit `0.55`, path_mae `0.037095`, as_primary `60`, as_primary_hit `0.4833`, avg `-0.002486`, median `-0.005954`
- 20d: sample `80`, direction_hit `0.375`, path_mae `0.070244`, as_primary `60`, as_primary_hit `0.6167`, avg `0.010817`, median `0.019233`
- 60d: sample `80`, direction_hit `0.325`, path_mae `0.087463`, as_primary `60`, as_primary_hit `0.7333`, avg `0.036644`, median `0.044781`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.015019`, as_primary `0`, as_primary_hit `None`, avg `-0.003938`, median `-0.005536`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.017911`, as_primary `0`, as_primary_hit `None`, avg `-0.005077`, median `-0.003237`
- 10d: sample `80`, direction_hit `0.45`, path_mae `0.024586`, as_primary `0`, as_primary_hit `None`, avg `-0.002486`, median `-0.005954`
- 20d: sample `80`, direction_hit `0.625`, path_mae `0.039881`, as_primary `0`, as_primary_hit `None`, avg `0.010817`, median `0.019233`
- 60d: sample `80`, direction_hit `0.675`, path_mae `0.064658`, as_primary `0`, as_primary_hit `None`, avg `0.036644`, median `0.044781`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.375`, primary_mae `0.018465`, avg `-0.003938`, median `-0.005536`
- 5d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.022662`, avg `-0.005077`, median `-0.003237`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.4125`, primary_mae `0.036457`, avg `-0.002486`, median `-0.005954`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.3875`, primary_mae `0.067624`, avg `0.010817`, median `0.019233`
- 60d: sample `80`, primary_hit `0.325`, primary_closer `0.375`, primary_mae `0.087229`, avg `0.036644`, median `0.044781`

## Predictor Performance

### bounce_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.6`, primary_closer `0.25`, primary_mae `0.011531`, avg `-0.003777`, median `-0.002618`
- 5d: sample `20`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.011161`, avg `-0.007212`, median `-0.004452`
- 10d: sample `20`, primary_hit `0.65`, primary_closer `0.65`, primary_mae `0.021854`, avg `-0.006843`, median `-0.00951`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.35`, primary_mae `0.061716`, avg `-0.007283`, median `0.001449`
- 60d: sample `20`, primary_hit `0.4`, primary_closer `0.4`, primary_mae `0.087409`, avg `0.019979`, median `0.045303`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.55`, primary_closer `0.3`, primary_mae `0.018647`, avg `-0.001445`, median `-0.004145`
- 5d: sample `20`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.02424`, avg `0.000461`, median `0.001149`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.25`, primary_mae `0.030387`, avg `-0.001251`, median `0.000188`
- 20d: sample `20`, primary_hit `0.4`, primary_closer `0.35`, primary_mae `0.064784`, avg `0.008645`, median `0.012807`
- 60d: sample `20`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.09846`, avg `0.039605`, median `0.040018`

### trend_reversal_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.6`, primary_mae `0.012707`, avg `-0.0104`, median `-0.010064`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.45`, primary_mae `0.015757`, avg `-0.012122`, median `-0.012995`
- 10d: sample `20`, primary_hit `0.35`, primary_closer `0.55`, primary_mae `0.021218`, avg `-0.00271`, median `-0.006514`
- 20d: sample `20`, primary_hit `0.65`, primary_closer `0.65`, primary_mae `0.041271`, avg `0.013097`, median `0.024592`
- 60d: sample `20`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.085306`, avg `0.018572`, median `0.003555`

### risk_expansion_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.5`, primary_closer `0.35`, primary_mae `0.030977`, avg `-0.000132`, median `0.001247`
- 5d: sample `20`, primary_hit `0.5`, primary_closer `0.35`, primary_mae `0.039488`, avg `-0.001435`, median `0.00023`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.2`, primary_mae `0.072371`, avg `0.000862`, median `0.008286`
- 20d: sample `20`, primary_hit `0.25`, primary_closer `0.2`, primary_mae `0.102724`, avg `0.028808`, median `0.034299`
- 60d: sample `20`, primary_hit `0.15`, primary_closer `0.4`, primary_mae `0.077741`, avg `0.068419`, median `0.079278`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.011531, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.011161, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.021218, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.041271, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.15, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.077741, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.015019, 'direction_hit_rate': 0.4125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018809, 'direction_hit_rate': 0.5875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.011531, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1125, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017911, 'direction_hit_rate': 0.45}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023128, 'direction_hit_rate': 0.45}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.011161, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024586, 'direction_hit_rate': 0.45}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037095, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.021218, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.039881, 'direction_hit_rate': 0.625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.070244, 'direction_hit_rate': 0.375}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.041271, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.325, 'secondary_hit_rate': 0.675, 'primary_vs_secondary_accuracy_spread': -0.35, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.064658, 'direction_hit_rate': 0.675}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.087463, 'direction_hit_rate': 0.325}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.15, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.077741, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.25`, primary_closer `0.625`, primary_mae `0.009188`, avg `-0.010867`, median `-0.010064`
- 5d: sample `8`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.011595`, avg `-0.012589`, median `-0.012995`
- 10d: sample `8`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.01805`, avg `-0.008238`, median `-0.012789`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.054593`, avg `0.003064`, median `0.000365`
- 60d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.102013`, avg `0.003783`, median `-0.012836`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.25`, primary_closer `0.625`, primary_mae `0.011963`, avg `-0.010392`, median `-0.010064`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.4375`, primary_mae `0.017022`, avg `-0.012537`, median `-0.012995`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.022114`, avg `-0.002054`, median `-0.008236`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.047147`, avg `0.007951`, median `0.017805`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.094507`, avg `0.010201`, median `-0.02547`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.029313`, avg `-0.003094`, median `0.001247`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.036045`, avg `-0.004985`, median `0.00023`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.065522`, avg `-0.009126`, median `-0.003319`
- 20d: sample `16`, primary_hit `0.3125`, primary_closer `0.25`, primary_mae `0.093108`, avg `0.01753`, median `0.027086`
- 60d: sample `16`, primary_hit `0.1875`, primary_closer `0.4375`, primary_mae `0.07655`, avg `0.056063`, median `0.073376`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.375`, primary_mae `0.018465`, avg `-0.003938`, median `-0.005536`
- 5d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.022662`, avg `-0.005077`, median `-0.003237`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.4125`, primary_mae `0.036457`, avg `-0.002486`, median `-0.005954`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.3875`, primary_mae `0.067624`, avg `0.010817`, median `0.019233`
- 60d: sample `80`, primary_hit `0.325`, primary_closer `0.375`, primary_mae `0.087229`, avg `0.036644`, median `0.044781`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.375`, primary_mae `0.018465`, avg `-0.003938`, median `-0.005536`
- 5d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.022662`, avg `-0.005077`, median `-0.003237`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.4125`, primary_mae `0.036457`, avg `-0.002486`, median `-0.005954`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.3875`, primary_mae `0.067624`, avg `0.010817`, median `0.019233`
- 60d: sample `80`, primary_hit `0.325`, primary_closer `0.375`, primary_mae `0.087229`, avg `0.036644`, median `0.044781`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.012119`, avg `-0.007088`, median `-0.00849`
- 5d: sample `40`, primary_hit `0.425`, primary_closer `0.475`, primary_mae `0.013459`, avg `-0.009667`, median `-0.007934`
- 10d: sample `40`, primary_hit `0.5`, primary_closer `0.6`, primary_mae `0.021536`, avg `-0.004777`, median `-0.008001`
- 20d: sample `40`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.051493`, avg `0.002907`, median `0.016513`
- 60d: sample `40`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.086357`, avg `0.019276`, median `0.020962`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.525`, primary_closer `0.325`, primary_mae `0.024812`, avg `-0.000788`, median `-0.003577`
- 5d: sample `40`, primary_hit `0.45`, primary_closer `0.325`, primary_mae `0.031864`, avg `-0.000487`, median `0.001149`
- 10d: sample `40`, primary_hit `0.45`, primary_closer `0.225`, primary_mae `0.051379`, avg `-0.000194`, median `0.002369`
- 20d: sample `40`, primary_hit `0.325`, primary_closer `0.275`, primary_mae `0.083754`, avg `0.018727`, median `0.019233`
- 60d: sample `40`, primary_hit `0.2`, primary_closer `0.325`, primary_mae `0.0881`, avg `0.054012`, median `0.056833`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.375`, primary_mae `0.018465`, avg `-0.003938`, median `-0.005536`
- 5d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.022662`, avg `-0.005077`, median `-0.003237`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.4125`, primary_mae `0.036457`, avg `-0.002486`, median `-0.005954`
- 20d: sample `80`, primary_hit `0.45`, primary_closer `0.3875`, primary_mae `0.067624`, avg `0.010817`, median `0.019233`
- 60d: sample `80`, primary_hit `0.325`, primary_closer `0.375`, primary_mae `0.087229`, avg `0.036644`, median `0.044781`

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
