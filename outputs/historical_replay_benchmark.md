# Historical Replay Benchmark

Generated at: `2026-12-10T15:26:38.226205+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `WEAK`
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
- primary_hit_rate: `0.5875`
- secondary_hit_rate: `0.4125`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.325`
- primary_mean_absolute_error: `0.023028`
- secondary_mean_absolute_error: `0.018999`
- primary_error_advantage: `-0.004029`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.1125`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.02199`
- secondary_mean_absolute_error: `0.019904`
- primary_error_advantage: `-0.002086`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.0875`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.028965`
- secondary_mean_absolute_error: `0.023595`
- primary_error_advantage: `-0.00537`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.2625`
- primary_mean_absolute_error: `0.047451`
- secondary_mean_absolute_error: `0.028949`
- primary_error_advantage: `-0.018502`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.3625`
- secondary_hit_rate: `0.6375`
- primary_vs_secondary_accuracy_spread: `-0.275`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.069717`
- secondary_mean_absolute_error: `0.061851`
- primary_error_advantage: `-0.007866`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.019439`, as_primary `0`, as_primary_hit `None`, avg `-0.000542`, median `-0.005284`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.019887`, as_primary `0`, as_primary_hit `None`, avg `-0.001219`, median `-0.007072`
- 10d: sample `80`, direction_hit `0.5375`, path_mae `0.025353`, as_primary `0`, as_primary_hit `None`, avg `0.0068`, median `0.004534`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.031587`, as_primary `0`, as_primary_hit `None`, avg `0.008243`, median `0.005291`
- 60d: sample `80`, direction_hit `0.6375`, path_mae `0.060705`, as_primary `0`, as_primary_hit `None`, avg `0.037833`, median `0.06206`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.019631`, as_primary `0`, as_primary_hit `None`, avg `-0.000542`, median `-0.005284`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.020164`, as_primary `0`, as_primary_hit `None`, avg `-0.001219`, median `-0.007072`
- 10d: sample `80`, direction_hit `0.5375`, path_mae `0.032145`, as_primary `0`, as_primary_hit `None`, avg `0.0068`, median `0.004534`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.051634`, as_primary `0`, as_primary_hit `None`, avg `0.008243`, median `0.005291`
- 60d: sample `80`, direction_hit `0.6375`, path_mae `0.07049`, as_primary `0`, as_primary_hit `None`, avg `0.037833`, median `0.06206`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.023028`, as_primary `80`, as_primary_hit `0.4125`, avg `-0.000542`, median `-0.005284`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.02199`, as_primary `80`, as_primary_hit `0.4375`, avg `-0.001219`, median `-0.007072`
- 10d: sample `80`, direction_hit `0.45`, path_mae `0.028965`, as_primary `80`, as_primary_hit `0.5375`, avg `0.0068`, median `0.004534`
- 20d: sample `80`, direction_hit `0.4375`, path_mae `0.047451`, as_primary `80`, as_primary_hit `0.5625`, avg `0.008243`, median `0.005291`
- 60d: sample `80`, direction_hit `0.3625`, path_mae `0.069717`, as_primary `80`, as_primary_hit `0.6375`, avg `0.037833`, median `0.06206`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.018999`, as_primary `0`, as_primary_hit `None`, avg `-0.000542`, median `-0.005284`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.019904`, as_primary `0`, as_primary_hit `None`, avg `-0.001219`, median `-0.007072`
- 10d: sample `80`, direction_hit `0.5375`, path_mae `0.023595`, as_primary `0`, as_primary_hit `None`, avg `0.0068`, median `0.004534`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.028949`, as_primary `0`, as_primary_hit `None`, avg `0.008243`, median `0.005291`
- 60d: sample `80`, direction_hit `0.6375`, path_mae `0.061851`, as_primary `0`, as_primary_hit `None`, avg `0.037833`, median `0.06206`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.325`, primary_mae `0.023028`, avg `-0.000542`, median `-0.005284`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.3875`, primary_mae `0.02199`, avg `-0.001219`, median `-0.007072`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.375`, primary_mae `0.028965`, avg `0.0068`, median `0.004534`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.2625`, primary_mae `0.047451`, avg `0.008243`, median `0.005291`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.4125`, primary_mae `0.069717`, avg `0.037833`, median `0.06206`

## Predictor Performance

### bounce_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### downside_continuation_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5167`, primary_closer `0.3333`, primary_mae `0.024805`, avg `0.001991`, median `-0.001284`
- 5d: sample `60`, primary_hit `0.4667`, primary_closer `0.4333`, primary_mae `0.024606`, avg `0.002254`, median `0.000754`
- 10d: sample `60`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.030607`, avg `0.009365`, median `0.005786`
- 20d: sample `60`, primary_hit `0.4833`, primary_closer `0.2667`, primary_mae `0.053649`, avg `0.007238`, median `0.000902`
- 60d: sample `60`, primary_hit `0.4167`, primary_closer `0.4333`, primary_mae `0.075463`, avg `0.036125`, median `0.061167`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.8`, primary_closer `0.3`, primary_mae `0.017697`, avg `-0.00814`, median `-0.00943`
- 5d: sample `20`, primary_hit `0.8`, primary_closer `0.25`, primary_mae `0.014139`, avg `-0.011638`, median `-0.016265`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.3`, primary_mae `0.02404`, avg `-0.000894`, median `9.9e-05`
- 20d: sample `20`, primary_hit `0.3`, primary_closer `0.25`, primary_mae `0.028858`, avg `0.011259`, median `0.011961`
- 60d: sample `20`, primary_hit `0.2`, primary_closer `0.35`, primary_mae `0.052481`, avg `0.042957`, median `0.06206`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.017697, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.014139, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.02404, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.3, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.028858, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.2, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.052481, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.325, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018999, 'direction_hit_rate': 0.4125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023028, 'direction_hit_rate': 0.5875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.017697, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.1125, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019887, 'direction_hit_rate': 0.4375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02199, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.8, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.014139, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.0875, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023595, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.032145, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.02404, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.2625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028949, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.051634, 'direction_hit_rate': 0.5625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.3, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.028858, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_vs_secondary_accuracy_spread': -0.275, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.060705, 'direction_hit_rate': 0.6375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.07049, 'direction_hit_rate': 0.6375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 20, 'primary_hit_rate': 0.2, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.052481, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.875`, primary_closer `0.375`, primary_mae `0.012151`, avg `-0.01159`, median `-0.01127`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.25`, primary_mae `0.012614`, avg `-0.010996`, median `-0.013984`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.030213`, avg `-0.001297`, median `-0.0075`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.029915`, avg `0.011033`, median `0.011902`
- 60d: sample `8`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.052643`, avg `0.035204`, median `0.060854`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.875`, primary_closer `0.3125`, primary_mae `0.01543`, avg `-0.01093`, median `-0.011211`
- 5d: sample `16`, primary_hit `0.8125`, primary_closer `0.1875`, primary_mae `0.014986`, avg `-0.012952`, median `-0.017414`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.023541`, avg `0.001596`, median `0.001337`
- 20d: sample `16`, primary_hit `0.3125`, primary_closer `0.25`, primary_mae `0.026765`, avg `0.008686`, median `0.0102`
- 60d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.053292`, avg `0.037869`, median `0.06206`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.030565`, avg `0.009145`, median `0.017715`
- 5d: sample `16`, primary_hit `0.25`, primary_closer `0.5625`, primary_mae `0.028248`, avg `0.01928`, median `0.018135`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.6875`, primary_mae `0.025548`, avg `0.024705`, median `0.021179`
- 20d: sample `16`, primary_hit `0.6875`, primary_closer `0.3125`, primary_mae `0.062685`, avg `-0.013603`, median `-0.020035`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.080736`, avg `0.011245`, median `-0.004898`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.325`, primary_mae `0.023028`, avg `-0.000542`, median `-0.005284`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.3875`, primary_mae `0.02199`, avg `-0.001219`, median `-0.007072`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.375`, primary_mae `0.028965`, avg `0.0068`, median `0.004534`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.2625`, primary_mae `0.047451`, avg `0.008243`, median `0.005291`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.4125`, primary_mae `0.069717`, avg `0.037833`, median `0.06206`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.325`, primary_mae `0.023028`, avg `-0.000542`, median `-0.005284`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.3875`, primary_mae `0.02199`, avg `-0.001219`, median `-0.007072`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.375`, primary_mae `0.028965`, avg `0.0068`, median `0.004534`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.2625`, primary_mae `0.047451`, avg `0.008243`, median `0.005291`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.4125`, primary_mae `0.069717`, avg `0.037833`, median `0.06206`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.8`, primary_closer `0.3`, primary_mae `0.017697`, avg `-0.00814`, median `-0.00943`
- 5d: sample `20`, primary_hit `0.8`, primary_closer `0.25`, primary_mae `0.014139`, avg `-0.011638`, median `-0.016265`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.3`, primary_mae `0.02404`, avg `-0.000894`, median `9.9e-05`
- 20d: sample `20`, primary_hit `0.3`, primary_closer `0.25`, primary_mae `0.028858`, avg `0.011259`, median `0.011961`
- 60d: sample `20`, primary_hit `0.2`, primary_closer `0.35`, primary_mae `0.052481`, avg `0.042957`, median `0.06206`

