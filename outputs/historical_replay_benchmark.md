# Historical Replay Benchmark

Generated at: `2026-12-11T11:51:38.492991+00:00`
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
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.2875`
- primary_mean_absolute_error: `0.031572`
- secondary_mean_absolute_error: `0.022046`
- primary_error_advantage: `-0.009526`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.3375`
- secondary_hit_rate: `0.6625`
- primary_vs_secondary_accuracy_spread: `-0.325`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.028061`
- secondary_mean_absolute_error: `0.023718`
- primary_error_advantage: `-0.004343`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.35`
- secondary_hit_rate: `0.65`
- primary_vs_secondary_accuracy_spread: `-0.3`
- primary_closer_than_secondary_rate: `0.2875`
- primary_mean_absolute_error: `0.049112`
- secondary_mean_absolute_error: `0.033174`
- primary_error_advantage: `-0.015938`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.2`
- primary_mean_absolute_error: `0.107668`
- secondary_mean_absolute_error: `0.052677`
- primary_error_advantage: `-0.054991`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.3375`
- secondary_hit_rate: `0.6625`
- primary_vs_secondary_accuracy_spread: `-0.325`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.094262`
- secondary_mean_absolute_error: `0.071133`
- primary_error_advantage: `-0.023129`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5625`, path_mae `0.021753`, as_primary `0`, as_primary_hit `None`, avg `0.003697`, median `0.007322`
- 5d: sample `80`, direction_hit `0.6625`, path_mae `0.024479`, as_primary `0`, as_primary_hit `None`, avg `0.01029`, median `0.007069`
- 10d: sample `80`, direction_hit `0.65`, path_mae `0.034087`, as_primary `0`, as_primary_hit `None`, avg `0.011472`, median `0.013807`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.054312`, as_primary `0`, as_primary_hit `None`, avg `0.003273`, median `0.006209`
- 60d: sample `80`, direction_hit `0.6625`, path_mae `0.070448`, as_primary `0`, as_primary_hit `None`, avg `0.036349`, median `0.055039`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5625`, path_mae `0.023543`, as_primary `0`, as_primary_hit `None`, avg `0.003697`, median `0.007322`
- 5d: sample `80`, direction_hit `0.6625`, path_mae `0.029279`, as_primary `0`, as_primary_hit `None`, avg `0.01029`, median `0.007069`
- 10d: sample `80`, direction_hit `0.65`, path_mae `0.041231`, as_primary `0`, as_primary_hit `None`, avg `0.011472`, median `0.013807`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.080729`, as_primary `0`, as_primary_hit `None`, avg `0.003273`, median `0.006209`
- 60d: sample `80`, direction_hit `0.6625`, path_mae `0.085325`, as_primary `0`, as_primary_hit `None`, avg `0.036349`, median `0.055039`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4375`, path_mae `0.031572`, as_primary `80`, as_primary_hit `0.5625`, avg `0.003697`, median `0.007322`
- 5d: sample `80`, direction_hit `0.3375`, path_mae `0.028061`, as_primary `80`, as_primary_hit `0.6625`, avg `0.01029`, median `0.007069`
- 10d: sample `80`, direction_hit `0.35`, path_mae `0.049112`, as_primary `80`, as_primary_hit `0.65`, avg `0.011472`, median `0.013807`
- 20d: sample `80`, direction_hit `0.4375`, path_mae `0.107668`, as_primary `80`, as_primary_hit `0.5625`, avg `0.003273`, median `0.006209`
- 60d: sample `80`, direction_hit `0.3375`, path_mae `0.094262`, as_primary `80`, as_primary_hit `0.6625`, avg `0.036349`, median `0.055039`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5625`, path_mae `0.022046`, as_primary `0`, as_primary_hit `None`, avg `0.003697`, median `0.007322`
- 5d: sample `80`, direction_hit `0.6625`, path_mae `0.023718`, as_primary `0`, as_primary_hit `None`, avg `0.01029`, median `0.007069`
- 10d: sample `80`, direction_hit `0.65`, path_mae `0.033174`, as_primary `0`, as_primary_hit `None`, avg `0.011472`, median `0.013807`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.052677`, as_primary `0`, as_primary_hit `None`, avg `0.003273`, median `0.006209`
- 60d: sample `80`, direction_hit `0.6625`, path_mae `0.071133`, as_primary `0`, as_primary_hit `None`, avg `0.036349`, median `0.055039`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.2875`, primary_mae `0.031572`, avg `0.003697`, median `0.007322`
- 5d: sample `80`, primary_hit `0.3375`, primary_closer `0.375`, primary_mae `0.028061`, avg `0.01029`, median `0.007069`
- 10d: sample `80`, primary_hit `0.35`, primary_closer `0.2875`, primary_mae `0.049112`, avg `0.011472`, median `0.013807`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.2`, primary_mae `0.107668`, avg `0.003273`, median `0.006209`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.35`, primary_mae `0.094262`, avg `0.036349`, median `0.055039`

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
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.2875`, primary_mae `0.031572`, avg `0.003697`, median `0.007322`
- 5d: sample `80`, primary_hit `0.3375`, primary_closer `0.375`, primary_mae `0.028061`, avg `0.01029`, median `0.007069`
- 10d: sample `80`, primary_hit `0.35`, primary_closer `0.2875`, primary_mae `0.049112`, avg `0.011472`, median `0.013807`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.2`, primary_mae `0.107668`, avg `0.003273`, median `0.006209`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.35`, primary_mae `0.094262`, avg `0.036349`, median `0.055039`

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

