# Historical Replay Benchmark

Generated at: `2026-12-30T19:35:59.007848+00:00`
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
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.018587`
- secondary_mean_absolute_error: `0.016368`
- primary_error_advantage: `-0.002219`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.6`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.0875`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.023926`
- secondary_mean_absolute_error: `0.018195`
- primary_error_advantage: `-0.005731`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.475`
- secondary_hit_rate: `0.525`
- primary_vs_secondary_accuracy_spread: `-0.05`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.040653`
- secondary_mean_absolute_error: `0.028294`
- primary_error_advantage: `-0.012359`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.525`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.065461`
- secondary_mean_absolute_error: `0.045539`
- primary_error_advantage: `-0.019922`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.425`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.3375`
- secondary_hit_rate: `0.6625`
- primary_vs_secondary_accuracy_spread: `-0.325`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.094435`
- secondary_mean_absolute_error: `0.06915`
- primary_error_advantage: `-0.025285`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.425`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.015699`, as_primary `0`, as_primary_hit `None`, avg `-0.002835`, median `-0.002619`
- 5d: sample `80`, direction_hit `0.4875`, path_mae `0.018359`, as_primary `0`, as_primary_hit `None`, avg `-0.004954`, median `-0.00019`
- 10d: sample `80`, direction_hit `0.45`, path_mae `0.025916`, as_primary `0`, as_primary_hit `None`, avg `-0.004814`, median `-0.006514`
- 20d: sample `80`, direction_hit `0.5875`, path_mae `0.039249`, as_primary `0`, as_primary_hit `None`, avg `0.008938`, median `0.015856`
- 60d: sample `80`, direction_hit `0.6875`, path_mae `0.069981`, as_primary `0`, as_primary_hit `None`, avg `0.034688`, median `0.044781`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.017179`, as_primary `20`, as_primary_hit `0.4`, avg `-0.002835`, median `-0.002619`
- 5d: sample `80`, direction_hit `0.4875`, path_mae `0.021244`, as_primary `20`, as_primary_hit `0.4`, avg `-0.004954`, median `-0.00019`
- 10d: sample `80`, direction_hit `0.45`, path_mae `0.035063`, as_primary `20`, as_primary_hit `0.35`, avg `-0.004814`, median `-0.006514`
- 20d: sample `80`, direction_hit `0.5875`, path_mae `0.057451`, as_primary `20`, as_primary_hit `0.55`, avg `0.008938`, median `0.015856`
- 60d: sample `80`, direction_hit `0.6875`, path_mae `0.0869`, as_primary `20`, as_primary_hit `0.55`, avg `0.034688`, median `0.044781`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5375`, path_mae `0.019228`, as_primary `60`, as_primary_hit `0.4833`, avg `-0.002835`, median `-0.002619`
- 5d: sample `80`, direction_hit `0.5`, path_mae `0.023906`, as_primary `60`, as_primary_hit `0.5167`, avg `-0.004954`, median `-0.00019`
- 10d: sample `80`, direction_hit `0.55`, path_mae `0.040543`, as_primary `60`, as_primary_hit `0.4833`, avg `-0.004814`, median `-0.006514`
- 20d: sample `80`, direction_hit `0.4125`, path_mae `0.066505`, as_primary `60`, as_primary_hit `0.6`, avg `0.008938`, median `0.015856`
- 60d: sample `80`, direction_hit `0.3125`, path_mae `0.091582`, as_primary `60`, as_primary_hit `0.7333`, avg `0.034688`, median `0.044781`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.015263`, as_primary `0`, as_primary_hit `None`, avg `-0.002835`, median `-0.002619`
- 5d: sample `80`, direction_hit `0.4875`, path_mae `0.018002`, as_primary `0`, as_primary_hit `None`, avg `-0.004954`, median `-0.00019`
- 10d: sample `80`, direction_hit `0.45`, path_mae `0.025412`, as_primary `0`, as_primary_hit `None`, avg `-0.004814`, median `-0.006514`
- 20d: sample `80`, direction_hit `0.5875`, path_mae `0.038838`, as_primary `0`, as_primary_hit `None`, avg `0.008938`, median `0.015856`
- 60d: sample `80`, direction_hit `0.6875`, path_mae `0.065157`, as_primary `0`, as_primary_hit `None`, avg `0.034688`, median `0.044781`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.4625`, primary_mae `0.018587`, avg `-0.002835`, median `-0.002619`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.023926`, avg `-0.004954`, median `-0.00019`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.3875`, primary_mae `0.040653`, avg `-0.004814`, median `-0.006514`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.35`, primary_mae `0.065461`, avg `0.008938`, median `0.015856`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.3625`, primary_mae `0.094435`, avg `0.034688`, median `0.044781`

## Predictor Performance

### bounce_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.010616`, avg `-0.001765`, median `-0.001535`
- 5d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.011492`, avg `-0.00688`, median `-0.004452`
- 10d: sample `20`, primary_hit `0.6`, primary_closer `0.6`, primary_mae `0.023692`, avg `-0.005357`, median `-0.008001`
- 20d: sample `20`, primary_hit `0.45`, primary_closer `0.3`, primary_mae `0.065063`, avg `-0.002506`, median `0.008974`
- 60d: sample `20`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.090222`, avg `0.02673`, median `0.058786`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.55`, primary_closer `0.3`, primary_mae `0.021261`, avg `-0.002216`, median `-0.004145`
- 5d: sample `20`, primary_hit `0.4`, primary_closer `0.25`, primary_mae `0.028893`, avg `-0.000985`, median `0.001149`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.3`, primary_mae `0.037018`, avg `-0.003486`, median `0.000188`
- 20d: sample `20`, primary_hit `0.4`, primary_closer `0.35`, primary_mae `0.058116`, avg `0.010257`, median `0.012807`
- 60d: sample `20`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.108398`, avg `0.036463`, median `0.040018`

### trend_reversal_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.4`, primary_closer `0.65`, primary_mae `0.014313`, avg `-0.007476`, median `-0.007945`
- 5d: sample `20`, primary_hit `0.4`, primary_closer `0.45`, primary_mae `0.016227`, avg `-0.011381`, median `-0.012995`
- 10d: sample `20`, primary_hit `0.35`, primary_closer `0.45`, primary_mae `0.024261`, avg `-0.004192`, median `-0.008733`
- 20d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.044168`, avg `0.009688`, median `0.016513`
- 60d: sample `20`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.098505`, avg `0.019423`, median `0.020962`