### breadth_conflicted
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.5167`, primary_closer `0.3333`, primary_mae `0.024805`, avg `0.001991`, median `-0.001284`
- 5d: sample `60`, primary_hit `0.4667`, primary_closer `0.4333`, primary_mae `0.024606`, avg `0.002254`, median `0.000754`
- 10d: sample `60`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.030607`, avg `0.009365`, median `0.005786`
- 20d: sample `60`, primary_hit `0.4833`, primary_closer `0.2667`, primary_mae `0.053649`, avg `0.007238`, median `0.000902`
- 60d: sample `60`, primary_hit `0.4167`, primary_closer `0.4333`, primary_mae `0.075463`, avg `0.036125`, median `0.061167`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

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
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5875`, primary_closer `0.325`, primary_mae `0.023028`, avg `-0.000542`, median `-0.005284`
- 5d: sample `80`, primary_hit `0.55`, primary_closer `0.3875`, primary_mae `0.02199`, avg `-0.001219`, median `-0.007072`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.375`, primary_mae `0.028965`, avg `0.0068`, median `0.004534`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.2625`, primary_mae `0.047451`, avg `0.008243`, median `0.005291`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.4125`, primary_mae `0.069717`, avg `0.037833`, median `0.06206`

- data_enhancement_question: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
## Guardrails

- Historical replay is research evaluation only and cannot replace daily forward validation.
- Historical replay results must not be described as confirmed alpha.
- Forecast Accuracy Ledger remains immutable; this benchmark does not rewrite forecast_records.csv.
- No buy/sell, entry/exit, PnL, paper trading, or execution recommendation is produced.
- Alpha v1 threshold remains frozen at 0.32534311.
