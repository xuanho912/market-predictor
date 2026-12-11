# Historical Replay Benchmark

Generated at: `2026-12-11T20:08:17.853942+00:00`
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
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.023628`
- secondary_mean_absolute_error: `0.019511`
- primary_error_advantage: `-0.004117`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.6`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.525`
- primary_mean_absolute_error: `0.026592`
- secondary_mean_absolute_error: `0.027245`
- primary_error_advantage: `0.000653`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.55`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4125`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.1625`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.038009`
- secondary_mean_absolute_error: `0.030857`
- primary_error_advantage: `-0.007152`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.4`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.3875`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `-0.225`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.052992`
- secondary_mean_absolute_error: `0.037075`
- primary_error_advantage: `-0.015917`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.35`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.2125`
- secondary_hit_rate: `0.7875`
- primary_vs_secondary_accuracy_spread: `-0.575`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.056295`
- secondary_mean_absolute_error: `0.046934`
- primary_error_advantage: `-0.009361`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.35`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.018765`, as_primary `0`, as_primary_hit `None`, avg `0.000673`, median `0.002678`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.025367`, as_primary `0`, as_primary_hit `None`, avg `0.005115`, median `0.003033`
- 10d: sample `80`, direction_hit `0.575`, path_mae `0.032153`, as_primary `0`, as_primary_hit `None`, avg `0.009512`, median `0.006118`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.036616`, as_primary `0`, as_primary_hit `None`, avg `0.013283`, median `0.008837`
- 60d: sample `80`, direction_hit `0.7875`, path_mae `0.048455`, as_primary `0`, as_primary_hit `None`, avg `0.053514`, median `0.061914`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.021033`, as_primary `0`, as_primary_hit `None`, avg `0.000673`, median `0.002678`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.02993`, as_primary `0`, as_primary_hit `None`, avg `0.005115`, median `0.003033`
- 10d: sample `80`, direction_hit `0.575`, path_mae `0.038884`, as_primary `0`, as_primary_hit `None`, avg `0.009512`, median `0.006118`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.057564`, as_primary `0`, as_primary_hit `None`, avg `0.013283`, median `0.008837`
- 60d: sample `80`, direction_hit `0.7875`, path_mae `0.060562`, as_primary `0`, as_primary_hit `None`, avg `0.053514`, median `0.061914`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4875`, path_mae `0.023628`, as_primary `80`, as_primary_hit `0.5125`, avg `0.000673`, median `0.002678`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.026592`, as_primary `80`, as_primary_hit `0.5375`, avg `0.005115`, median `0.003033`
- 10d: sample `80`, direction_hit `0.4125`, path_mae `0.038009`, as_primary `80`, as_primary_hit `0.575`, avg `0.009512`, median `0.006118`
- 20d: sample `80`, direction_hit `0.3875`, path_mae `0.052992`, as_primary `80`, as_primary_hit `0.6125`, avg `0.013283`, median `0.008837`
- 60d: sample `80`, direction_hit `0.2125`, path_mae `0.056295`, as_primary `80`, as_primary_hit `0.7875`, avg `0.053514`, median `0.061914`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5125`, path_mae `0.018775`, as_primary `0`, as_primary_hit `None`, avg `0.000673`, median `0.002678`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.024036`, as_primary `0`, as_primary_hit `None`, avg `0.005115`, median `0.003033`
- 10d: sample `80`, direction_hit `0.575`, path_mae `0.028008`, as_primary `0`, as_primary_hit `None`, avg `0.009512`, median `0.006118`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.033269`, as_primary `0`, as_primary_hit `None`, avg `0.013283`, median `0.008837`
- 60d: sample `80`, direction_hit `0.7875`, path_mae `0.046953`, as_primary `0`, as_primary_hit `None`, avg `0.053514`, median `0.061914`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.023628`, avg `0.000673`, median `0.002678`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.026592`, avg `0.005115`, median `0.003033`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.038009`, avg `0.009512`, median `0.006118`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.3625`, primary_mae `0.052992`, avg `0.013283`, median `0.008837`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.056295`, avg `0.053514`, median `0.061914`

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
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.023628`, avg `0.000673`, median `0.002678`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.026592`, avg `0.005115`, median `0.003033`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.038009`, avg `0.009512`, median `0.006118`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.3625`, primary_mae `0.052992`, avg `0.013283`, median `0.008837`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.056295`, avg `0.053514`, median `0.061914`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.4125, 'primary_mean_absolute_error': 0.023628, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.026592, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4125, 'primary_closer_than_secondary_rate': 0.4125, 'primary_mean_absolute_error': 0.038009, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.052992, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.2125, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.056295, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018765, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023628, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.4125, 'primary_mean_absolute_error': 0.023628, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.525, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024036, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02993, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.026592, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.1625, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028008, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.038884, 'direction_hit_rate': 0.575}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4125, 'primary_closer_than_secondary_rate': 0.4125, 'primary_mean_absolute_error': 0.038009, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': -0.225, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.033269, 'direction_hit_rate': 0.6125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.057564, 'direction_hit_rate': 0.6125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.052992, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.2125, 'secondary_hit_rate': 0.7875, 'primary_vs_secondary_accuracy_spread': -0.575, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046953, 'direction_hit_rate': 0.7875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.060562, 'direction_hit_rate': 0.7875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.2125, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.056295, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.026931`, avg `-0.002017`, median `0.000795`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.019031`, avg `-0.006261`, median `-0.009908`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.75`, primary_mae `0.024573`, avg `0.008567`, median `0.003623`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.625`, primary_mae `0.031354`, avg `0.017817`, median `0.007363`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.5`, primary_mae `0.020599`, avg `0.076081`, median `0.072173`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.375`, primary_mae `0.027268`, avg `-0.001679`, median `0.004991`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.625`, primary_mae `0.026436`, avg `0.001537`, median `-0.002181`
- 10d: sample `16`, primary_hit `0.3125`, primary_closer `0.625`, primary_mae `0.031646`, avg `0.014459`, median `0.00721`
- 20d: sample `16`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.040351`, avg `0.027462`, median `0.025401`
- 60d: sample `16`, primary_hit `0.125`, primary_closer `0.4375`, primary_mae `0.025395`, avg `0.061826`, median `0.061131`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.4375`, primary_mae `0.026497`, avg `0.000464`, median `-0.001797`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.625`, primary_mae `0.029554`, avg `0.013938`, median `0.004709`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.04945`, avg `0.000255`, median `0.001836`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.25`, primary_mae `0.069529`, avg `-0.013767`, median `-0.007621`
- 60d: sample `16`, primary_hit `0.125`, primary_closer `0.4375`, primary_mae `0.050769`, avg `0.056487`, median `0.072514`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.023628`, avg `0.000673`, median `0.002678`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.026592`, avg `0.005115`, median `0.003033`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.038009`, avg `0.009512`, median `0.006118`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.3625`, primary_mae `0.052992`, avg `0.013283`, median `0.008837`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.056295`, avg `0.053514`, median `0.061914`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.023628`, avg `0.000673`, median `0.002678`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.026592`, avg `0.005115`, median `0.003033`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.038009`, avg `0.009512`, median `0.006118`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.3625`, primary_mae `0.052992`, avg `0.013283`, median `0.008837`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.056295`, avg `0.053514`, median `0.061914`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.028664`, avg `0.000224`, median `0.004991`
- 5d: sample `20`, primary_hit `0.55`, primary_closer `0.6`, primary_mae `0.025521`, avg `0.00157`, median `-0.002181`
- 10d: sample `20`, primary_hit `0.35`, primary_closer `0.65`, primary_mae `0.030213`, avg `0.011482`, median `0.005964`
- 20d: sample `20`, primary_hit `0.2`, primary_closer `0.55`, primary_mae `0.038374`, avg `0.025979`, median `0.023949`
- 60d: sample `20`, primary_hit `0.1`, primary_closer `0.4`, primary_mae `0.025324`, avg `0.059359`, median `0.061131`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.55`, primary_closer `0.35`, primary_mae `0.023993`, avg `0.000109`, median `-0.001707`
- 5d: sample `40`, primary_hit `0.475`, primary_closer `0.475`, primary_mae `0.028578`, avg `0.005695`, median `0.002479`
- 10d: sample `40`, primary_hit `0.45`, primary_closer `0.3`, primary_mae `0.044706`, avg `0.005378`, median `0.005177`
- 20d: sample `40`, primary_hit `0.5`, primary_closer `0.275`, primary_mae `0.058049`, avg `0.000936`, median `7.7e-05`
- 60d: sample `40`, primary_hit `0.2`, primary_closer `0.325`, primary_mae `0.061722`, avg `0.055055`, median `0.073009`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.023628`, avg `0.000673`, median `0.002678`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.026592`, avg `0.005115`, median `0.003033`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.038009`, avg `0.009512`, median `0.006118`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.3625`, primary_mae `0.052992`, avg `0.013283`, median `0.008837`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.056295`, avg `0.053514`, median `0.061914`

### flow_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.023628`, avg `0.000673`, median `0.002678`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.525`, primary_mae `0.026592`, avg `0.005115`, median `0.003033`
- 10d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.038009`, avg `0.009512`, median `0.006118`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.3625`, primary_mae `0.052992`, avg `0.013283`, median `0.008837`
- 60d: sample `80`, primary_hit `0.2125`, primary_closer `0.35`, primary_mae `0.056295`, avg `0.053514`, median `0.061914`

- data_enhancement_question: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
## Guardrails

- Historical replay is research evaluation only and cannot replace daily forward validation.
- Historical replay results must not be described as confirmed alpha.
- Forecast Accuracy Ledger remains immutable; this benchmark does not rewrite forecast_records.csv.
- No buy/sell, entry/exit, PnL, paper trading, or execution recommendation is produced.
- Alpha v1 threshold remains frozen at 0.32534311.
