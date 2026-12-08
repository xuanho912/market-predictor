# Historical Replay Benchmark

Generated at: `2026-12-08T11:55:17.262720+00:00`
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
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.020987`
- secondary_mean_absolute_error: `0.020404`
- primary_error_advantage: `-0.000583`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.425`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4625`
- secondary_hit_rate: `0.5375`
- primary_vs_secondary_accuracy_spread: `-0.075`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.02461`
- secondary_mean_absolute_error: `0.023068`
- primary_error_advantage: `-0.001542`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.032789`
- secondary_mean_absolute_error: `0.032922`
- primary_error_advantage: `0.000133`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.3875`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `-0.225`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.071516`
- secondary_mean_absolute_error: `0.048911`
- primary_error_advantage: `-0.022605`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.375`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.3375`
- secondary_hit_rate: `0.6625`
- primary_vs_secondary_accuracy_spread: `-0.325`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.104142`
- secondary_mean_absolute_error: `0.090624`
- primary_error_advantage: `-0.013518`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.425`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.55`, path_mae `0.020781`, as_primary `0`, as_primary_hit `None`, avg `0.001864`, median `0.002581`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.025125`, as_primary `0`, as_primary_hit `None`, avg `0.001788`, median `0.002024`
- 10d: sample `80`, direction_hit `0.425`, path_mae `0.03583`, as_primary `0`, as_primary_hit `None`, avg `0.001271`, median `-0.00731`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.044659`, as_primary `0`, as_primary_hit `None`, avg `0.015063`, median `0.019241`
- 60d: sample `80`, direction_hit `0.6625`, path_mae `0.085154`, as_primary `0`, as_primary_hit `None`, avg `0.030056`, median `0.05448`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.55`, path_mae `0.022226`, as_primary `0`, as_primary_hit `None`, avg `0.001864`, median `0.002581`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.028651`, as_primary `0`, as_primary_hit `None`, avg `0.001788`, median `0.002024`
- 10d: sample `80`, direction_hit `0.425`, path_mae `0.045648`, as_primary `0`, as_primary_hit `None`, avg `0.001271`, median `-0.00731`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.067878`, as_primary `0`, as_primary_hit `None`, avg `0.015063`, median `0.019241`
- 60d: sample `80`, direction_hit `0.6625`, path_mae `0.09816`, as_primary `0`, as_primary_hit `None`, avg `0.030056`, median `0.05448`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.45`, path_mae `0.020987`, as_primary `80`, as_primary_hit `0.55`, avg `0.001864`, median `0.002581`
- 5d: sample `80`, direction_hit `0.4625`, path_mae `0.02461`, as_primary `80`, as_primary_hit `0.5375`, avg `0.001788`, median `0.002024`
- 10d: sample `80`, direction_hit `0.575`, path_mae `0.032789`, as_primary `80`, as_primary_hit `0.425`, avg `0.001271`, median `-0.00731`
- 20d: sample `80`, direction_hit `0.3875`, path_mae `0.071516`, as_primary `80`, as_primary_hit `0.6125`, avg `0.015063`, median `0.019241`
- 60d: sample `80`, direction_hit `0.3375`, path_mae `0.104142`, as_primary `80`, as_primary_hit `0.6625`, avg `0.030056`, median `0.05448`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.55`, path_mae `0.020301`, as_primary `0`, as_primary_hit `None`, avg `0.001864`, median `0.002581`
- 5d: sample `80`, direction_hit `0.5375`, path_mae `0.023041`, as_primary `0`, as_primary_hit `None`, avg `0.001788`, median `0.002024`
- 10d: sample `80`, direction_hit `0.425`, path_mae `0.030687`, as_primary `0`, as_primary_hit `None`, avg `0.001271`, median `-0.00731`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.042793`, as_primary `0`, as_primary_hit `None`, avg `0.015063`, median `0.019241`
- 60d: sample `80`, direction_hit `0.6625`, path_mae `0.085379`, as_primary `0`, as_primary_hit `None`, avg `0.030056`, median `0.05448`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.4625`, primary_mae `0.020987`, avg `0.001864`, median `0.002581`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.425`, primary_mae `0.02461`, avg `0.001788`, median `0.002024`
- 10d: sample `80`, primary_hit `0.575`, primary_closer `0.5375`, primary_mae `0.032789`, avg `0.001271`, median `-0.00731`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.35`, primary_mae `0.071516`, avg `0.015063`, median `0.019241`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.425`, primary_mae `0.104142`, avg `0.030056`, median `0.05448`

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
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.4625`, primary_mae `0.020987`, avg `0.001864`, median `0.002581`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.425`, primary_mae `0.02461`, avg `0.001788`, median `0.002024`
- 10d: sample `80`, primary_hit `0.575`, primary_closer `0.5375`, primary_mae `0.032789`, avg `0.001271`, median `-0.00731`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.35`, primary_mae `0.071516`, avg `0.015063`, median `0.019241`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.425`, primary_mae `0.104142`, avg `0.030056`, median `0.05448`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.020987, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.02461, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.5375, 'primary_mean_absolute_error': 0.032789, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.071516, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3375, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.104142, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020301, 'direction_hit_rate': 0.55}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.022226, 'direction_hit_rate': 0.55}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.4625, 'primary_mean_absolute_error': 0.020987, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4625, 'secondary_hit_rate': 0.5375, 'primary_vs_secondary_accuracy_spread': -0.075, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023041, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028651, 'direction_hit_rate': 0.5375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4625, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.02461, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030687, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.045648, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.5375, 'primary_mean_absolute_error': 0.032789, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': -0.225, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.042793, 'direction_hit_rate': 0.6125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.071516, 'direction_hit_rate': 0.3875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.071516, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3375, 'secondary_hit_rate': 0.6625, 'primary_vs_secondary_accuracy_spread': -0.325, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.085154, 'direction_hit_rate': 0.6625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.104142, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3375, 'primary_closer_than_secondary_rate': 0.425, 'primary_mean_absolute_error': 0.104142, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.017761`, avg `-3.3e-05`, median `0.001343`
- 5d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.021539`, avg `-0.008789`, median `-0.02231`
- 10d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.021458`, avg `-0.002728`, median `-0.007712`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.070483`, avg `0.020949`, median `0.020895`
- 60d: sample `8`, primary_hit `0.25`, primary_closer `0.5`, primary_mae `0.091384`, avg `0.059968`, median `0.068631`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.019157`, avg `-0.003244`, median `-0.002695`
- 5d: sample `16`, primary_hit `0.625`, primary_closer `0.5625`, primary_mae `0.020254`, avg `-0.00948`, median `-0.015709`
- 10d: sample `16`, primary_hit `0.6875`, primary_closer `0.6875`, primary_mae `0.022954`, avg `-0.005635`, median `-0.009383`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.06052`, avg `0.013178`, median `-0.003474`
- 60d: sample `16`, primary_hit `0.375`, primary_closer `0.5625`, primary_mae `0.083072`, avg `0.042122`, median `0.043932`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.3125`, primary_closer `0.5625`, primary_mae `0.024406`, avg `0.014685`, median `0.015891`
- 5d: sample `16`, primary_hit `0.25`, primary_closer `0.5625`, primary_mae `0.030363`, avg `0.024206`, median `0.028092`
- 10d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.051614`, avg `0.020533`, median `0.010465`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.079024`, avg `0.002384`, median `0.002207`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.135844`, avg `0.002885`, median `0.062628`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.4625`, primary_mae `0.020987`, avg `0.001864`, median `0.002581`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.425`, primary_mae `0.02461`, avg `0.001788`, median `0.002024`
- 10d: sample `80`, primary_hit `0.575`, primary_closer `0.5375`, primary_mae `0.032789`, avg `0.001271`, median `-0.00731`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.35`, primary_mae `0.071516`, avg `0.015063`, median `0.019241`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.425`, primary_mae `0.104142`, avg `0.030056`, median `0.05448`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.4625`, primary_mae `0.020987`, avg `0.001864`, median `0.002581`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.425`, primary_mae `0.02461`, avg `0.001788`, median `0.002024`
- 10d: sample `80`, primary_hit `0.575`, primary_closer `0.5375`, primary_mae `0.032789`, avg `0.001271`, median `-0.00731`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.35`, primary_mae `0.071516`, avg `0.015063`, median `0.019241`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.425`, primary_mae `0.104142`, avg `0.030056`, median `0.05448`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.4833`, primary_closer `0.4333`, primary_mae `0.019519`, avg `-0.000738`, median `0.00086`
- 5d: sample `60`, primary_hit `0.5`, primary_closer `0.4167`, primary_mae `0.022062`, avg `-0.002942`, median `-0.001121`
- 10d: sample `60`, primary_hit `0.5833`, primary_closer `0.5333`, primary_mae `0.028609`, avg `-0.001771`, median `-0.007032`
- 20d: sample `60`, primary_hit `0.3833`, primary_closer `0.3667`, primary_mae `0.067876`, avg `0.017744`, median `0.028999`
- 60d: sample `60`, primary_hit `0.2833`, primary_closer `0.4`, primary_mae `0.097399`, avg `0.040181`, median `0.055365`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.35`, primary_closer `0.55`, primary_mae `0.025392`, avg `0.009668`, median `0.013302`
- 5d: sample `20`, primary_hit `0.35`, primary_closer `0.45`, primary_mae `0.032255`, avg `0.015977`, median `0.014638`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.04533`, avg `0.010398`, median `-0.016822`
- 20d: sample `20`, primary_hit `0.4`, primary_closer `0.3`, primary_mae `0.082438`, avg `0.007018`, median `0.016007`
- 60d: sample `20`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.124371`, avg `-0.000318`, median `0.017573`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.45`, primary_closer `0.4625`, primary_mae `0.020987`, avg `0.001864`, median `0.002581`
- 5d: sample `80`, primary_hit `0.4625`, primary_closer `0.425`, primary_mae `0.02461`, avg `0.001788`, median `0.002024`
- 10d: sample `80`, primary_hit `0.575`, primary_closer `0.5375`, primary_mae `0.032789`, avg `0.001271`, median `-0.00731`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.35`, primary_mae `0.071516`, avg `0.015063`, median `0.019241`
- 60d: sample `80`, primary_hit `0.3375`, primary_closer `0.425`, primary_mae `0.104142`, avg `0.030056`, median `0.05448`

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
