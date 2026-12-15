# Historical Replay Benchmark

Generated at: `2026-12-15T23:51:44.476985+00:00`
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
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.2875`
- primary_mean_absolute_error: `0.026272`
- secondary_mean_absolute_error: `0.018401`
- primary_error_advantage: `-0.007871`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.028465`
- secondary_mean_absolute_error: `0.022838`
- primary_error_advantage: `-0.005627`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.3875`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `-0.225`
- primary_closer_than_secondary_rate: `0.225`
- primary_mean_absolute_error: `0.054699`
- secondary_mean_absolute_error: `0.031772`
- primary_error_advantage: `-0.022927`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.3`
- secondary_hit_rate: `0.7`
- primary_vs_secondary_accuracy_spread: `-0.4`
- primary_closer_than_secondary_rate: `0.25`
- primary_mean_absolute_error: `0.079994`
- secondary_mean_absolute_error: `0.046016`
- primary_error_advantage: `-0.033978`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.075`
- secondary_hit_rate: `0.925`
- primary_vs_secondary_accuracy_spread: `-0.85`
- primary_closer_than_secondary_rate: `0.3125`
- primary_mean_absolute_error: `0.053544`
- secondary_mean_absolute_error: `0.041816`
- primary_error_advantage: `-0.011728`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.018565`, as_primary `0`, as_primary_hit `None`, avg `0.003843`, median `0.005814`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.024383`, as_primary `0`, as_primary_hit `None`, avg `0.008587`, median `0.004756`
- 10d: sample `80`, direction_hit `0.6125`, path_mae `0.033379`, as_primary `0`, as_primary_hit `None`, avg `0.009694`, median `0.008104`
- 20d: sample `80`, direction_hit `0.7`, path_mae `0.046442`, as_primary `0`, as_primary_hit `None`, avg `0.021659`, median `0.02253`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.044166`, as_primary `0`, as_primary_hit `None`, avg `0.078926`, median `0.073009`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.020885`, as_primary `0`, as_primary_hit `None`, avg `0.003843`, median `0.005814`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.029877`, as_primary `0`, as_primary_hit `None`, avg `0.008587`, median `0.004756`
- 10d: sample `80`, direction_hit `0.6125`, path_mae `0.041044`, as_primary `0`, as_primary_hit `None`, avg `0.009694`, median `0.008104`
- 20d: sample `80`, direction_hit `0.7`, path_mae `0.06641`, as_primary `0`, as_primary_hit `None`, avg `0.021659`, median `0.02253`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.050681`, as_primary `0`, as_primary_hit `None`, avg `0.078926`, median `0.073009`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.026272`, as_primary `80`, as_primary_hit `0.575`, avg `0.003843`, median `0.005814`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.028465`, as_primary `80`, as_primary_hit `0.575`, avg `0.008587`, median `0.004756`
- 10d: sample `80`, direction_hit `0.3875`, path_mae `0.054699`, as_primary `80`, as_primary_hit `0.6125`, avg `0.009694`, median `0.008104`
- 20d: sample `80`, direction_hit `0.3`, path_mae `0.079994`, as_primary `80`, as_primary_hit `0.7`, avg `0.021659`, median `0.02253`
- 60d: sample `80`, direction_hit `0.075`, path_mae `0.053544`, as_primary `80`, as_primary_hit `0.925`, avg `0.078926`, median `0.073009`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.018401`, as_primary `0`, as_primary_hit `None`, avg `0.003843`, median `0.005814`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.022838`, as_primary `0`, as_primary_hit `None`, avg `0.008587`, median `0.004756`
- 10d: sample `80`, direction_hit `0.6125`, path_mae `0.031772`, as_primary `0`, as_primary_hit `None`, avg `0.009694`, median `0.008104`
- 20d: sample `80`, direction_hit `0.7`, path_mae `0.046016`, as_primary `0`, as_primary_hit `None`, avg `0.021659`, median `0.02253`
- 60d: sample `80`, direction_hit `0.925`, path_mae `0.041816`, as_primary `0`, as_primary_hit `None`, avg `0.078926`, median `0.073009`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.026272`, avg `0.003843`, median `0.005814`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.028465`, avg `0.008587`, median `0.004756`
- 10d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.054699`, avg `0.009694`, median `0.008104`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.25`, primary_mae `0.079994`, avg `0.021659`, median `0.02253`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3125`, primary_mae `0.053544`, avg `0.078926`, median `0.073009`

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
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.026272`, avg `0.003843`, median `0.005814`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.028465`, avg `0.008587`, median `0.004756`
- 10d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.054699`, avg `0.009694`, median `0.008104`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.25`, primary_mae `0.079994`, avg `0.021659`, median `0.02253`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3125`, primary_mae `0.053544`, avg `0.078926`, median `0.073009`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.026272, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.028465, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.225, 'primary_mean_absolute_error': 0.054699, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.079994, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.075, 'primary_closer_than_secondary_rate': 0.3125, 'primary_mean_absolute_error': 0.053544, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.2875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018401, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026272, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.2875, 'primary_mean_absolute_error': 0.026272, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.022838, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.029877, 'direction_hit_rate': 0.575}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.028465, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': -0.225, 'primary_closer_than_secondary_rate': 0.225, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.031772, 'direction_hit_rate': 0.6125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.054699, 'direction_hit_rate': 0.3875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.225, 'primary_mean_absolute_error': 0.054699, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3, 'secondary_hit_rate': 0.7, 'primary_vs_secondary_accuracy_spread': -0.4, 'primary_closer_than_secondary_rate': 0.25, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046016, 'direction_hit_rate': 0.7}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.079994, 'direction_hit_rate': 0.3}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3, 'primary_closer_than_secondary_rate': 0.25, 'primary_mean_absolute_error': 0.079994, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.075, 'secondary_hit_rate': 0.925, 'primary_vs_secondary_accuracy_spread': -0.85, 'primary_closer_than_secondary_rate': 0.3125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.041816, 'direction_hit_rate': 0.925}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.053544, 'direction_hit_rate': 0.075}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.075, 'primary_closer_than_secondary_rate': 0.3125, 'primary_mean_absolute_error': 0.053544, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.025693`, avg `0.006763`, median `0.013855`
- 5d: sample `8`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.026243`, avg `-0.002016`, median `-0.007923`
- 10d: sample `8`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.068632`, avg `-0.014043`, median `-0.013182`
- 20d: sample `8`, primary_hit `0.375`, primary_closer `0.5`, primary_mae `0.050638`, avg `0.034146`, median `0.0167`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.5`, primary_mae `0.054606`, avg `0.097609`, median `0.081109`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.024611`, avg `0.00553`, median `0.009917`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.3125`, primary_mae `0.034263`, avg `0.009431`, median `0.014582`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.080453`, avg `0.014457`, median `0.033421`
- 20d: sample `16`, primary_hit `0.1875`, primary_closer `0.4375`, primary_mae `0.066599`, avg `0.05346`, median `0.057715`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.4375`, primary_mae `0.062357`, avg `0.099907`, median `0.090678`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.031438`, avg `0.00083`, median `0.010372`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.5`, primary_mae `0.037552`, avg `0.018758`, median `0.012912`
- 10d: sample `16`, primary_hit `0.1875`, primary_closer `0.1875`, primary_mae `0.04912`, avg `0.02316`, median `0.031165`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.375`, primary_mae `0.070897`, avg `-0.004108`, median `-0.013772`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.3125`, primary_mae `0.065284`, avg `0.106904`, median `0.118715`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.026272`, avg `0.003843`, median `0.005814`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.028465`, avg `0.008587`, median `0.004756`
- 10d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.054699`, avg `0.009694`, median `0.008104`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.25`, primary_mae `0.079994`, avg `0.021659`, median `0.02253`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3125`, primary_mae `0.053544`, avg `0.078926`, median `0.073009`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.026272`, avg `0.003843`, median `0.005814`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.028465`, avg `0.008587`, median `0.004756`
- 10d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.054699`, avg `0.009694`, median `0.008104`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.25`, primary_mae `0.079994`, avg `0.021659`, median `0.02253`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3125`, primary_mae `0.053544`, avg `0.078926`, median `0.073009`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_conflicted
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.4333`, primary_closer `0.25`, primary_mae `0.026792`, avg `0.002795`, median `0.004064`
- 5d: sample `60`, primary_hit `0.4333`, primary_closer `0.4167`, primary_mae `0.02627`, avg `0.008327`, median `0.00444`
- 10d: sample `60`, primary_hit `0.4167`, primary_closer `0.2333`, primary_mae `0.046226`, avg `0.007106`, median `0.006118`
- 20d: sample `60`, primary_hit `0.35`, primary_closer `0.1833`, primary_mae `0.083986`, avg `0.010362`, median `0.015554`
- 60d: sample `60`, primary_hit `0.1`, primary_closer `0.2667`, primary_mae `0.050308`, avg `0.07207`, median `0.07289`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.026272`, avg `0.003843`, median `0.005814`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.028465`, avg `0.008587`, median `0.004756`
- 10d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.054699`, avg `0.009694`, median `0.008104`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.25`, primary_mae `0.079994`, avg `0.021659`, median `0.02253`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3125`, primary_mae `0.053544`, avg `0.078926`, median `0.073009`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.425`, primary_closer `0.2875`, primary_mae `0.026272`, avg `0.003843`, median `0.005814`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.028465`, avg `0.008587`, median `0.004756`
- 10d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.054699`, avg `0.009694`, median `0.008104`
- 20d: sample `80`, primary_hit `0.3`, primary_closer `0.25`, primary_mae `0.079994`, avg `0.021659`, median `0.02253`
- 60d: sample `80`, primary_hit `0.075`, primary_closer `0.3125`, primary_mae `0.053544`, avg `0.078926`, median `0.073009`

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
