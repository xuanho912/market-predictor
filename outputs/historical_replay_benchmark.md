# Historical Replay Benchmark

Generated at: `2027-01-01T01:39:54.937108+00:00`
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
- primary_hit_rate: `0.3125`
- secondary_hit_rate: `0.6875`
- primary_vs_secondary_accuracy_spread: `-0.375`
- primary_closer_than_secondary_rate: `0.325`
- primary_mean_absolute_error: `0.018968`
- secondary_mean_absolute_error: `0.013395`
- primary_error_advantage: `-0.005573`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.375`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.3875`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `-0.225`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.020962`
- secondary_mean_absolute_error: `0.017146`
- primary_error_advantage: `-0.003816`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.3`
- secondary_hit_rate: `0.7`
- primary_vs_secondary_accuracy_spread: `-0.4`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.043849`
- secondary_mean_absolute_error: `0.030131`
- primary_error_advantage: `-0.013718`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.675`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.25`
- secondary_hit_rate: `0.75`
- primary_vs_secondary_accuracy_spread: `-0.5`
- primary_closer_than_secondary_rate: `0.325`
- primary_mean_absolute_error: `0.061438`
- secondary_mean_absolute_error: `0.037906`
- primary_error_advantage: `-0.023532`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.325`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.1875`
- secondary_hit_rate: `0.8125`
- primary_vs_secondary_accuracy_spread: `-0.625`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.064749`
- secondary_mean_absolute_error: `0.047402`
- primary_error_advantage: `-0.017347`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6875`, path_mae `0.014079`, as_primary `0`, as_primary_hit `None`, avg `0.008763`, median `0.012244`
- 5d: sample `80`, direction_hit `0.6125`, path_mae `0.017359`, as_primary `0`, as_primary_hit `None`, avg `0.011607`, median `0.009975`
- 10d: sample `80`, direction_hit `0.7`, path_mae `0.030012`, as_primary `0`, as_primary_hit `None`, avg `0.020766`, median `0.017043`
- 20d: sample `80`, direction_hit `0.75`, path_mae `0.03368`, as_primary `0`, as_primary_hit `None`, avg `0.045559`, median `0.050391`
- 60d: sample `80`, direction_hit `0.8125`, path_mae `0.049872`, as_primary `0`, as_primary_hit `None`, avg `0.097947`, median `0.116117`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6875`, path_mae `0.014361`, as_primary `0`, as_primary_hit `None`, avg `0.008763`, median `0.012244`
- 5d: sample `80`, direction_hit `0.6125`, path_mae `0.019601`, as_primary `0`, as_primary_hit `None`, avg `0.011607`, median `0.009975`
- 10d: sample `80`, direction_hit `0.7`, path_mae `0.037747`, as_primary `0`, as_primary_hit `None`, avg `0.020766`, median `0.017043`
- 20d: sample `80`, direction_hit `0.75`, path_mae `0.049432`, as_primary `0`, as_primary_hit `None`, avg `0.045559`, median `0.050391`
- 60d: sample `80`, direction_hit `0.8125`, path_mae `0.059228`, as_primary `0`, as_primary_hit `None`, avg `0.097947`, median `0.116117`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.3125`, path_mae `0.018968`, as_primary `80`, as_primary_hit `0.6875`, avg `0.008763`, median `0.012244`
- 5d: sample `80`, direction_hit `0.3875`, path_mae `0.020962`, as_primary `80`, as_primary_hit `0.6125`, avg `0.011607`, median `0.009975`
- 10d: sample `80`, direction_hit `0.3`, path_mae `0.043849`, as_primary `80`, as_primary_hit `0.7`, avg `0.020766`, median `0.017043`
- 20d: sample `80`, direction_hit `0.25`, path_mae `0.061438`, as_primary `80`, as_primary_hit `0.75`, avg `0.045559`, median `0.050391`
- 60d: sample `80`, direction_hit `0.1875`, path_mae `0.064749`, as_primary `80`, as_primary_hit `0.8125`, avg `0.097947`, median `0.116117`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6875`, path_mae `0.01364`, as_primary `0`, as_primary_hit `None`, avg `0.008763`, median `0.012244`
- 5d: sample `80`, direction_hit `0.6125`, path_mae `0.01693`, as_primary `0`, as_primary_hit `None`, avg `0.011607`, median `0.009975`
- 10d: sample `80`, direction_hit `0.7`, path_mae `0.027028`, as_primary `0`, as_primary_hit `None`, avg `0.020766`, median `0.017043`
- 20d: sample `80`, direction_hit `0.75`, path_mae `0.034068`, as_primary `0`, as_primary_hit `None`, avg `0.045559`, median `0.050391`
- 60d: sample `80`, direction_hit `0.8125`, path_mae `0.046877`, as_primary `0`, as_primary_hit `None`, avg `0.097947`, median `0.116117`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3125`, primary_closer `0.325`, primary_mae `0.018968`, avg `0.008763`, median `0.012244`
- 5d: sample `80`, primary_hit `0.3875`, primary_closer `0.4125`, primary_mae `0.020962`, avg `0.011607`, median `0.009975`
- 10d: sample `80`, primary_hit `0.3`, primary_closer `0.4375`, primary_mae `0.043849`, avg `0.020766`, median `0.017043`
- 20d: sample `80`, primary_hit `0.25`, primary_closer `0.325`, primary_mae `0.061438`, avg `0.045559`, median `0.050391`
- 60d: sample `80`, primary_hit `0.1875`, primary_closer `0.45`, primary_mae `0.064749`, avg `0.097947`, median `0.116117`

## Predictor Performance

### bounce_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.55`, primary_closer `0.4`, primary_mae `0.017999`, avg `8e-06`, median `-0.001924`
- 5d: sample `20`, primary_hit `0.75`, primary_closer `0.45`, primary_mae `0.014756`, avg `-0.006491`, median `-0.008629`
- 10d: sample `20`, primary_hit `0.7`, primary_closer `0.25`, primary_mae `0.04629`, avg `-0.011743`, median `-0.021246`
- 20d: sample `20`, primary_hit `0.6`, primary_closer `0.45`, primary_mae `0.052704`, avg `-0.006802`, median `-0.018689`
- 60d: sample `20`, primary_hit `0.6`, primary_closer `0.6`, primary_mae `0.083317`, avg `0.00871`, median `-0.041845`