- 3d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.031572, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3375, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.028061, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.049112, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.2, 'primary_mean_absolute_error': 0.107668, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3375, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.094262, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.2875, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021753, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.031572, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.031572, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3375, 'secondary_hit_rate': 0.6625, 'primary_vs_secondary_accuracy_spread': -0.325, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023718, 'direction_hit_rate': 0.6625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029279, 'direction_hit_rate': 0.6625}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3375, 'primary_closer_than_secondary_rate': 0.375, 'primary_mean_absolute_error': 0.028061, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.35, 'secondary_hit_rate': 0.65, 'primary_vs_secondary_accuracy_spread': -0.3, 'primary_closer_than_secondary_rate': 0.2875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.033174, 'direction_hit_rate': 0.65}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.049112, 'direction_hit_rate': 0.35}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.35, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.049112, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.2, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.052677, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.107668, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.2, 'primary_mean_absolute_error': 0.107668, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3375, 'secondary_hit_rate': 0.6625, 'primary_vs_secondary_accuracy_spread': -0.325, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.070448, 'direction_hit_rate': 0.6625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.094262, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'downside_continuation_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3375, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.094262, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.0`, primary_mae `0.029929`, avg `0.00526`, median `0.001912`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.027066`, avg `0.007013`, median `0.007144`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.0`, primary_mae `0.069887`, avg `0.012529`, median `0.0076`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.0`, primary_mae `0.111034`, avg `0.008714`, median `0.005913`
- 60d: sample `8`, primary_hit `0.125`, primary_closer `0.5`, primary_mae `0.039841`, avg `0.038279`, median `0.034661`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.1875`, primary_mae `0.028574`, avg `-0.000465`, median `0.001912`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.026101`, avg `0.004523`, median `0.004301`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.1875`, primary_mae `0.066117`, avg `-0.001953`, median `0.011794`
- 20d: sample `16`, primary_hit `0.375`, primary_closer `0.125`, primary_mae `0.124674`, avg `-0.008377`, median `0.013663`
- 60d: sample `16`, primary_hit `0.3125`, primary_closer `0.5`, primary_mae `0.053447`, avg `0.021851`, median `0.02673`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.625`, primary_closer `0.25`, primary_mae `0.020879`, avg `-0.004014`, median `-0.003389`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.014703`, avg `-0.00151`, median `-0.002788`
- 10d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.038214`, avg `-0.004411`, median `-0.001702`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.1875`, primary_mae `0.073662`, avg `-0.01099`, median `-0.006287`
- 60d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.057059`, avg `0.032202`, median `0.061072`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.2875`, primary_mae `0.031572`, avg `0.003697`, median `0.007322`
- 5d: sample `80`, primary_hit `0.3375`, primary_closer `0.375`, primary_mae `0.028061`, avg `0.01029`, median `0.007069`
- 10d: sample `80`, primary_hit `0.35`, primary_closer `0.2875`, primary_mae `0.049112`, avg `0.011472`, median `0.013807`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.2`, primary_mae `0.107668`, avg `0.003273`, median `0.006209`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.35`, primary_mae `0.094262`, avg `0.036349`, median `0.055039`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.2875`, primary_mae `0.031572`, avg `0.003697`, median `0.007322`
- 5d: sample `80`, primary_hit `0.3375`, primary_closer `0.375`, primary_mae `0.028061`, avg `0.01029`, median `0.007069`
- 10d: sample `80`, primary_hit `0.35`, primary_closer `0.2875`, primary_mae `0.049112`, avg `0.011472`, median `0.013807`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.2`, primary_mae `0.107668`, avg `0.003273`, median `0.006209`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.35`, primary_mae `0.094262`, avg `0.036349`, median `0.055039`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.2`, primary_mae `0.030143`, avg `0.001979`, median `0.004991`
- 5d: sample `20`, primary_hit `0.35`, primary_closer `0.35`, primary_mae `0.026551`, avg `0.005935`, median `0.00449`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.2`, primary_mae `0.066426`, avg `0.000498`, median `0.011794`
- 20d: sample `20`, primary_hit `0.35`, primary_closer `0.1`, primary_mae `0.126581`, avg `-0.000324`, median `0.020055`
- 60d: sample `20`, primary_hit `0.35`, primary_closer `0.5`, primary_mae `0.055892`, avg `0.0222`, median `0.02673`

