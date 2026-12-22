# Historical Replay Benchmark

Generated at: `2026-12-22T03:53:22.378650+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `STRONG_HISTORICAL_ONLY`
Overfit warning: `{'level': 'low', 'reasons': [], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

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
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.6125`
- primary_mean_absolute_error: `0.015408`
- secondary_mean_absolute_error: `0.018134`
- primary_error_advantage: `0.002726`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.6125`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.6125`
- primary_mean_absolute_error: `0.022366`
- secondary_mean_absolute_error: `0.028649`
- primary_error_advantage: `0.006283`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.6125`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5`
- secondary_hit_rate: `0.5`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.043378`
- secondary_mean_absolute_error: `0.051095`
- primary_error_advantage: `0.007717`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5375`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.6`
- primary_mean_absolute_error: `0.07355`
- secondary_mean_absolute_error: `0.086144`
- primary_error_advantage: `0.012594`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.6`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.098881`
- secondary_mean_absolute_error: `0.09296`
- primary_error_advantage: `-0.005921`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.015934`, as_primary `0`, as_primary_hit `None`, avg `-0.002493`, median `-0.003501`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.021058`, as_primary `0`, as_primary_hit `None`, avg `-0.006307`, median `-0.005064`
- 10d: sample `80`, direction_hit `0.375`, path_mae `0.033666`, as_primary `0`, as_primary_hit `None`, avg `-0.013432`, median `-0.014268`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.04951`, as_primary `0`, as_primary_hit `None`, avg `-0.012528`, median `-0.00299`
- 60d: sample `80`, direction_hit `0.575`, path_mae `0.069226`, as_primary `0`, as_primary_hit `None`, avg `0.000305`, median `0.008663`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.017008`, as_primary `40`, as_primary_hit `0.525`, avg `-0.002493`, median `-0.003501`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.027412`, as_primary `40`, as_primary_hit `0.5`, avg `-0.006307`, median `-0.005064`
- 10d: sample `80`, direction_hit `0.375`, path_mae `0.049548`, as_primary `40`, as_primary_hit `0.375`, avg `-0.013432`, median `-0.014268`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.078445`, as_primary `40`, as_primary_hit `0.5`, avg `-0.012528`, median `-0.00299`
- 60d: sample `80`, direction_hit `0.575`, path_mae `0.097832`, as_primary `40`, as_primary_hit `0.525`, avg `0.000305`, median `0.008663`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5375`, path_mae `0.016534`, as_primary `40`, as_primary_hit `0.4`, avg `-0.002493`, median `-0.003501`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.023604`, as_primary `40`, as_primary_hit `0.35`, avg `-0.006307`, median `-0.005064`
- 10d: sample `80`, direction_hit `0.625`, path_mae `0.044925`, as_primary `40`, as_primary_hit `0.375`, avg `-0.013432`, median `-0.014268`
- 20d: sample `80`, direction_hit `0.525`, path_mae `0.081249`, as_primary `40`, as_primary_hit `0.45`, avg `-0.012528`, median `-0.00299`
- 60d: sample `80`, direction_hit `0.425`, path_mae `0.09401`, as_primary `40`, as_primary_hit `0.625`, avg `0.000305`, median `0.008663`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.015206`, as_primary `0`, as_primary_hit `None`, avg `-0.002493`, median `-0.003501`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.02008`, as_primary `0`, as_primary_hit `None`, avg `-0.006307`, median `-0.005064`
- 10d: sample `80`, direction_hit `0.375`, path_mae `0.032435`, as_primary `0`, as_primary_hit `None`, avg `-0.013432`, median `-0.014268`
- 20d: sample `80`, direction_hit `0.475`, path_mae `0.048092`, as_primary `0`, as_primary_hit `None`, avg `-0.012528`, median `-0.00299`
- 60d: sample `80`, direction_hit `0.575`, path_mae `0.069561`, as_primary `0`, as_primary_hit `None`, avg `0.000305`, median `0.008663`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.6125`, primary_mae `0.015408`, avg `-0.002493`, median `-0.003501`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.6125`, primary_mae `0.022366`, avg `-0.006307`, median `-0.005064`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.5375`, primary_mae `0.043378`, avg `-0.013432`, median `-0.014268`
- 20d: sample `80`, primary_hit `0.525`, primary_closer `0.6`, primary_mae `0.07355`, avg `-0.012528`, median `-0.00299`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.098881`, avg `0.000305`, median `0.008663`

## Predictor Performance

### bounce_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.525`, primary_closer `0.575`, primary_mae `0.013776`, avg `-0.000398`, median `0.001068`
- 5d: sample `40`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.02002`, avg `-0.002846`, median `-0.00069`
- 10d: sample `40`, primary_hit `0.375`, primary_closer `0.475`, primary_mae `0.038066`, avg `-0.010582`, median `-0.012422`
- 20d: sample `40`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.058609`, avg `-0.007974`, median `-0.000101`
- 60d: sample `40`, primary_hit `0.525`, primary_closer `0.525`, primary_mae `0.087315`, avg `-0.012417`, median `0.00409`

### downside_continuation_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.6`, primary_closer `0.65`, primary_mae `0.01704`, avg `-0.004587`, median `-0.004566`
- 5d: sample `40`, primary_hit `0.65`, primary_closer `0.65`, primary_mae `0.024713`, avg `-0.009768`, median `-0.0089`
- 10d: sample `40`, primary_hit `0.625`, primary_closer `0.6`, primary_mae `0.048689`, avg `-0.016281`, median `-0.017412`
- 20d: sample `40`, primary_hit `0.55`, primary_closer `0.575`, primary_mae `0.088491`, avg `-0.017082`, median `-0.016535`
- 60d: sample `40`, primary_hit `0.375`, primary_closer `0.475`, primary_mae `0.110448`, avg `0.013027`, median `0.029466`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.013776, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.02002, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.375, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.038066, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.058609, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.087315, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.6125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.015206, 'direction_hit_rate': 0.4625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017008, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.013776, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.6125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02008, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027412, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.02002, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5, 'secondary_hit_rate': 0.5, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.032435, 'direction_hit_rate': 0.375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.049548, 'direction_hit_rate': 0.375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.375, 'primary_closer_than_secondary_rate': 0.475, 'primary_mean_absolute_error': 0.038066, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.6, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048092, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.081249, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.625, 'primary_mean_absolute_error': 0.058609, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.069226, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.097832, 'direction_hit_rate': 0.575}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.087315, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.015592`, avg `-0.001968`, median `-3.1e-05`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.023517`, avg `0.002468`, median `0.006695`
- 10d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.038617`, avg `0.007641`, median `0.013249`
- 20d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.039786`, avg `0.022063`, median `0.024592`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.094101`, avg `0.017563`, median `0.019033`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.014048`, avg `-0.001074`, median `-3.1e-05`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.625`, primary_mae `0.020346`, avg `-0.001919`, median `-0.004713`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.044487`, avg `-0.006346`, median `-0.013277`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.625`, primary_mae `0.056078`, avg `0.001137`, median `0.002852`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.4375`, primary_mae `0.104807`, avg `-0.001703`, median `0.001973`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.6875`, primary_closer `0.6875`, primary_mae `0.013544`, avg `-0.005021`, median `-0.006462`
- 5d: sample `16`, primary_hit `0.6875`, primary_closer `0.6875`, primary_mae `0.021275`, avg `-0.010719`, median `-0.006094`
- 10d: sample `16`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.036848`, avg `-0.020273`, median `-0.023512`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.079271`, avg `-0.042624`, median `-0.048546`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.064692`, avg `-0.000867`, median `-0.017793`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.6125`, primary_mae `0.015408`, avg `-0.002493`, median `-0.003501`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.6125`, primary_mae `0.022366`, avg `-0.006307`, median `-0.005064`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.5375`, primary_mae `0.043378`, avg `-0.013432`, median `-0.014268`
- 20d: sample `80`, primary_hit `0.525`, primary_closer `0.6`, primary_mae `0.07355`, avg `-0.012528`, median `-0.00299`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.098881`, avg `0.000305`, median `0.008663`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.6125`, primary_mae `0.015408`, avg `-0.002493`, median `-0.003501`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.6125`, primary_mae `0.022366`, avg `-0.006307`, median `-0.005064`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.5375`, primary_mae `0.043378`, avg `-0.013432`, median `-0.014268`
- 20d: sample `80`, primary_hit `0.525`, primary_closer `0.6`, primary_mae `0.07355`, avg `-0.012528`, median `-0.00299`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.098881`, avg `0.000305`, median `0.008663`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.525`, primary_closer `0.575`, primary_mae `0.013776`, avg `-0.000398`, median `0.001068`
- 5d: sample `40`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.02002`, avg `-0.002846`, median `-0.00069`
- 10d: sample `40`, primary_hit `0.375`, primary_closer `0.475`, primary_mae `0.038066`, avg `-0.010582`, median `-0.012422`
- 20d: sample `40`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.058609`, avg `-0.007974`, median `-0.000101`
- 60d: sample `40`, primary_hit `0.525`, primary_closer `0.525`, primary_mae `0.087315`, avg `-0.012417`, median `0.00409`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.6`, primary_closer `0.65`, primary_mae `0.019328`, avg `-0.005241`, median `-0.008645`
- 5d: sample `20`, primary_hit `0.65`, primary_closer `0.65`, primary_mae `0.026898`, avg `-0.009676`, median `-0.012979`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.058616`, avg `-0.010867`, median `-0.004704`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.55`, primary_mae `0.09582`, avg `0.00565`, median `0.003103`
- 60d: sample `20`, primary_hit `0.2`, primary_closer `0.4`, primary_mae `0.154757`, avg `0.032643`, median `0.055291`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.6125`, primary_mae `0.015408`, avg `-0.002493`, median `-0.003501`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.6125`, primary_mae `0.022366`, avg `-0.006307`, median `-0.005064`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.5375`, primary_mae `0.043378`, avg `-0.013432`, median `-0.014268`
- 20d: sample `80`, primary_hit `0.525`, primary_closer `0.6`, primary_mae `0.07355`, avg `-0.012528`, median `-0.00299`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.098881`, avg `0.000305`, median `0.008663`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.6125`, primary_mae `0.015408`, avg `-0.002493`, median `-0.003501`
- 5d: sample `80`, primary_hit `0.575`, primary_closer `0.6125`, primary_mae `0.022366`, avg `-0.006307`, median `-0.005064`
- 10d: sample `80`, primary_hit `0.5`, primary_closer `0.5375`, primary_mae `0.043378`, avg `-0.013432`, median `-0.014268`
- 20d: sample `80`, primary_hit `0.525`, primary_closer `0.6`, primary_mae `0.07355`, avg `-0.012528`, median `-0.00299`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.098881`, avg `0.000305`, median `0.008663`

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
