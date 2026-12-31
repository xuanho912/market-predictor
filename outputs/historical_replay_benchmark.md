# Historical Replay Benchmark

Generated at: `2026-12-31T19:53:53.736133+00:00`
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
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.020519`
- secondary_mean_absolute_error: `0.016335`
- primary_error_advantage: `-0.004184`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.02363`
- secondary_mean_absolute_error: `0.019219`
- primary_error_advantage: `-0.004411`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.6625`
- secondary_hit_rate: `0.3375`
- primary_vs_secondary_accuracy_spread: `0.325`
- primary_closer_than_secondary_rate: `0.4625`
- primary_mean_absolute_error: `0.036714`
- secondary_mean_absolute_error: `0.032067`
- primary_error_advantage: `-0.004647`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.066992`
- secondary_mean_absolute_error: `0.051148`
- primary_error_advantage: `-0.015844`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.108223`
- secondary_mean_absolute_error: `0.094386`
- primary_error_advantage: `-0.013837`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.475`, path_mae `0.01621`, as_primary `0`, as_primary_hit `None`, avg `-0.002204`, median `-0.002276`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.019302`, as_primary `0`, as_primary_hit `None`, avg `-0.007164`, median `-0.007177`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.030205`, as_primary `0`, as_primary_hit `None`, avg `-0.008856`, median `-0.01481`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.043095`, as_primary `0`, as_primary_hit `None`, avg `0.002937`, median `-0.000923`
- 60d: sample `80`, direction_hit `0.55`, path_mae `0.084149`, as_primary `0`, as_primary_hit `None`, avg `0.005569`, median `0.029437`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.475`, path_mae `0.017749`, as_primary `0`, as_primary_hit `None`, avg `-0.002204`, median `-0.002276`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.023457`, as_primary `0`, as_primary_hit `None`, avg `-0.007164`, median `-0.007177`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.041575`, as_primary `0`, as_primary_hit `None`, avg `-0.008856`, median `-0.01481`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.070977`, as_primary `0`, as_primary_hit `None`, avg `0.002937`, median `-0.000923`
- 60d: sample `80`, direction_hit `0.55`, path_mae `0.098225`, as_primary `0`, as_primary_hit `None`, avg `0.005569`, median `0.029437`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.525`, path_mae `0.020519`, as_primary `80`, as_primary_hit `0.475`, avg `-0.002204`, median `-0.002276`
- 5d: sample `80`, direction_hit `0.5625`, path_mae `0.02363`, as_primary `80`, as_primary_hit `0.4375`, avg `-0.007164`, median `-0.007177`
- 10d: sample `80`, direction_hit `0.6625`, path_mae `0.036714`, as_primary `80`, as_primary_hit `0.3375`, avg `-0.008856`, median `-0.01481`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.066992`, as_primary `80`, as_primary_hit `0.4875`, avg `0.002937`, median `-0.000923`
- 60d: sample `80`, direction_hit `0.45`, path_mae `0.108223`, as_primary `80`, as_primary_hit `0.55`, avg `0.005569`, median `0.029437`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.475`, path_mae `0.016051`, as_primary `0`, as_primary_hit `None`, avg `-0.002204`, median `-0.002276`
- 5d: sample `80`, direction_hit `0.4375`, path_mae `0.019162`, as_primary `0`, as_primary_hit `None`, avg `-0.007164`, median `-0.007177`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.028317`, as_primary `0`, as_primary_hit `None`, avg `-0.008856`, median `-0.01481`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.04192`, as_primary `0`, as_primary_hit `None`, avg `0.002937`, median `-0.000923`
- 60d: sample `80`, direction_hit `0.55`, path_mae `0.083753`, as_primary `0`, as_primary_hit `None`, avg `0.005569`, median `0.029437`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.525`, primary_closer `0.3625`, primary_mae `0.020519`, avg `-0.002204`, median `-0.002276`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.02363`, avg `-0.007164`, median `-0.007177`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.4625`, primary_mae `0.036714`, avg `-0.008856`, median `-0.01481`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4`, primary_mae `0.066992`, avg `0.002937`, median `-0.000923`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.108223`, avg `0.005569`, median `0.029437`

## Predictor Performance

### bounce_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.6`, primary_closer `0.2`, primary_mae `0.029305`, avg `-0.002971`, median `-0.008726`
- 5d: sample `20`, primary_hit `0.6`, primary_closer `0.25`, primary_mae `0.041234`, avg `-0.008678`, median `-0.012337`
- 10d: sample `20`, primary_hit `0.7`, primary_closer `0.3`, primary_mae `0.047642`, avg `-0.012843`, median `-0.022474`
- 20d: sample `20`, primary_hit `0.65`, primary_closer `0.3`, primary_mae `0.074781`, avg `-0.006535`, median `-0.030822`
- 60d: sample `20`, primary_hit `0.5`, primary_closer `0.3`, primary_mae `0.145966`, avg `-0.003031`, median `-0.015549`

