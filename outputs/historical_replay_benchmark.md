# Historical Replay Benchmark

Generated at: `2026-12-04T02:11:00.443401+00:00`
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
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.45`
- primary_vs_secondary_accuracy_spread: `0.1`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.019695`
- secondary_mean_absolute_error: `0.017411`
- primary_error_advantage: `-0.002284`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4833`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.024745`
- secondary_mean_absolute_error: `0.023486`
- primary_error_advantage: `-0.001259`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.039001`
- secondary_mean_absolute_error: `0.032167`
- primary_error_advantage: `-0.006834`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.3667`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.6875`
- secondary_hit_rate: `0.3125`
- primary_vs_secondary_accuracy_spread: `0.375`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.054024`
- secondary_mean_absolute_error: `0.050585`
- primary_error_advantage: `-0.003439`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5833`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.7125`
- secondary_hit_rate: `0.2875`
- primary_vs_secondary_accuracy_spread: `0.425`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.042941`
- secondary_mean_absolute_error: `0.042204`
- primary_error_advantage: `-0.000737`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5167`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.625`, path_mae `0.016675`, as_primary `0`, as_primary_hit `None`, avg `0.005626`, median `0.006572`
- 5d: sample `80`, direction_hit `0.5875`, path_mae `0.022965`, as_primary `0`, as_primary_hit `None`, avg `0.00993`, median `0.008136`
- 10d: sample `80`, direction_hit `0.725`, path_mae `0.033056`, as_primary `0`, as_primary_hit `None`, avg `0.022226`, median `0.017776`
- 20d: sample `80`, direction_hit `0.8625`, path_mae `0.033934`, as_primary `0`, as_primary_hit `None`, avg `0.052788`, median `0.05478`
- 60d: sample `80`, direction_hit `0.9625`, path_mae `0.034196`, as_primary `0`, as_primary_hit `None`, avg `0.126696`, median `0.12163`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.625`, path_mae `0.018694`, as_primary `60`, as_primary_hit `0.6167`, avg `0.005626`, median `0.006572`
- 5d: sample `80`, direction_hit `0.5875`, path_mae `0.026453`, as_primary `60`, as_primary_hit `0.55`, avg `0.00993`, median `0.008136`
- 10d: sample `80`, direction_hit `0.725`, path_mae `0.040509`, as_primary `60`, as_primary_hit `0.7`, avg `0.022226`, median `0.017776`
- 20d: sample `80`, direction_hit `0.8625`, path_mae `0.048555`, as_primary `60`, as_primary_hit `0.8667`, avg `0.052788`, median `0.05478`
- 60d: sample `80`, direction_hit `0.9625`, path_mae `0.041752`, as_primary `60`, as_primary_hit `0.95`, avg `0.126696`, median `0.12163`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.375`, path_mae `0.019245`, as_primary `20`, as_primary_hit `0.65`, avg `0.005626`, median `0.006572`
- 5d: sample `80`, direction_hit `0.4125`, path_mae `0.023763`, as_primary `20`, as_primary_hit `0.7`, avg `0.00993`, median `0.008136`
- 10d: sample `80`, direction_hit `0.275`, path_mae `0.034697`, as_primary `20`, as_primary_hit `0.8`, avg `0.022226`, median `0.017776`
- 20d: sample `80`, direction_hit `0.1375`, path_mae `0.061512`, as_primary `20`, as_primary_hit `0.85`, avg `0.052788`, median `0.05478`
- 60d: sample `80`, direction_hit `0.0375`, path_mae `0.044703`, as_primary `20`, as_primary_hit `1.0`, avg `0.126696`, median `0.12163`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.625`, path_mae `0.016855`, as_primary `0`, as_primary_hit `None`, avg `0.005626`, median `0.006572`
- 5d: sample `80`, direction_hit `0.5875`, path_mae `0.022061`, as_primary `0`, as_primary_hit `None`, avg `0.00993`, median `0.008136`
- 10d: sample `80`, direction_hit `0.725`, path_mae `0.029622`, as_primary `0`, as_primary_hit `None`, avg `0.022226`, median `0.017776`
- 20d: sample `80`, direction_hit `0.8625`, path_mae `0.032932`, as_primary `0`, as_primary_hit `None`, avg `0.052788`, median `0.05478`
- 60d: sample `80`, direction_hit `0.9625`, path_mae `0.032923`, as_primary `0`, as_primary_hit `None`, avg `0.126696`, median `0.12163`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.55`, primary_closer `0.45`, primary_mae `0.019695`, avg `0.005626`, median `0.006572`
- 5d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.024745`, avg `0.00993`, median `0.008136`
- 10d: sample `80`, primary_hit `0.575`, primary_closer `0.375`, primary_mae `0.039001`, avg `0.022226`, median `0.017776`
- 20d: sample `80`, primary_hit `0.6875`, primary_closer `0.475`, primary_mae `0.054024`, avg `0.052788`, median `0.05478`
- 60d: sample `80`, primary_hit `0.7125`, primary_closer `0.4875`, primary_mae `0.042941`, avg `0.126696`, median `0.12163`

