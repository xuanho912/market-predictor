# Historical Replay Benchmark

Generated at: `2026-12-01T17:28:03.882449+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `PROMISING`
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
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.6`
- primary_mean_absolute_error: `0.019441`
- secondary_mean_absolute_error: `0.021535`
- primary_error_advantage: `0.002094`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.6`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.5625`
- primary_mean_absolute_error: `0.023662`
- secondary_mean_absolute_error: `0.02517`
- primary_error_advantage: `0.001508`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5833`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.6625`
- secondary_hit_rate: `0.3375`
- primary_vs_secondary_accuracy_spread: `0.325`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.038556`
- secondary_mean_absolute_error: `0.039244`
- primary_error_advantage: `0.000688`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.45`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.074291`
- secondary_mean_absolute_error: `0.066506`
- primary_error_advantage: `-0.007785`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4833`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.114465`
- secondary_mean_absolute_error: `0.125088`
- primary_error_advantage: `0.010623`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.55`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.019394`, as_primary `0`, as_primary_hit `None`, avg `0.000441`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.023268`, as_primary `0`, as_primary_hit `None`, avg `-0.002242`, median `-0.004648`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.033306`, as_primary `0`, as_primary_hit `None`, avg `-0.00276`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.05256`, as_primary `0`, as_primary_hit `None`, avg `0.008942`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.525`, path_mae `0.099666`, as_primary `0`, as_primary_hit `None`, avg `0.006947`, median `0.003892`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.021131`, as_primary `0`, as_primary_hit `None`, avg `0.000441`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.026004`, as_primary `0`, as_primary_hit `None`, avg `-0.002242`, median `-0.004648`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.044936`, as_primary `0`, as_primary_hit `None`, avg `-0.00276`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.078873`, as_primary `0`, as_primary_hit `None`, avg `0.008942`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.525`, path_mae `0.138949`, as_primary `0`, as_primary_hit `None`, avg `0.006947`, median `0.003892`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.019441`, as_primary `80`, as_primary_hit `0.425`, avg `0.000441`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.023662`, as_primary `80`, as_primary_hit `0.4625`, avg `-0.002242`, median `-0.004648`
- 10d: sample `80`, direction_hit `0.6625`, path_mae `0.038556`, as_primary `80`, as_primary_hit `0.3375`, avg `-0.00276`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.074291`, as_primary `80`, as_primary_hit `0.4875`, avg `0.008942`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.475`, path_mae `0.114465`, as_primary `80`, as_primary_hit `0.525`, avg `0.006947`, median `0.003892`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.019309`, as_primary `0`, as_primary_hit `None`, avg `0.000441`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.022639`, as_primary `0`, as_primary_hit `None`, avg `-0.002242`, median `-0.004648`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.031198`, as_primary `0`, as_primary_hit `None`, avg `-0.00276`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.049362`, as_primary `0`, as_primary_hit `None`, avg `0.008942`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.525`, path_mae `0.094816`, as_primary `0`, as_primary_hit `None`, avg `0.006947`, median `0.003892`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.6`, primary_mae `0.019441`, avg `0.000441`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.023662`, avg `-0.002242`, median `-0.004648`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.4625`, primary_mae `0.038556`, avg `-0.00276`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.425`, primary_mae `0.074291`, avg `0.008942`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.114465`, avg `0.006947`, median `0.003892`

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
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.6`, primary_mae `0.019441`, avg `0.000441`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.023662`, avg `-0.002242`, median `-0.004648`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.4625`, primary_mae `0.038556`, avg `-0.00276`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.425`, primary_mae `0.074291`, avg `0.008942`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.114465`, avg `0.006947`, median `0.003892`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.019441, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5375, 'primary_closer_than_secondary_rate': 0.5625, 'primary_mean_absolute_error': 0.023662, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6625, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.038556, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.074291, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.114465, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.6, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019309, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021131, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.019441, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.5625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.022639, 'direction_hit_rate': 0.4625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026004, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5375, 'primary_closer_than_secondary_rate': 0.5625, 'primary_mean_absolute_error': 0.023662, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.3375, 'primary_vs_secondary_accuracy_spread': 0.325, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.031198, 'direction_hit_rate': 0.3375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.044936, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6625, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.038556, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.049362, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.078873, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.074291, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.094816, 'direction_hit_rate': 0.525}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.138949, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.114465, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.024411`, avg `0.005985`, median `0.003915`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.026595`, avg `0.00828`, median `-0.00065`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.625`, primary_mae `0.042325`, avg `0.013498`, median `0.001114`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.75`, primary_mae `0.0488`, avg `0.000237`, median `-0.017542`
- 60d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.086629`, avg `-0.053235`, median `-0.081862`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.5625`, primary_mae `0.021456`, avg `0.00502`, median `0.001973`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.5625`, primary_mae `0.027893`, avg `0.009136`, median `0.003605`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.047499`, avg `0.015812`, median `0.006735`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.5`, primary_mae `0.076161`, avg `0.028372`, median `0.022373`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5625`, primary_mae `0.124288`, avg `-0.001765`, median `-0.013625`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.3125`, primary_closer `0.5625`, primary_mae `0.023181`, avg `0.01321`, median `0.025164`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.5625`, primary_mae `0.030759`, avg `0.014886`, median `0.028092`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.050049`, avg `0.027079`, median `0.034436`
- 20d: sample `16`, primary_hit `0.375`, primary_closer `0.1875`, primary_mae `0.11419`, avg `0.041392`, median `0.023337`
- 60d: sample `16`, primary_hit `0.375`, primary_closer `0.3125`, primary_mae `0.195933`, avg `0.035393`, median `0.067502`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.6`, primary_mae `0.019441`, avg `0.000441`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.023662`, avg `-0.002242`, median `-0.004648`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.4625`, primary_mae `0.038556`, avg `-0.00276`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.425`, primary_mae `0.074291`, avg `0.008942`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.114465`, avg `0.006947`, median `0.003892`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.6`, primary_mae `0.019441`, avg `0.000441`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.023662`, avg `-0.002242`, median `-0.004648`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.4625`, primary_mae `0.038556`, avg `-0.00276`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.425`, primary_mae `0.074291`, avg `0.008942`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.114465`, avg `0.006947`, median `0.003892`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.6667`, primary_closer `0.6`, primary_mae `0.018474`, avg `-0.004491`, median `-0.008299`
- 5d: sample `60`, primary_hit `0.6167`, primary_closer `0.5833`, primary_mae `0.021952`, avg `-0.007938`, median `-0.010746`
- 10d: sample `60`, primary_hit `0.7167`, primary_closer `0.45`, primary_mae `0.0366`, avg `-0.009822`, median `-0.016078`
- 20d: sample `60`, primary_hit `0.5167`, primary_closer `0.4833`, primary_mae `0.066101`, avg `0.004549`, median `-0.001364`
- 60d: sample `60`, primary_hit `0.4833`, primary_closer `0.55`, primary_mae `0.094242`, avg `0.006596`, median `0.003352`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.6`, primary_mae `0.022341`, avg `0.015235`, median `0.028008`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.5`, primary_mae `0.028791`, avg `0.014846`, median `0.018155`
- 10d: sample `20`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.044423`, avg `0.018428`, median `0.006464`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.098863`, avg `0.022121`, median `0.003252`
- 60d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.175133`, avg `0.007998`, median `0.004007`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.6`, primary_mae `0.019441`, avg `0.000441`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.023662`, avg `-0.002242`, median `-0.004648`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.4625`, primary_mae `0.038556`, avg `-0.00276`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.425`, primary_mae `0.074291`, avg `0.008942`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.114465`, avg `0.006947`, median `0.003892`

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