### trend_reversal_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.325`, primary_closer `0.375`, primary_mae `0.013151`, avg `0.005649`, median `0.011557`
- 5d: sample `40`, primary_hit `0.375`, primary_closer `0.475`, primary_mae `0.017323`, avg `0.007386`, median `0.00893`
- 10d: sample `40`, primary_hit `0.2`, primary_closer `0.675`, primary_mae `0.018252`, avg `0.016378`, median `0.012344`
- 20d: sample `40`, primary_hit `0.15`, primary_closer `0.325`, primary_mae `0.049471`, avg `0.044153`, median `0.048851`
- 60d: sample `40`, primary_hit `0.025`, primary_closer `0.525`, primary_mae `0.02304`, avg `0.105654`, median `0.112386`

### risk_expansion_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.05`, primary_closer `0.15`, primary_mae `0.031573`, avg `0.023744`, median `0.025208`
- 5d: sample `20`, primary_hit `0.05`, primary_closer `0.25`, primary_mae `0.034446`, avg `0.038149`, median `0.046929`
- 10d: sample `20`, primary_hit `0.1`, primary_closer `0.15`, primary_mae `0.092601`, avg `0.062053`, median `0.080584`
- 20d: sample `20`, primary_hit `0.1`, primary_closer `0.2`, primary_mae `0.094108`, avg `0.100733`, median `0.114182`
- 60d: sample `20`, primary_hit `0.1`, primary_closer `0.15`, primary_mae `0.129598`, avg `0.171771`, median `0.194`

## Best Predictor By Horizon