### breadth_conflicted
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.4333`, primary_closer `0.3167`, primary_mae `0.032048`, avg `0.00427`, median `0.008272`
- 5d: sample `60`, primary_hit `0.3333`, primary_closer `0.3833`, primary_mae `0.028565`, avg `0.011741`, median `0.009833`
- 10d: sample `60`, primary_hit `0.3167`, primary_closer `0.3167`, primary_mae `0.043341`, avg `0.01513`, median `0.013807`
- 20d: sample `60`, primary_hit `0.4667`, primary_closer `0.2333`, primary_mae `0.101364`, avg `0.004472`, median `0.001286`
- 60d: sample `60`, primary_hit `0.3333`, primary_closer `0.3`, primary_mae `0.107052`, avg `0.041065`, median `0.057676`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.2875`, primary_mae `0.031572`, avg `0.003697`, median `0.007322`
- 5d: sample `80`, primary_hit `0.3375`, primary_closer `0.375`, primary_mae `0.028061`, avg `0.01029`, median `0.007069`
- 10d: sample `80`, primary_hit `0.35`, primary_closer `0.2875`, primary_mae `0.049112`, avg `0.011472`, median `0.013807`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.2`, primary_mae `0.107668`, avg `0.003273`, median `0.006209`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.35`, primary_mae `0.094262`, avg `0.036349`, median `0.055039`

### flow_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4375`, primary_closer `0.2875`, primary_mae `0.031572`, avg `0.003697`, median `0.007322`
- 5d: sample `80`, primary_hit `0.3375`, primary_closer `0.375`, primary_mae `0.028061`, avg `0.01029`, median `0.007069`
- 10d: sample `80`, primary_hit `0.35`, primary_closer `0.2875`, primary_mae `0.049112`, avg `0.011472`, median `0.013807`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.2`, primary_mae `0.107668`, avg `0.003273`, median `0.006209`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.35`, primary_mae `0.094262`, avg `0.036349`, median `0.055039`

- data_enhancement_question: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
## Guardrails

- Historical replay is research evaluation only and cannot replace daily forward validation.
- Historical replay results must not be described as confirmed alpha.
- Forecast Accuracy Ledger remains immutable; this benchmark does not rewrite forecast_records.csv.
- No buy/sell, entry/exit, PnL, paper trading, or execution recommendation is produced.
- Alpha v1 threshold remains frozen at 0.32534311.
