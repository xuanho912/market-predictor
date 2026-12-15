# Historical Replay Benchmark

Generated at: `2026-12-15T16:19:34.043342+00:00`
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
- primary_hit_rate: `0.4`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `-0.2`
- primary_closer_than_secondary_rate: `0.3`
- primary_mean_absolute_error: `0.025451`
- secondary_mean_absolute_error: `0.017928`
- primary_error_advantage: `-0.007523`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.02923`
- secondary_mean_absolute_error: `0.023517`
- primary_error_advantage: `-0.005713`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `-0.2`
- primary_closer_than_secondary_rate: `0.225`
- primary_mean_absolute_error: `0.051991`
- secondary_mean_absolute_error: `0.030517`
- primary_error_advantage: `-0.021474`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.325`
- secondary_hit_rate: `0.675`
- primary_vs_secondary_accuracy_spread: `-0.35`
- primary_closer_than_secondary_rate: `0.2625`
- primary_mean_absolute_error: `0.076228`
- secondary_mean_absolute_error: `0.044479`
- primary_error_advantage: `-0.031749`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.1125`
- secondary_hit_rate: `0.8875`
- primary_vs_secondary_accuracy_spread: `-0.775`
- primary_closer_than_secondary_rate: `0.3`
- primary_mean_absolute_error: `0.057858`
- secondary_mean_absolute_error: `0.046579`
- primary_error_advantage: `-0.011279`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6`, path_mae `0.018894`, as_primary `0`, as_primary_hit `None`, avg `0.003639`, median `0.0059`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.025982`, as_primary `0`, as_primary_hit `None`, avg `0.006902`, median `0.004391`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.032383`, as_primary `0`, as_primary_hit `None`, avg `0.008254`, median `0.006532`
- 20d: sample `80`, direction_hit `0.675`, path_mae `0.046845`, as_primary `0`, as_primary_hit `None`, avg `0.018242`, median `0.016362`
- 60d: sample `80`, direction_hit `0.8875`, path_mae `0.047585`, as_primary `0`, as_primary_hit `None`, avg `0.069868`, median `0.06847`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6`, path_mae `0.021342`, as_primary `0`, as_primary_hit `None`, avg `0.003639`, median `0.0059`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.030971`, as_primary `0`, as_primary_hit `None`, avg `0.006902`, median `0.004391`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.039894`, as_primary `0`, as_primary_hit `None`, avg `0.008254`, median `0.006532`
- 20d: sample `80`, direction_hit `0.675`, path_mae `0.068585`, as_primary `0`, as_primary_hit `None`, avg `0.018242`, median `0.016362`
- 60d: sample `80`, direction_hit `0.8875`, path_mae `0.055481`, as_primary `0`, as_primary_hit `None`, avg `0.069868`, median `0.06847`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4`, path_mae `0.025451`, as_primary `80`, as_primary_hit `0.6`, avg `0.003639`, median `0.0059`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.02923`, as_primary `80`, as_primary_hit `0.55`, avg `0.006902`, median `0.004391`
- 10d: sample `80`, direction_hit `0.4`, path_mae `0.051991`, as_primary `80`, as_primary_hit `0.6`, avg `0.008254`, median `0.006532`
- 20d: sample `80`, direction_hit `0.325`, path_mae `0.076228`, as_primary `80`, as_primary_hit `0.675`, avg `0.018242`, median `0.016362`
- 60d: sample `80`, direction_hit `0.1125`, path_mae `0.057858`, as_primary `80`, as_primary_hit `0.8875`, avg `0.069868`, median `0.06847`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.6`, path_mae `0.017928`, as_primary `0`, as_primary_hit `None`, avg `0.003639`, median `0.0059`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.023517`, as_primary `0`, as_primary_hit `None`, avg `0.006902`, median `0.004391`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.030517`, as_primary `0`, as_primary_hit `None`, avg `0.008254`, median `0.006532`
- 20d: sample `80`, direction_hit `0.675`, path_mae `0.044479`, as_primary `0`, as_primary_hit `None`, avg `0.018242`, median `0.016362`
- 60d: sample `80`, direction_hit `0.8875`, path_mae `0.046579`, as_primary `0`, as_primary_hit `None`, avg `0.069868`, median `0.06847`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.025451`, avg `0.003639`, median `0.0059`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.3625`, primary_mae `0.02923`, avg `0.006902`, median `0.004391`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.225`, primary_mae `0.051991`, avg `0.008254`, median `0.006532`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.2625`, primary_mae `0.076228`, avg `0.018242`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1125`, primary_closer `0.3`, primary_mae `0.057858`, avg `0.069868`, median `0.06847`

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
- 3d: sample `80`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.025451`, avg `0.003639`, median `0.0059`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.3625`, primary_mae `0.02923`, avg `0.006902`, median `0.004391`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.225`, primary_mae `0.051991`, avg `0.008254`, median `0.006532`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.2625`, primary_mae `0.076228`, avg `0.018242`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1125`, primary_closer `0.3`, primary_mae `0.057858`, avg `0.069868`, median `0.06847`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.025451, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.02923, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.225, 'primary_mean_absolute_error': 0.051991, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.325, 'primary_closer_than_secondary_rate': 0.2625, 'primary_mean_absolute_error': 0.076228, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.1125, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.057858, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': -0.2, 'primary_closer_than_secondary_rate': 0.3, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017928, 'direction_hit_rate': 0.6}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025451, 'direction_hit_rate': 0.4}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.025451, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023517, 'direction_hit_rate': 0.55}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030971, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.3625, 'primary_mean_absolute_error': 0.02923, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': -0.2, 'primary_closer_than_secondary_rate': 0.225, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030517, 'direction_hit_rate': 0.6}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.051991, 'direction_hit_rate': 0.4}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.225, 'primary_mean_absolute_error': 0.051991, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.325, 'secondary_hit_rate': 0.675, 'primary_vs_secondary_accuracy_spread': -0.35, 'primary_closer_than_secondary_rate': 0.2625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.044479, 'direction_hit_rate': 0.675}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.076228, 'direction_hit_rate': 0.325}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.325, 'primary_closer_than_secondary_rate': 0.2625, 'primary_mean_absolute_error': 0.076228, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.1125, 'secondary_hit_rate': 0.8875, 'primary_vs_secondary_accuracy_spread': -0.775, 'primary_closer_than_secondary_rate': 0.3, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046579, 'direction_hit_rate': 0.8875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.057858, 'direction_hit_rate': 0.1125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.1125, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.057858, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.025482`, avg `0.000372`, median `0.013855`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.027058`, avg `0.005729`, median `-0.00091`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.060578`, avg `0.015018`, median `0.002391`
- 20d: sample `8`, primary_hit `0.125`, primary_closer `0.5`, primary_mae `0.055368`, avg `0.038824`, median `0.023854`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.375`, primary_mae `0.061614`, avg `0.093992`, median `0.081109`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.017597`, avg `-0.000453`, median `0.003639`
- 5d: sample `16`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.02992`, avg `0.003337`, median `-4.8e-05`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.070054`, avg `0.006876`, median `0.011784`
- 20d: sample `16`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.052113`, avg `0.037394`, median `0.016362`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.4375`, primary_mae `0.059525`, avg `0.088807`, median `0.066094`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.3125`, primary_closer `0.3125`, primary_mae `0.035171`, avg `0.004707`, median `0.017403`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.5`, primary_mae `0.039488`, avg `0.019694`, median `0.010244`
- 10d: sample `16`, primary_hit `0.1875`, primary_closer `0.25`, primary_mae `0.041804`, avg `0.022833`, median `0.031165`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.4375`, primary_mae `0.066541`, avg `-0.000312`, median `-0.013772`
- 60d: sample `16`, primary_hit `0.0625`, primary_closer `0.375`, primary_mae `0.054326`, avg `0.092515`, median `0.100553`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.025451`, avg `0.003639`, median `0.0059`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.3625`, primary_mae `0.02923`, avg `0.006902`, median `0.004391`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.225`, primary_mae `0.051991`, avg `0.008254`, median `0.006532`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.2625`, primary_mae `0.076228`, avg `0.018242`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1125`, primary_closer `0.3`, primary_mae `0.057858`, avg `0.069868`, median `0.06847`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.025451`, avg `0.003639`, median `0.0059`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.3625`, primary_mae `0.02923`, avg `0.006902`, median `0.004391`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.225`, primary_mae `0.051991`, avg `0.008254`, median `0.006532`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.2625`, primary_mae `0.076228`, avg `0.018242`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1125`, primary_closer `0.3`, primary_mae `0.057858`, avg `0.069868`, median `0.06847`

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
- 3d: sample `60`, primary_hit `0.4167`, primary_closer `0.2833`, primary_mae `0.026743`, avg `0.003155`, median `0.005571`
- 5d: sample `60`, primary_hit `0.4667`, primary_closer `0.3833`, primary_mae `0.027296`, avg `0.006017`, median `0.004315`
- 10d: sample `60`, primary_hit `0.4333`, primary_closer `0.2333`, primary_mae `0.044313`, avg `0.005881`, median `0.00541`
- 20d: sample `60`, primary_hit `0.3667`, primary_closer `0.2`, primary_mae `0.082193`, avg `0.009597`, median `0.008837`
- 60d: sample `60`, primary_hit `0.1333`, primary_closer `0.25`, primary_mae `0.055632`, avg `0.063889`, median `0.070461`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.025451`, avg `0.003639`, median `0.0059`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.3625`, primary_mae `0.02923`, avg `0.006902`, median `0.004391`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.225`, primary_mae `0.051991`, avg `0.008254`, median `0.006532`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.2625`, primary_mae `0.076228`, avg `0.018242`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1125`, primary_closer `0.3`, primary_mae `0.057858`, avg `0.069868`, median `0.06847`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.025451`, avg `0.003639`, median `0.0059`
- 5d: sample `80`, primary_hit `0.45`, primary_closer `0.3625`, primary_mae `0.02923`, avg `0.006902`, median `0.004391`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.225`, primary_mae `0.051991`, avg `0.008254`, median `0.006532`
- 20d: sample `80`, primary_hit `0.325`, primary_closer `0.2625`, primary_mae `0.076228`, avg `0.018242`, median `0.016362`
- 60d: sample `80`, primary_hit `0.1125`, primary_closer `0.3`, primary_mae `0.057858`, avg `0.069868`, median `0.06847`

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