## Predictor Performance

### bounce_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.65`, primary_closer `0.55`, primary_mae `0.011145`, avg `0.003747`, median `0.004678`
- 5d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.01568`, avg `0.00182`, median `0.004536`
- 10d: sample `20`, primary_hit `0.7`, primary_closer `0.45`, primary_mae `0.016413`, avg `0.003974`, median `0.006554`
- 20d: sample `20`, primary_hit `0.9`, primary_closer `0.65`, primary_mae `0.027243`, avg `0.031852`, median `0.03365`
- 60d: sample `20`, primary_hit `0.95`, primary_closer `0.65`, primary_mae `0.029662`, avg `0.088002`, median `0.086611`

### downside_continuation_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### trend_reversal_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.6`, primary_closer `0.45`, primary_mae `0.01932`, avg `0.004884`, median `0.004899`
- 5d: sample `40`, primary_hit `0.55`, primary_closer `0.475`, primary_mae `0.026487`, avg `0.009158`, median `0.008915`
- 10d: sample `40`, primary_hit `0.7`, primary_closer `0.325`, primary_mae `0.044799`, avg `0.020961`, median `0.024005`
- 20d: sample `40`, primary_hit `0.85`, primary_closer `0.55`, primary_mae `0.051184`, avg `0.047752`, median `0.053799`
- 60d: sample `40`, primary_hit `0.95`, primary_closer `0.45`, primary_mae `0.044125`, avg `0.112513`, median `0.120104`

