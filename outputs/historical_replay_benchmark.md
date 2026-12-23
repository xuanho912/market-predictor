# Historical Replay Benchmark

Generated at: `2026-12-23T01:54:42.955460+00:00`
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
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.019837`
- secondary_mean_absolute_error: `0.014359`
- primary_error_advantage: `-0.005478`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4125`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.026155`
- secondary_mean_absolute_error: `0.020623`
- primary_error_advantage: `-0.005532`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4125`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.051433`
- secondary_mean_absolute_error: `0.035773`
- primary_error_advantage: `-0.01566`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.375`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5875`
- secondary_hit_rate: `0.4125`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.5625`
- primary_mean_absolute_error: `0.060817`
- secondary_mean_absolute_error: `0.057917`
- primary_error_advantage: `-0.0029`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.5625`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.65`
- secondary_hit_rate: `0.375`
- primary_vs_secondary_accuracy_spread: `0.275`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.073136`
- secondary_mean_absolute_error: `0.05685`
- primary_error_advantage: `-0.016286`
- close_call_sample_size: `80`
- close_call_primary_closer_rate: `0.4375`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7875`, path_mae `0.013863`, as_primary `0`, as_primary_hit `None`, avg `0.01123`, median `0.01398`
- 5d: sample `80`, direction_hit `0.7125`, path_mae `0.020793`, as_primary `0`, as_primary_hit `None`, avg `0.014341`, median `0.015934`
- 10d: sample `80`, direction_hit `0.75`, path_mae `0.03294`, as_primary `0`, as_primary_hit `None`, avg `0.022111`, median `0.021681`
- 20d: sample `80`, direction_hit `0.7875`, path_mae `0.041051`, as_primary `0`, as_primary_hit `None`, avg `0.042379`, median `0.042483`
- 60d: sample `80`, direction_hit `0.85`, path_mae `0.05225`, as_primary `0`, as_primary_hit `None`, avg `0.087903`, median `0.099778`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7875`, path_mae `0.016294`, as_primary `60`, as_primary_hit `0.7333`, avg `0.01123`, median `0.01398`
- 5d: sample `80`, direction_hit `0.7125`, path_mae `0.025613`, as_primary `60`, as_primary_hit `0.6333`, avg `0.014341`, median `0.015934`
- 10d: sample `80`, direction_hit `0.75`, path_mae `0.042163`, as_primary `60`, as_primary_hit `0.7`, avg `0.022111`, median `0.021681`
- 20d: sample `80`, direction_hit `0.7875`, path_mae `0.055983`, as_primary `60`, as_primary_hit `0.75`, avg `0.042379`, median `0.042483`
- 60d: sample `80`, direction_hit `0.85`, path_mae `0.06438`, as_primary `60`, as_primary_hit `0.8333`, avg `0.087903`, median `0.099778`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.2125`, path_mae `0.018187`, as_primary `20`, as_primary_hit `0.95`, avg `0.01123`, median `0.01398`
- 5d: sample `80`, direction_hit `0.2875`, path_mae `0.020707`, as_primary `20`, as_primary_hit `0.95`, avg `0.014341`, median `0.015934`
- 10d: sample `80`, direction_hit `0.25`, path_mae `0.0501`, as_primary `20`, as_primary_hit `0.9`, avg `0.022111`, median `0.021681`
- 20d: sample `80`, direction_hit `0.2125`, path_mae `0.065707`, as_primary `20`, as_primary_hit `0.9`, avg `0.042379`, median `0.042483`
- 60d: sample `80`, direction_hit `0.15`, path_mae `0.069913`, as_primary `20`, as_primary_hit `0.9`, avg `0.087903`, median `0.099778`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7875`, path_mae `0.013763`, as_primary `0`, as_primary_hit `None`, avg `0.01123`, median `0.01398`
- 5d: sample `80`, direction_hit `0.7125`, path_mae `0.019102`, as_primary `0`, as_primary_hit `None`, avg `0.014341`, median `0.015934`
- 10d: sample `80`, direction_hit `0.75`, path_mae `0.03187`, as_primary `0`, as_primary_hit `None`, avg `0.022111`, median `0.021681`
- 20d: sample `80`, direction_hit `0.7875`, path_mae `0.040451`, as_primary `0`, as_primary_hit `None`, avg `0.042379`, median `0.042483`
- 60d: sample `80`, direction_hit `0.85`, path_mae `0.05302`, as_primary `0`, as_primary_hit `None`, avg `0.087903`, median `0.099778`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4125`, primary_mae `0.019837`, avg `0.01123`, median `0.01398`
- 5d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.026155`, avg `0.014341`, median `0.015934`
- 10d: sample `80`, primary_hit `0.55`, primary_closer `0.375`, primary_mae `0.051433`, avg `0.022111`, median `0.021681`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5625`, primary_mae `0.060817`, avg `0.042379`, median `0.042483`
- 60d: sample `80`, primary_hit `0.65`, primary_closer `0.4375`, primary_mae `0.073136`, avg `0.087903`, median `0.099778`

