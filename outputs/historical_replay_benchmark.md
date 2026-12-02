# Historical Replay Benchmark

Generated at: `2026-12-02T17:56:34.827754+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `WEAK`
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
- primary_hit_rate: `0.5875`
- secondary_hit_rate: `0.4125`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.017941`
- secondary_mean_absolute_error: `0.018685`
- primary_error_advantage: `0.000744`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4833`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.021746`
- secondary_mean_absolute_error: `0.022253`
- primary_error_advantage: `0.000507`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.675`
- secondary_hit_rate: `0.325`
- primary_vs_secondary_accuracy_spread: `0.35`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.032009`
- secondary_mean_absolute_error: `0.032985`
- primary_error_advantage: `0.000976`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5667`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.072275`
- secondary_mean_absolute_error: `0.067802`
- primary_error_advantage: `-0.004473`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5167`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.111223`
- secondary_mean_absolute_error: `0.117833`
- primary_error_advantage: `0.00661`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.55`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.017305`, as_primary `0`, as_primary_hit `None`, avg `-0.000158`, median `-0.004292`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.021104`, as_primary `0`, as_primary_hit `None`, avg `-0.001911`, median `-0.004648`
- 10d: sample `80`, direction_hit `0.325`, path_mae `0.028245`, as_primary `0`, as_primary_hit `None`, avg `-0.003029`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.05301`, as_primary `0`, as_primary_hit `None`, avg `0.008434`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.094987`, as_primary `0`, as_primary_hit `None`, avg `0.00726`, median `0.002834`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.01828`, as_primary `0`, as_primary_hit `None`, avg `-0.000158`, median `-0.004292`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.022501`, as_primary `0`, as_primary_hit `None`, avg `-0.001911`, median `-0.004648`
- 10d: sample `80`, direction_hit `0.325`, path_mae `0.037153`, as_primary `0`, as_primary_hit `None`, avg `-0.003029`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.078504`, as_primary `0`, as_primary_hit `None`, avg `0.008434`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.128335`, as_primary `0`, as_primary_hit `None`, avg `0.00726`, median `0.002834`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.017941`, as_primary `80`, as_primary_hit `0.4125`, avg `-0.000158`, median `-0.004292`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.021746`, as_primary `80`, as_primary_hit `0.4625`, avg `-0.001911`, median `-0.004648`
- 10d: sample `80`, direction_hit `0.675`, path_mae `0.032009`, as_primary `80`, as_primary_hit `0.325`, avg `-0.003029`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.072275`, as_primary `80`, as_primary_hit `0.4875`, avg `0.008434`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.111223`, as_primary `80`, as_primary_hit `0.5125`, avg `0.00726`, median `0.002834`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.01717`, as_primary `0`, as_primary_hit `None`, avg `-0.000158`, median `-0.004292`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.021436`, as_primary `0`, as_primary_hit `None`, avg `-0.001911`, median `-0.004648`
- 10d: sample `80`, direction_hit `0.325`, path_mae `0.027707`, as_primary `0`, as_primary_hit `None`, avg `-0.003029`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.049351`, as_primary `0`, as_primary_hit `None`, avg `0.008434`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.09009`, as_primary `0`, as_primary_hit `None`, avg `0.00726`, median `0.002834`

## Edge Status Performance

### RISK_WARNING
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.018881`, avg `0.00793`, median `0.004106`
- 5d: sample `40`, primary_hit `0.5`, primary_closer `0.475`, primary_mae `0.024203`, avg `0.006715`, median `-1.3e-05`
- 10d: sample `40`, primary_hit `0.55`, primary_closer `0.525`, primary_mae `0.037842`, avg `0.005624`, median `-0.014148`
- 20d: sample `40`, primary_hit `0.5`, primary_closer `0.425`, primary_mae `0.084542`, avg `0.017117`, median `-0.000401`
- 60d: sample `40`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.135088`, avg `0.015465`, median `0.007695`

### WEAK_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.725`, primary_closer `0.55`, primary_mae `0.017001`, avg `-0.008246`, median `-0.010064`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.5`, primary_mae `0.019289`, avg `-0.010536`, median `-0.009462`
- 10d: sample `40`, primary_hit `0.8`, primary_closer `0.55`, primary_mae `0.026176`, avg `-0.011681`, median `-0.014307`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.475`, primary_mae `0.060009`, avg `-0.000249`, median `-0.001364`
- 60d: sample `40`, primary_hit `0.525`, primary_closer `0.55`, primary_mae `0.087357`, avg `-0.000944`, median `-0.014598`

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
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.45`, primary_mae `0.017941`, avg `-0.000158`, median `-0.004292`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.4875`, primary_mae `0.021746`, avg `-0.001911`, median `-0.004648`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.5375`, primary_mae `0.032009`, avg `-0.003029`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.45`, primary_mae `0.072275`, avg `0.008434`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.111223`, avg `0.00726`, median `0.002834`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.017941, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5375, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.021746, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.675, 'primary_closer_than_secondary_rate': 0.5375, 'primary_mean_absolute_error': 0.032009, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.072275, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.111223, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01717, 'direction_hit_rate': 0.4125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01828, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5875, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.017941, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021104, 'direction_hit_rate': 0.4625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.022501, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5375, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.021746, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.675, 'secondary_hit_rate': 0.325, 'primary_vs_secondary_accuracy_spread': 0.35, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027707, 'direction_hit_rate': 0.325}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037153, 'direction_hit_rate': 0.325}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.675, 'primary_closer_than_secondary_rate': 0.5375, 'primary_mean_absolute_error': 0.032009, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.049351, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.078504, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.072275, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.09009, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.128335, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.111223, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.016183`, avg `-0.002751`, median `-0.007445`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.022218`, avg `-0.000966`, median `-0.005203`
- 10d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.028408`, avg `-0.007901`, median `-0.027951`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.058868`, avg `0.002467`, median `-0.010097`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.081936`, avg `-0.030667`, median `-0.05826`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.6875`, primary_closer `0.375`, primary_mae `0.015896`, avg `-0.002056`, median `-0.004194`
- 5d: sample `16`, primary_hit `0.6875`, primary_closer `0.4375`, primary_mae `0.023036`, avg `-0.002121`, median `-0.009666`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.029631`, avg `-0.007906`, median `-0.026955`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.5625`, primary_mae `0.070465`, avg `0.013996`, median `0.011966`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.104243`, avg `0.008553`, median `0.02579`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.022625`, avg `0.017446`, median `0.030615`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.4375`, primary_mae `0.029216`, avg `0.018142`, median `0.028092`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.048384`, avg `0.018212`, median `0.001766`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.101353`, avg `0.026406`, median `0.000891`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.164101`, avg `0.025077`, median `0.004007`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.45`, primary_mae `0.017941`, avg `-0.000158`, median `-0.004292`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.4875`, primary_mae `0.021746`, avg `-0.001911`, median `-0.004648`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.5375`, primary_mae `0.032009`, avg `-0.003029`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.45`, primary_mae `0.072275`, avg `0.008434`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.111223`, avg `0.00726`, median `0.002834`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.45`, primary_mae `0.017941`, avg `-0.000158`, median `-0.004292`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.4875`, primary_mae `0.021746`, avg `-0.001911`, median `-0.004648`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.5375`, primary_mae `0.032009`, avg `-0.003029`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.45`, primary_mae `0.072275`, avg `0.008434`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.111223`, avg `0.00726`, median `0.002834`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.7`, primary_closer `0.4833`, primary_mae `0.016806`, avg `-0.005981`, median `-0.008299`
- 5d: sample `60`, primary_hit `0.6167`, primary_closer `0.5`, primary_mae `0.019741`, avg `-0.008827`, median `-0.013409`
- 10d: sample `60`, primary_hit `0.75`, primary_closer `0.5667`, primary_mae `0.026366`, avg `-0.011449`, median `-0.016078`
- 20d: sample `60`, primary_hit `0.5167`, primary_closer `0.5167`, primary_mae `0.062533`, avg `0.002833`, median `-0.001364`
- 60d: sample `60`, primary_hit `0.5167`, primary_closer `0.55`, primary_mae `0.093153`, avg `0.000745`, median `-0.004604`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.021345`, avg `0.017312`, median `0.028008`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.45`, primary_mae `0.027762`, avg `0.018838`, median `0.028092`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.048937`, avg `0.022232`, median `0.022053`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.101501`, avg `0.025237`, median `0.003252`
- 60d: sample `20`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.165431`, avg `0.026807`, median `0.016813`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.45`, primary_mae `0.017941`, avg `-0.000158`, median `-0.004292`
- 5d: sample `80`, primary_hit `0.5375`, primary_closer `0.4875`, primary_mae `0.021746`, avg `-0.001911`, median `-0.004648`
- 10d: sample `80`, primary_hit `0.675`, primary_closer `0.5375`, primary_mae `0.032009`, avg `-0.003029`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.45`, primary_mae `0.072275`, avg `0.008434`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.111223`, avg `0.00726`, median `0.002834`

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