### risk_expansion_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.028994`, avg `0.00899`, median `0.013697`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.45`, primary_mae `0.030328`, avg `0.019587`, median `0.023277`
- 10d: sample `20`, primary_hit `0.2`, primary_closer `0.4`, primary_mae `0.049994`, avg `0.043008`, median `0.036966`
- 20d: sample `20`, primary_hit `0.15`, primary_closer `0.15`, primary_mae `0.086483`, avg `0.083797`, median `0.087726`
- 60d: sample `20`, primary_hit `0.0`, primary_closer `0.4`, primary_mae `0.053852`, avg `0.193755`, median `0.20107`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.011145, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.01568, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.016413, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.9, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.027243, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.95, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.029662, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_vs_secondary_accuracy_spread': 0.1, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.016675, 'direction_hit_rate': 0.625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019245, 'direction_hit_rate': 0.375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.011145, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.022061, 'direction_hit_rate': 0.5875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026453, 'direction_hit_rate': 0.5875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.01568, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029622, 'direction_hit_rate': 0.725}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.040509, 'direction_hit_rate': 0.725}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.7, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.016413, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6875, 'secondary_hit_rate': 0.3125, 'primary_vs_secondary_accuracy_spread': 0.375, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.032932, 'direction_hit_rate': 0.8625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.061512, 'direction_hit_rate': 0.1375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.9, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.027243, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.7125, 'secondary_hit_rate': 0.2875, 'primary_vs_secondary_accuracy_spread': 0.425, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.032923, 'direction_hit_rate': 0.9625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.044703, 'direction_hit_rate': 0.0375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.95, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.029662, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.017481`, avg `-0.002103`, median `-0.005402`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.024771`, avg `-0.000544`, median `0.000489`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.0`, primary_mae `0.059784`, avg `-0.005622`, median `-0.003208`
- 20d: sample `8`, primary_hit `0.875`, primary_closer `0.625`, primary_mae `0.042676`, avg `0.04999`, median `0.058396`
- 60d: sample `8`, primary_hit `1.0`, primary_closer `0.25`, primary_mae `0.020119`, avg `0.118284`, median `0.12163`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.016208`, avg `0.002364`, median `0.003357`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.024592`, avg `0.0019`, median `-0.002834`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.0625`, primary_mae `0.04919`, avg `0.007646`, median `0.01205`
- 20d: sample `16`, primary_hit `0.75`, primary_closer `0.5`, primary_mae `0.050279`, avg `0.042397`, median `0.050926`
- 60d: sample `16`, primary_hit `1.0`, primary_closer `0.375`, primary_mae `0.019119`, avg `0.120893`, median `0.12163`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.027119`, avg `0.005566`, median `0.006908`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.5`, primary_mae `0.031469`, avg `0.017734`, median `0.008564`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.4375`, primary_mae `0.052394`, avg `0.043038`, median `0.035675`
- 20d: sample `16`, primary_hit `0.125`, primary_closer `0.125`, primary_mae `0.094233`, avg `0.090874`, median `0.101171`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.25`, primary_mae `0.060083`, avg `0.210833`, median `0.218315`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.55`, primary_closer `0.45`, primary_mae `0.019695`, avg `0.005626`, median `0.006572`
- 5d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.024745`, avg `0.00993`, median `0.008136`
- 10d: sample `80`, primary_hit `0.575`, primary_closer `0.375`, primary_mae `0.039001`, avg `0.022226`, median `0.017776`
- 20d: sample `80`, primary_hit `0.6875`, primary_closer `0.475`, primary_mae `0.054024`, avg `0.052788`, median `0.05478`
- 60d: sample `80`, primary_hit `0.7125`, primary_closer `0.4875`, primary_mae `0.042941`, avg `0.126696`, median `0.12163`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.55`, primary_closer `0.45`, primary_mae `0.019695`, avg `0.005626`, median `0.006572`
- 5d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.024745`, avg `0.00993`, median `0.008136`
- 10d: sample `80`, primary_hit `0.575`, primary_closer `0.375`, primary_mae `0.039001`, avg `0.022226`, median `0.017776`
- 20d: sample `80`, primary_hit `0.6875`, primary_closer `0.475`, primary_mae `0.054024`, avg `0.052788`, median `0.05478`
- 60d: sample `80`, primary_hit `0.7125`, primary_closer `0.4875`, primary_mae `0.042941`, avg `0.126696`, median `0.12163`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.6167`, primary_closer `0.4833`, primary_mae `0.016595`, avg `0.004505`, median `0.004678`
- 5d: sample `60`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.022885`, avg `0.006712`, median `0.008034`
- 10d: sample `60`, primary_hit `0.7`, primary_closer `0.3667`, primary_mae `0.035337`, avg `0.015299`, median `0.014521`
- 20d: sample `60`, primary_hit `0.8667`, primary_closer `0.5833`, primary_mae `0.043204`, avg `0.042452`, median `0.044239`
- 60d: sample `60`, primary_hit `0.95`, primary_closer `0.5167`, primary_mae `0.039304`, avg `0.104343`, median `0.113154`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.028994`, avg `0.00899`, median `0.013697`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.45`, primary_mae `0.030328`, avg `0.019587`, median `0.023277`
- 10d: sample `20`, primary_hit `0.2`, primary_closer `0.4`, primary_mae `0.049994`, avg `0.043008`, median `0.036966`
- 20d: sample `20`, primary_hit `0.15`, primary_closer `0.15`, primary_mae `0.086483`, avg `0.083797`, median `0.087726`
- 60d: sample `20`, primary_hit `0.0`, primary_closer `0.4`, primary_mae `0.053852`, avg `0.193755`, median `0.20107`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.55`, primary_closer `0.45`, primary_mae `0.019695`, avg `0.005626`, median `0.006572`
- 5d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.024745`, avg `0.00993`, median `0.008136`
- 10d: sample `80`, primary_hit `0.575`, primary_closer `0.375`, primary_mae `0.039001`, avg `0.022226`, median `0.017776`
- 20d: sample `80`, primary_hit `0.6875`, primary_closer `0.475`, primary_mae `0.054024`, avg `0.052788`, median `0.05478`
- 60d: sample `80`, primary_hit `0.7125`, primary_closer `0.4875`, primary_mae `0.042941`, avg `0.126696`, median `0.12163`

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