## Predictor Performance

### bounce_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.85`, primary_closer `0.55`, primary_mae `0.011811`, avg `0.011641`, median `0.012678`
- 5d: sample `40`, primary_hit `0.75`, primary_closer `0.4`, primary_mae `0.019649`, avg `0.015033`, median `0.01519`
- 10d: sample `40`, primary_hit `0.775`, primary_closer `0.4`, primary_mae `0.032461`, avg `0.016253`, median `0.013533`
- 20d: sample `40`, primary_hit `0.875`, primary_closer `0.675`, primary_mae `0.035995`, avg `0.037154`, median `0.034028`
- 60d: sample `40`, primary_hit `0.975`, primary_closer `0.5`, primary_mae `0.030949`, avg `0.092176`, median `0.096822`

### downside_continuation_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### trend_reversal_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.275`, primary_closer `0.275`, primary_mae `0.027863`, avg `0.01082`, median `0.019735`
- 5d: sample `40`, primary_hit `0.225`, primary_closer `0.425`, primary_mae `0.032661`, avg `0.013649`, median `0.017355`
- 10d: sample `40`, primary_hit `0.325`, primary_closer `0.35`, primary_mae `0.070406`, avg `0.027969`, median `0.041654`
- 20d: sample `40`, primary_hit `0.3`, primary_closer `0.45`, primary_mae `0.08564`, avg `0.047604`, median `0.064176`
- 60d: sample `40`, primary_hit `0.325`, primary_closer `0.375`, primary_mae `0.115324`, avg `0.08363`, median `0.120473`