### risk_expansion_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.028157`, avg `0.000116`, median `0.006371`
- 5d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.039093`, avg `-0.000571`, median `0.005086`
- 10d: sample `20`, primary_hit `0.5`, primary_closer `0.2`, primary_mae `0.077641`, avg `-0.006218`, median `-0.003319`
- 20d: sample `20`, primary_hit `0.35`, primary_closer `0.2`, primary_mae `0.094497`, avg `0.018314`, median `0.026931`
- 60d: sample `20`, primary_hit `0.2`, primary_closer `0.35`, primary_mae `0.080616`, avg `0.056137`, median `0.059309`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.010616, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.011492, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.023692, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.044168, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.2, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.080616, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.015263, 'direction_hit_rate': 0.4625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019228, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.010616, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.0875, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018002, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023906, 'direction_hit_rate': 0.5}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.011492, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.475, 'secondary_hit_rate': 0.525, 'primary_vs_secondary_accuracy_spread': -0.05, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025412, 'direction_hit_rate': 0.45}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.040543, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 20, 'primary_hit_rate': 0.6, 'primary_closer_than_secondary_rate': 0.6, 'primary_mean_absolute_error': 0.023692, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.038838, 'direction_hit_rate': 0.5875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.066505, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.044168, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3375, 'secondary_hit_rate': 0.6625, 'primary_vs_secondary_accuracy_spread': -0.325, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.065157, 'direction_hit_rate': 0.6875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.091582, 'direction_hit_rate': 0.3125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.2, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.080616, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.25`, primary_closer `0.75`, primary_mae `0.007911`, avg `-0.007281`, median `-0.009708`
- 5d: sample `8`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.009084`, avg `-0.010754`, median `-0.012995`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.019133`, avg `-0.002996`, median `-0.008236`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.053802`, avg `0.003375`, median `0.000365`
- 60d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.111839`, avg `0.009897`, median `-0.012836`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.3125`, primary_closer `0.625`, primary_mae `0.012826`, avg `-0.009401`, median `-0.009708`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.375`, primary_mae `0.016905`, avg `-0.013229`, median `-0.014548`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.5625`, primary_mae `0.022411`, avg `0.000219`, median `-0.005954`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.045958`, avg `0.00866`, median `0.019745`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.100377`, avg `0.018457`, median `0.004851`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.375`, primary_mae `0.028126`, avg `-0.001363`, median `0.006371`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.035918`, avg `-0.003554`, median `0.00023`
- 10d: sample `16`, primary_hit `0.5625`, primary_closer `0.25`, primary_mae `0.071678`, avg `-0.014549`, median `-0.016219`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.25`, primary_mae `0.089539`, avg `0.012072`, median `0.015856`
- 60d: sample `16`, primary_hit `0.25`, primary_closer `0.4375`, primary_mae `0.082538`, avg `0.046819`, median `0.055528`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.4625`, primary_mae `0.018587`, avg `-0.002835`, median `-0.002619`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.023926`, avg `-0.004954`, median `-0.00019`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.3875`, primary_mae `0.040653`, avg `-0.004814`, median `-0.006514`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.35`, primary_mae `0.065461`, avg `0.008938`, median `0.015856`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.3625`, primary_mae `0.094435`, avg `0.034688`, median `0.044781`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.4625`, primary_mae `0.018587`, avg `-0.002835`, median `-0.002619`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.023926`, avg `-0.004954`, median `-0.00019`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.3875`, primary_mae `0.040653`, avg `-0.004814`, median `-0.006514`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.35`, primary_mae `0.065461`, avg `0.008938`, median `0.015856`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.3625`, primary_mae `0.094435`, avg `0.034688`, median `0.044781`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.475`, primary_closer `0.6`, primary_mae `0.012464`, avg `-0.00462`, median `-0.002703`
- 5d: sample `40`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.01386`, avg `-0.009131`, median `-0.007934`
- 10d: sample `40`, primary_hit `0.475`, primary_closer `0.525`, primary_mae `0.023977`, avg `-0.004775`, median `-0.008001`
- 20d: sample `40`, primary_hit `0.5`, primary_closer `0.425`, primary_mae `0.054616`, avg `0.003591`, median `0.012243`
- 60d: sample `40`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.094363`, avg `0.023077`, median `0.035204`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.5`, primary_closer `0.325`, primary_mae `0.024709`, avg `-0.00105`, median `0.000429`
- 5d: sample `40`, primary_hit `0.425`, primary_closer `0.3`, primary_mae `0.033993`, avg `-0.000778`, median `0.002134`
- 10d: sample `40`, primary_hit `0.475`, primary_closer `0.25`, primary_mae `0.05733`, avg `-0.004852`, median `0.000188`
- 20d: sample `40`, primary_hit `0.375`, primary_closer `0.275`, primary_mae `0.076306`, avg `0.014286`, median `0.018309`
- 60d: sample `40`, primary_hit `0.225`, primary_closer `0.3`, primary_mae `0.094507`, avg `0.0463`, median `0.050873`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.4625`, primary_mae `0.018587`, avg `-0.002835`, median `-0.002619`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.023926`, avg `-0.004954`, median `-0.00019`
- 10d: sample `80`, primary_hit `0.475`, primary_closer `0.3875`, primary_mae `0.040653`, avg `-0.004814`, median `-0.006514`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.35`, primary_mae `0.065461`, avg `0.008938`, median `0.015856`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.3625`, primary_mae `0.094435`, avg `0.034688`, median `0.044781`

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