- 3d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.325, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.013151, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.014756, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.2, 'primary_closer_than_secondary_rate': 0.675, 'primary_mean_absolute_error': 0.018252, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.15, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.049471, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.025, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.02304, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3125, 'secondary_hit_rate': 0.6875, 'primary_vs_secondary_accuracy_spread': -0.375, 'primary_closer_than_secondary_rate': 0.325, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01364, 'direction_hit_rate': 0.6875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018968, 'direction_hit_rate': 0.3125}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.325, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.013151, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': -0.225, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01693, 'direction_hit_rate': 0.6125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020962, 'direction_hit_rate': 0.3875}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 20, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.014756, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3, 'secondary_hit_rate': 0.7, 'primary_vs_secondary_accuracy_spread': -0.4, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027028, 'direction_hit_rate': 0.7}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.043849, 'direction_hit_rate': 0.3}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.2, 'primary_closer_than_secondary_rate': 0.675, 'primary_mean_absolute_error': 0.018252, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.25, 'secondary_hit_rate': 0.75, 'primary_vs_secondary_accuracy_spread': -0.5, 'primary_closer_than_secondary_rate': 0.325, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.03368, 'direction_hit_rate': 0.75}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.061438, 'direction_hit_rate': 0.25}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.15, 'primary_closer_than_secondary_rate': 0.325, 'primary_mean_absolute_error': 0.049471, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.1875, 'secondary_hit_rate': 0.8125, 'primary_vs_secondary_accuracy_spread': -0.625, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046877, 'direction_hit_rate': 0.8125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.064749, 'direction_hit_rate': 0.1875}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 40, 'primary_hit_rate': 0.025, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.02304, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.016902`, avg `0.006637`, median `0.010862`
- 5d: sample `8`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.020705`, avg `0.008477`, median `0.015644`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.875`, primary_mae `0.023284`, avg `0.013648`, median `0.008808`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.047549`, avg `0.042727`, median `0.050926`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.625`, primary_mae `0.012491`, avg `0.119306`, median `0.120549`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.1875`, primary_closer `0.3125`, primary_mae `0.012957`, avg `0.01166`, median `0.015344`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.5625`, primary_mae `0.018422`, avg `0.011383`, median `0.012047`
- 10d: sample `16`, primary_hit `0.1875`, primary_closer `0.8125`, primary_mae `0.018444`, avg `0.019598`, median `0.018154`
- 20d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.051712`, avg `0.044641`, median `0.058396`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.625`, primary_mae `0.016759`, avg `0.115749`, median `0.11635`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.018029`, avg `-0.000946`, median `-0.008144`
- 5d: sample `16`, primary_hit `0.8125`, primary_closer `0.5`, primary_mae `0.014619`, avg `-0.006995`, median `-0.01072`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.1875`, primary_mae `0.053144`, avg `-0.007625`, median `-0.015038`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.5`, primary_mae `0.056015`, avg `-0.004172`, median `-0.021111`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.086377`, avg `0.012906`, median `-0.03835`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3125`, primary_closer `0.325`, primary_mae `0.018968`, avg `0.008763`, median `0.012244`
- 5d: sample `80`, primary_hit `0.3875`, primary_closer `0.4125`, primary_mae `0.020962`, avg `0.011607`, median `0.009975`
- 10d: sample `80`, primary_hit `0.3`, primary_closer `0.4375`, primary_mae `0.043849`, avg `0.020766`, median `0.017043`
- 20d: sample `80`, primary_hit `0.25`, primary_closer `0.325`, primary_mae `0.061438`, avg `0.045559`, median `0.050391`
- 60d: sample `80`, primary_hit `0.1875`, primary_closer `0.45`, primary_mae `0.064749`, avg `0.097947`, median `0.116117`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3125`, primary_closer `0.325`, primary_mae `0.018968`, avg `0.008763`, median `0.012244`
- 5d: sample `80`, primary_hit `0.3875`, primary_closer `0.4125`, primary_mae `0.020962`, avg `0.011607`, median `0.009975`
- 10d: sample `80`, primary_hit `0.3`, primary_closer `0.4375`, primary_mae `0.043849`, avg `0.020766`, median `0.017043`
- 20d: sample `80`, primary_hit `0.25`, primary_closer `0.325`, primary_mae `0.061438`, avg `0.045559`, median `0.050391`
- 60d: sample `80`, primary_hit `0.1875`, primary_closer `0.45`, primary_mae `0.064749`, avg `0.097947`, median `0.116117`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.325`, primary_closer `0.375`, primary_mae `0.013151`, avg `0.005649`, median `0.011557`
- 5d: sample `40`, primary_hit `0.375`, primary_closer `0.475`, primary_mae `0.017323`, avg `0.007386`, median `0.00893`
- 10d: sample `40`, primary_hit `0.2`, primary_closer `0.675`, primary_mae `0.018252`, avg `0.016378`, median `0.012344`
- 20d: sample `40`, primary_hit `0.15`, primary_closer `0.325`, primary_mae `0.049471`, avg `0.044153`, median `0.048851`
- 60d: sample `40`, primary_hit `0.025`, primary_closer `0.525`, primary_mae `0.02304`, avg `0.105654`, median `0.112386`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.3`, primary_closer `0.275`, primary_mae `0.024786`, avg `0.011876`, median `0.015584`
- 5d: sample `40`, primary_hit `0.4`, primary_closer `0.35`, primary_mae `0.024601`, avg `0.015829`, median `0.013573`
- 10d: sample `40`, primary_hit `0.4`, primary_closer `0.2`, primary_mae `0.069445`, avg `0.025155`, median `0.029468`
- 20d: sample `40`, primary_hit `0.35`, primary_closer `0.325`, primary_mae `0.073406`, avg `0.046966`, median `0.055075`
- 60d: sample `40`, primary_hit `0.35`, primary_closer `0.375`, primary_mae `0.106458`, avg `0.09024`, median `0.128873`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.3125`, primary_closer `0.325`, primary_mae `0.018968`, avg `0.008763`, median `0.012244`
- 5d: sample `80`, primary_hit `0.3875`, primary_closer `0.4125`, primary_mae `0.020962`, avg `0.011607`, median `0.009975`
- 10d: sample `80`, primary_hit `0.3`, primary_closer `0.4375`, primary_mae `0.043849`, avg `0.020766`, median `0.017043`
- 20d: sample `80`, primary_hit `0.25`, primary_closer `0.325`, primary_mae `0.061438`, avg `0.045559`, median `0.050391`
- 60d: sample `80`, primary_hit `0.1875`, primary_closer `0.45`, primary_mae `0.064749`, avg `0.097947`, median `0.116117`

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
