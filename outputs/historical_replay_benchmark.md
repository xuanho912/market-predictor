# Historical Replay Benchmark

Generated at: `2026-12-10T18:58:10.703387+00:00`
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
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.2875`
- primary_mean_absolute_error: `0.031743`
- secondary_mean_absolute_error: `0.022452`
- primary_error_advantage: `-0.009291`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.325`
- secondary_hit_rate: `0.675`
- primary_vs_secondary_accuracy_spread: `-0.35`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.026853`
- secondary_mean_absolute_error: `0.02304`
- primary_error_advantage: `-0.003813`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.3625`
- secondary_hit_rate: `0.6375`
- primary_vs_secondary_accuracy_spread: `-0.275`
- primary_closer_than_secondary_rate: `0.2875`
- primary_mean_absolute_error: `0.048436`
- secondary_mean_absolute_error: `0.032442`
- primary_error_advantage: `-0.015994`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.1875`
- primary_mean_absolute_error: `0.107447`
- secondary_mean_absolute_error: `0.052219`
- primary_error_advantage: `-0.055228`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.35`
- secondary_hit_rate: `0.65`
- primary_vs_secondary_accuracy_spread: `-0.3`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.092105`
- secondary_mean_absolute_error: `0.06986`
- primary_error_advantage: `-0.022245`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.021864`, as_primary `0`, as_primary_hit `None`, avg `0.004753`, median `0.008685`
- 5d: sample `80`, direction_hit `0.675`, path_mae `0.023673`, as_primary `0`, as_primary_hit `None`, avg `0.010815`, median `0.005446`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.033513`, as_primary `0`, as_primary_hit `None`, avg `0.010586`, median `0.011848`
- 20d: sample `80`, direction_hit `0.575`, path_mae `0.053115`, as_primary `0`, as_primary_hit `None`, avg `0.004609`, median `0.007616`
- 60d: sample `80`, direction_hit `0.65`, path_mae `0.068943`, as_primary `0`, as_primary_hit `None`, avg `0.032948`, median `0.053388`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.024528`, as_primary `0`, as_primary_hit `None`, avg `0.004753`, median `0.008685`
- 5d: sample `80`, direction_hit `0.675`, path_mae `0.028339`, as_primary `0`, as_primary_hit `None`, avg `0.010815`, median `0.005446`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.039955`, as_primary `0`, as_primary_hit `None`, avg `0.010586`, median `0.011848`
- 20d: sample `80`, direction_hit `0.575`, path_mae `0.077755`, as_primary `0`, as_primary_hit `None`, avg `0.004609`, median `0.007616`
- 60d: sample `80`, direction_hit `0.65`, path_mae `0.081442`, as_primary `0`, as_primary_hit `None`, avg `0.032948`, median `0.053388`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.031743`, as_primary `80`, as_primary_hit `0.575`, avg `0.004753`, median `0.008685`
- 5d: sample `80`, direction_hit `0.325`, path_mae `0.026853`, as_primary `80`, as_primary_hit `0.675`, avg `0.010815`, median `0.005446`
- 10d: sample `80`, direction_hit `0.3625`, path_mae `0.048436`, as_primary `80`, as_primary_hit `0.6375`, avg `0.010586`, median `0.011848`
- 20d: sample `80`, direction_hit `0.425`, path_mae `0.107447`, as_primary `80`, as_primary_hit `0.575`, avg `0.004609`, median `0.007616`
- 60d: sample `80`, direction_hit `0.35`, path_mae `0.092105`, as_primary `80`, as_primary_hit `0.65`, avg `0.032948`, median `0.053388`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.022452`, as_primary `0`, as_primary_hit `None`, avg `0.004753`, median `0.008685`
- 5d: sample `80`, direction_hit `0.675`, path_mae `0.02304`, as_primary `0`, as_primary_hit `None`, avg `0.010815`, median `0.005446`
- 10d: sample `80`, direction_hit `0.6375`, path_mae `0.032442`, as_primary `0`, as_primary_hit `None`, avg `0.010586`, median `0.011848`
- 20d: sample `80`, direction_hit `0.575`, path_mae `0.052219`, as_primary `0`, as_primary_hit `None`, avg `0.004609`, median `0.007616`
- 60d: sample `80`, direction_hit `0.65`, path_mae `0.06986`, as_primary `0`, as_primary_hit `None`, avg `0.032948`, median `0.053388`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.031743`, avg `0.004753`, median `0.008685`
- 5d: sample `80`, primary_hit `0.325`, primary_closer `0.3875`, primary_mae `0.026853`, avg `0.010815`, median `0.005446`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.2875`, primary_mae `0.048436`, avg `0.010586`, median `0.011848`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.1875`, primary_mae `0.107447`, avg `0.004609`, median `0.007616`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.092105`, avg `0.032948`, median `0.053388`

## Predictor Performance

### bounce_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### downside_continuation_predictor
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.031743`, avg `0.004753`, median `0.008685`
- 5d: sample `80`, primary_hit `0.325`, primary_closer `0.3875`, primary_mae `0.026853`, avg `0.010815`, median `0.005446`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.2875`, primary_mae `0.048436`, avg `0.010586`, median `0.011848`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.1875`, primary_mae `0.107447`, avg `0.004609`, median `0.007616`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.092105`, avg `0.032948`, median `0.053388`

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

- 3d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.031743, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.325, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.026853, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3625, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.048436, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.1875, 'primary_mean_absolute_error': 0.107447, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.092105, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.2875, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021864, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.031743, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.031743, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.325, 'secondary_hit_rate': 0.675, 'primary_vs_secondary_accuracy_spread': -0.35, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02304, 'direction_hit_rate': 0.675}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028339, 'direction_hit_rate': 0.675}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.325, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.026853, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_vs_secondary_accuracy_spread': -0.275, 'primary_closer_than_secondary_rate': 0.2875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.032442, 'direction_hit_rate': 0.6375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048436, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3625, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.048436, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.1875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.052219, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.107447, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.1875, 'primary_mean_absolute_error': 0.107447, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.65, 'primary_vs_secondary_accuracy_spread': -0.3, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.068943, 'direction_hit_rate': 0.65}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.092105, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.092105, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.25`, primary_mae `0.021144`, avg `-0.003411`, median `-0.003756`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.017526`, avg `0.003672`, median `0.001059`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.049375`, avg `-0.002164`, median `0.010379`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.125`, primary_mae `0.086432`, avg `-0.015803`, median `-0.014372`
- 60d: sample `8`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.056849`, avg `0.052517`, median `0.070257`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.25`, primary_mae `0.024814`, avg `-7.9e-05`, median `-0.001383`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.018497`, avg `0.004652`, median `0.001655`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.043694`, avg `0.001069`, median `0.007423`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.125`, primary_mae `0.078162`, avg `-0.00649`, median `-0.0039`
- 60d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.055136`, avg `0.030279`, median `0.053388`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.25`, primary_mae `0.024814`, avg `-7.9e-05`, median `-0.001383`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.018497`, avg `0.004652`, median `0.001655`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.043694`, avg `0.001069`, median `0.007423`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.125`, primary_mae `0.078162`, avg `-0.00649`, median `-0.0039`
- 60d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.055136`, avg `0.030279`, median `0.053388`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.031743`, avg `0.004753`, median `0.008685`
- 5d: sample `80`, primary_hit `0.325`, primary_closer `0.3875`, primary_mae `0.026853`, avg `0.010815`, median `0.005446`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.2875`, primary_mae `0.048436`, avg `0.010586`, median `0.011848`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.1875`, primary_mae `0.107447`, avg `0.004609`, median `0.007616`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.092105`, avg `0.032948`, median `0.053388`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.031743`, avg `0.004753`, median `0.008685`
- 5d: sample `80`, primary_hit `0.325`, primary_closer `0.3875`, primary_mae `0.026853`, avg `0.010815`, median `0.005446`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.2875`, primary_mae `0.048436`, avg `0.010586`, median `0.011848`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.1875`, primary_mae `0.107447`, avg `0.004609`, median `0.007616`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.092105`, avg `0.032948`, median `0.053388`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.2`, primary_mae `0.03113`, avg `0.002966`, median `0.0056`
- 5d: sample `20`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.026343`, avg `0.005728`, median `0.00449`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.2`, primary_mae `0.065044`, avg `-0.000883`, median `0.009392`
- 20d: sample `20`, primary_hit `0.35`, primary_closer `0.1`, primary_mae `0.125985`, avg `-0.00092`, median `0.020055`
- 60d: sample `20`, primary_hit `0.35`, primary_closer `0.5`, primary_mae `0.053196`, avg `0.019504`, median `0.02673`

### breadth_conflicted
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.4167`, primary_closer `0.3167`, primary_mae `0.031947`, avg `0.005349`, median `0.009804`
- 5d: sample `60`, primary_hit `0.3167`, primary_closer `0.4`, primary_mae `0.027023`, avg `0.012511`, median `0.007469`
- 10d: sample `60`, primary_hit `0.3333`, primary_closer `0.3167`, primary_mae `0.0429`, avg `0.014409`, median `0.012532`
- 20d: sample `60`, primary_hit `0.45`, primary_closer `0.2167`, primary_mae `0.101268`, avg `0.006452`, median `0.003573`
- 60d: sample `60`, primary_hit `0.35`, primary_closer `0.3`, primary_mae `0.105074`, avg `0.037429`, median `0.055039`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.031743`, avg `0.004753`, median `0.008685`
- 5d: sample `80`, primary_hit `0.325`, primary_closer `0.3875`, primary_mae `0.026853`, avg `0.010815`, median `0.005446`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.2875`, primary_mae `0.048436`, avg `0.010586`, median `0.011848`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.1875`, primary_mae `0.107447`, avg `0.004609`, median `0.007616`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.092105`, avg `0.032948`, median `0.053388`

### flow_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.031743`, avg `0.004753`, median `0.008685`
- 5d: sample `80`, primary_hit `0.325`, primary_closer `0.3875`, primary_mae `0.026853`, avg `0.010815`, median `0.005446`
- 10d: sample `80`, primary_hit `0.3625`, primary_closer `0.2875`, primary_mae `0.048436`, avg `0.010586`, median `0.011848`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.1875`, primary_mae `0.107447`, avg `0.004609`, median `0.007616`
- 60d: sample `80`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.092105`, avg `0.032948`, median `0.053388`

- data_enhancement_question: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
## Guardrails

- Historical replay is research evaluation only and cannot replace daily forward validation.
- Historical replay results must not be described as confirmed alpha.
- Forecast Accuracy Ledger remains immutable; this benchmark does not rewrite forecast_records.csv.
- No buy/sell, entry/exit, PnL, paper trading, or execution recommendation is produced.
- Alpha v1 threshold remains frozen at 0.32534311.