### trend_reversal_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.015858`, avg `-0.003152`, median `-0.000994`
- 5d: sample `20`, primary_hit `0.55`, primary_closer `0.45`, primary_mae `0.012662`, avg `-0.007037`, median `-0.004452`
- 10d: sample `20`, primary_hit `0.65`, primary_closer `0.65`, primary_mae `0.02039`, avg `-0.012285`, median `-0.014893`
- 20d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.05154`, avg `0.009531`, median `0.01336`
- 60d: sample `20`, primary_hit `0.4`, primary_closer `0.45`, primary_mae `0.0584`, avg `0.021359`, median `0.034778`

### risk_expansion_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.5`, primary_closer `0.4`, primary_mae `0.018457`, avg `-0.001347`, median `-8.4e-05`
- 5d: sample `40`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.020312`, avg `-0.00647`, median `-0.005164`
- 10d: sample `40`, primary_hit `0.65`, primary_closer `0.45`, primary_mae `0.039413`, avg `-0.005149`, median `-0.011266`
- 20d: sample `40`, primary_hit `0.475`, primary_closer `0.425`, primary_mae `0.070823`, avg `0.004376`, median `0.009759`
- 60d: sample `40`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.114262`, avg `0.001974`, median `0.031221`

## Best Predictor By Horizon

- 3d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.015858, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.012662, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.02039, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.05154, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.0584, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.016051, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020519, 'direction_hit_rate': 0.525}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.5, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.015858, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019162, 'direction_hit_rate': 0.4375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02363, 'direction_hit_rate': 0.5625}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.012662, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.3375, 'primary_vs_secondary_accuracy_spread': 0.325, 'primary_closer_than_secondary_rate': 0.4625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028317, 'direction_hit_rate': 0.3375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.041575, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.65, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.02039, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.04192, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.070977, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.45, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.05154, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.083753, 'direction_hit_rate': 0.55}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.108223, 'direction_hit_rate': 0.45}, 'best_predictor': {'predictor': 'trend_reversal_predictor', 'sample_size': 20, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.0584, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.017381`, avg `0.002412`, median `0.004971`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.014816`, avg `-0.005432`, median `-0.000876`
- 10d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.021077`, avg `-0.015708`, median `-0.016591`
- 20d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.038779`, avg `-0.011181`, median `-0.010509`
- 60d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.046416`, avg `0.008637`, median `-0.008203`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.4375`, primary_mae `0.016079`, avg `-0.004078`, median `-0.000994`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.012433`, avg `-0.007582`, median `-0.004452`
- 10d: sample `16`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.019632`, avg `-0.015302`, median `-0.018072`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.046868`, avg `0.003534`, median `0.001964`
- 60d: sample `16`, primary_hit `0.375`, primary_closer `0.4375`, primary_mae `0.05609`, avg `0.022177`, median `0.034778`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.1875`, primary_mae `0.029842`, avg `-0.002853`, median `-0.008726`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.041842`, avg `-0.009207`, median `-0.007992`
- 10d: sample `16`, primary_hit `0.6875`, primary_closer `0.25`, primary_mae `0.050397`, avg `-0.010832`, median `-0.020769`
- 20d: sample `16`, primary_hit `0.625`, primary_closer `0.3125`, primary_mae `0.074118`, avg `-0.008811`, median `-0.03434`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.375`, primary_mae `0.135963`, avg `-0.01612`, median `-0.050883`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.525`, primary_closer `0.3625`, primary_mae `0.020519`, avg `-0.002204`, median `-0.002276`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.02363`, avg `-0.007164`, median `-0.007177`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.4625`, primary_mae `0.036714`, avg `-0.008856`, median `-0.01481`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4`, primary_mae `0.066992`, avg `0.002937`, median `-0.000923`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.108223`, avg `0.005569`, median `0.029437`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.525`, primary_closer `0.3625`, primary_mae `0.020519`, avg `-0.002204`, median `-0.002276`
- 5d: sample `80`, primary_hit `0.5625`, primary_closer `0.425`, primary_mae `0.02363`, avg `-0.007164`, median `-0.007177`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.4625`, primary_mae `0.036714`, avg `-0.008856`, median `-0.01481`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.4`, primary_mae `0.066992`, avg `0.002937`, median `-0.000923`
- 60d: sample `80`, primary_hit `0.45`, primary_closer `0.4`, primary_mae `0.108223`, avg `0.005569`, median `0.029437`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.017739`, avg `-0.00363`, median `-0.000994`
- 5d: sample `40`, primary_hit `0.55`, primary_closer `0.5`, primary_mae `0.013708`, avg `-0.007814`, median `-0.005164`
- 10d: sample `40`, primary_hit `0.7`, primary_closer `0.65`, primary_mae `0.017828`, avg `-0.010593`, median `-0.013622`
- 20d: sample `40`, primary_hit `0.5`, primary_closer `0.525`, primary_mae `0.047749`, avg `0.006815`, median `0.002447`
- 60d: sample `40`, primary_hit `0.45`, primary_closer `0.5`, primary_mae `0.069406`, avg `0.015015`, median `0.020628`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.55`, primary_closer `0.35`, primary_mae `0.0233`, avg `-0.000778`, median `-0.002612`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.35`, primary_mae `0.033551`, avg `-0.006514`, median `-0.008818`
- 10d: sample `40`, primary_hit `0.625`, primary_closer `0.275`, primary_mae `0.055601`, avg `-0.00712`, median `-0.015156`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.275`, primary_mae `0.086234`, avg `-0.000941`, median `-0.003638`
- 60d: sample `40`, primary_hit `0.45`, primary_closer `0.3`, primary_mae `0.147039`, avg `-0.003877`, median `0.031161`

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