### risk_expansion_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.85, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.011811, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.019649, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.775, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.032461, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.875, 'primary_closer_than_secondary_rate': 0.675, 'primary_mean_absolute_error': 0.035995, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.975, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.030949, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.013763, 'direction_hit_rate': 0.7875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018187, 'direction_hit_rate': 0.2125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.85, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.011811, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019102, 'direction_hit_rate': 0.7125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025613, 'direction_hit_rate': 0.7125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.75, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.019649, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.03187, 'direction_hit_rate': 0.75}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.0501, 'direction_hit_rate': 0.25}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.775, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.032461, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5875, 'secondary_hit_rate': 0.4125, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.5625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.040451, 'direction_hit_rate': 0.7875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.065707, 'direction_hit_rate': 0.2125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.875, 'primary_closer_than_secondary_rate': 0.675, 'primary_mean_absolute_error': 0.035995, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.65, 'secondary_hit_rate': 0.375, 'primary_vs_secondary_accuracy_spread': 0.275, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.05225, 'direction_hit_rate': 0.85}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.069913, 'direction_hit_rate': 0.15}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.975, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.030949, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.015625`, avg `0.012253`, median `0.021989`
- 5d: sample `8`, primary_hit `0.75`, primary_closer `0.5`, primary_mae `0.026659`, avg `0.015861`, median `0.022921`
- 10d: sample `8`, primary_hit `0.75`, primary_closer `0.5`, primary_mae `0.037151`, avg `0.02506`, median `0.033393`
- 20d: sample `8`, primary_hit `1.0`, primary_closer `0.75`, primary_mae `0.020822`, avg `0.06703`, median `0.076146`
- 60d: sample `8`, primary_hit `1.0`, primary_closer `0.25`, primary_mae `0.020394`, avg `0.105115`, median `0.098383`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.8125`, primary_closer `0.5`, primary_mae `0.013663`, avg `0.012658`, median `0.016447`
- 5d: sample `16`, primary_hit `0.75`, primary_closer `0.3125`, primary_mae `0.026474`, avg `0.015607`, median `0.020961`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.3125`, primary_mae `0.038681`, avg `0.021304`, median `0.017166`
- 20d: sample `16`, primary_hit `0.875`, primary_closer `0.5625`, primary_mae `0.036542`, avg `0.051009`, median `0.060676`
- 60d: sample `16`, primary_hit `1.0`, primary_closer `0.375`, primary_mae `0.016553`, avg `0.106113`, median `0.099778`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.8125`, primary_closer `0.5`, primary_mae `0.013663`, avg `0.012658`, median `0.016447`
- 5d: sample `16`, primary_hit `0.75`, primary_closer `0.3125`, primary_mae `0.026474`, avg `0.015607`, median `0.020961`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.3125`, primary_mae `0.038681`, avg `0.021304`, median `0.017166`
- 20d: sample `16`, primary_hit `0.875`, primary_closer `0.5625`, primary_mae `0.036542`, avg `0.051009`, median `0.060676`
- 60d: sample `16`, primary_hit `1.0`, primary_closer `0.375`, primary_mae `0.016553`, avg `0.106113`, median `0.099778`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4125`, primary_mae `0.019837`, avg `0.01123`, median `0.01398`
- 5d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.026155`, avg `0.014341`, median `0.015934`
- 10d: sample `80`, primary_hit `0.55`, primary_closer `0.375`, primary_mae `0.051433`, avg `0.022111`, median `0.021681`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5625`, primary_mae `0.060817`, avg `0.042379`, median `0.042483`
- 60d: sample `80`, primary_hit `0.65`, primary_closer `0.4375`, primary_mae `0.073136`, avg `0.087903`, median `0.099778`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4125`, primary_mae `0.019837`, avg `0.01123`, median `0.01398`
- 5d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.026155`, avg `0.014341`, median `0.015934`
- 10d: sample `80`, primary_hit `0.55`, primary_closer `0.375`, primary_mae `0.051433`, avg `0.022111`, median `0.021681`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5625`, primary_mae `0.060817`, avg `0.042379`, median `0.042483`
- 60d: sample `80`, primary_hit `0.65`, primary_closer `0.4375`, primary_mae `0.073136`, avg `0.087903`, median `0.099778`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.7333`, primary_closer `0.4833`, primary_mae `0.017066`, avg `0.00736`, median `0.011685`
- 5d: sample `60`, primary_hit `0.6333`, primary_closer `0.3667`, primary_mae `0.026281`, avg `0.009244`, median `0.011847`
- 10d: sample `60`, primary_hit `0.7`, primary_closer `0.4`, primary_mae `0.041482`, avg `0.012917`, median `0.013533`
- 20d: sample `60`, primary_hit `0.75`, primary_closer `0.6`, primary_mae `0.050728`, avg `0.029085`, median `0.032948`
- 60d: sample `60`, primary_hit `0.8333`, primary_closer `0.4667`, primary_mae `0.059696`, avg `0.072063`, median `0.093218`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.05`, primary_closer `0.2`, primary_mae `0.028147`, avg `0.022841`, median `0.026724`
- 5d: sample `20`, primary_hit `0.05`, primary_closer `0.55`, primary_mae `0.025777`, avg `0.029632`, median `0.028797`
- 10d: sample `20`, primary_hit `0.1`, primary_closer `0.3`, primary_mae `0.081288`, avg `0.049695`, median `0.064753`
- 20d: sample `20`, primary_hit `0.1`, primary_closer `0.45`, primary_mae `0.091086`, avg `0.082258`, median `0.090253`
- 60d: sample `20`, primary_hit `0.1`, primary_closer `0.35`, primary_mae `0.113457`, avg `0.135423`, median `0.162303`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4125`, primary_mae `0.019837`, avg `0.01123`, median `0.01398`
- 5d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.026155`, avg `0.014341`, median `0.015934`
- 10d: sample `80`, primary_hit `0.55`, primary_closer `0.375`, primary_mae `0.051433`, avg `0.022111`, median `0.021681`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5625`, primary_mae `0.060817`, avg `0.042379`, median `0.042483`
- 60d: sample `80`, primary_hit `0.65`, primary_closer `0.4375`, primary_mae `0.073136`, avg `0.087903`, median `0.099778`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.5625`, primary_closer `0.4125`, primary_mae `0.019837`, avg `0.01123`, median `0.01398`
- 5d: sample `80`, primary_hit `0.4875`, primary_closer `0.4125`, primary_mae `0.026155`, avg `0.014341`, median `0.015934`
- 10d: sample `80`, primary_hit `0.55`, primary_closer `0.375`, primary_mae `0.051433`, avg `0.022111`, median `0.021681`
- 20d: sample `80`, primary_hit `0.5875`, primary_closer `0.5625`, primary_mae `0.060817`, avg `0.042379`, median `0.042483`
- 60d: sample `80`, primary_hit `0.65`, primary_closer `0.4375`, primary_mae `0.073136`, avg `0.087903`, median `0.099778`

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
