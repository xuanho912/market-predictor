# Historical Replay Benchmark

Generated at: `2026-12-18T17:46:16.210024+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `PROMISING`
Overfit warning: `{'level': 'low', 'reasons': [], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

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
- primary_hit_rate: `0.625`
- secondary_hit_rate: `0.375`
- primary_vs_secondary_accuracy_spread: `0.25`
- primary_closer_than_secondary_rate: `0.525`
- primary_mean_absolute_error: `0.015685`
- secondary_mean_absolute_error: `0.01553`
- primary_error_advantage: `-0.000155`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.55`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.6125`
- secondary_hit_rate: `0.3875`
- primary_vs_secondary_accuracy_spread: `0.225`
- primary_closer_than_secondary_rate: `0.5625`
- primary_mean_absolute_error: `0.021519`
- secondary_mean_absolute_error: `0.023162`
- primary_error_advantage: `0.001643`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.6`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.5625`
- primary_mean_absolute_error: `0.03082`
- secondary_mean_absolute_error: `0.032763`
- primary_error_advantage: `0.001943`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.55`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.4375`
- secondary_hit_rate: `0.5625`
- primary_vs_secondary_accuracy_spread: `-0.125`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.071296`
- secondary_mean_absolute_error: `0.057852`
- primary_error_advantage: `-0.013444`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.55`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4125`
- secondary_hit_rate: `0.5875`
- primary_vs_secondary_accuracy_spread: `-0.175`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.106458`
- secondary_mean_absolute_error: `0.091568`
- primary_error_advantage: `-0.01489`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.6`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.375`, path_mae `0.015105`, as_primary `0`, as_primary_hit `None`, avg `-0.002777`, median `-0.004194`
- 5d: sample `80`, direction_hit `0.3875`, path_mae `0.020999`, as_primary `0`, as_primary_hit `None`, avg `-0.005973`, median `-0.005269`
- 10d: sample `80`, direction_hit `0.4625`, path_mae `0.027022`, as_primary `0`, as_primary_hit `None`, avg `-0.002217`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.044543`, as_primary `0`, as_primary_hit `None`, avg `0.004252`, median `0.0102`
- 60d: sample `80`, direction_hit `0.5875`, path_mae `0.076154`, as_primary `0`, as_primary_hit `None`, avg `0.015933`, median `0.029902`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.375`, path_mae `0.016248`, as_primary `0`, as_primary_hit `None`, avg `-0.002777`, median `-0.004194`
- 5d: sample `80`, direction_hit `0.3875`, path_mae `0.026149`, as_primary `0`, as_primary_hit `None`, avg `-0.005973`, median `-0.005269`
- 10d: sample `80`, direction_hit `0.4625`, path_mae `0.037696`, as_primary `0`, as_primary_hit `None`, avg `-0.002217`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.069`, as_primary `0`, as_primary_hit `None`, avg `0.004252`, median `0.0102`
- 60d: sample `80`, direction_hit `0.5875`, path_mae `0.097872`, as_primary `0`, as_primary_hit `None`, avg `0.015933`, median `0.029902`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.625`, path_mae `0.015685`, as_primary `80`, as_primary_hit `0.375`, avg `-0.002777`, median `-0.004194`
- 5d: sample `80`, direction_hit `0.6125`, path_mae `0.021519`, as_primary `80`, as_primary_hit `0.3875`, avg `-0.005973`, median `-0.005269`
- 10d: sample `80`, direction_hit `0.5375`, path_mae `0.03082`, as_primary `80`, as_primary_hit `0.4625`, avg `-0.002217`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.4375`, path_mae `0.071296`, as_primary `80`, as_primary_hit `0.5625`, avg `0.004252`, median `0.0102`
- 60d: sample `80`, direction_hit `0.4125`, path_mae `0.106458`, as_primary `80`, as_primary_hit `0.5875`, avg `0.015933`, median `0.029902`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.375`, path_mae `0.013774`, as_primary `0`, as_primary_hit `None`, avg `-0.002777`, median `-0.004194`
- 5d: sample `80`, direction_hit `0.3875`, path_mae `0.019704`, as_primary `0`, as_primary_hit `None`, avg `-0.005973`, median `-0.005269`
- 10d: sample `80`, direction_hit `0.4625`, path_mae `0.025785`, as_primary `0`, as_primary_hit `None`, avg `-0.002217`, median `-0.003995`
- 20d: sample `80`, direction_hit `0.5625`, path_mae `0.043783`, as_primary `0`, as_primary_hit `None`, avg `0.004252`, median `0.0102`
- 60d: sample `80`, direction_hit `0.5875`, path_mae `0.075756`, as_primary `0`, as_primary_hit `None`, avg `0.015933`, median `0.029902`

## Edge Status Performance

### RISK_WARNING
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.575`, primary_closer `0.4`, primary_mae `0.017973`, avg `-0.001358`, median `-0.002619`
- 5d: sample `40`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.023667`, avg `-0.005063`, median `-0.004713`
- 10d: sample `40`, primary_hit `0.55`, primary_closer `0.525`, primary_mae `0.035554`, avg `0.001424`, median `-0.002405`
- 20d: sample `40`, primary_hit `0.425`, primary_closer `0.375`, primary_mae `0.078664`, avg `0.013172`, median `0.017805`
- 60d: sample `40`, primary_hit `0.35`, primary_closer `0.325`, primary_mae `0.137913`, avg `0.02471`, median `0.040428`

### WEAK_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.675`, primary_closer `0.65`, primary_mae `0.013397`, avg `-0.004197`, median `-0.005503`
- 5d: sample `40`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.019371`, avg `-0.006884`, median `-0.006006`
- 10d: sample `40`, primary_hit `0.525`, primary_closer `0.6`, primary_mae `0.026086`, avg `-0.005857`, median `-0.005754`
- 20d: sample `40`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.063928`, avg `-0.004668`, median `0.007085`
- 60d: sample `40`, primary_hit `0.475`, primary_closer `0.5`, primary_mae `0.075004`, avg `0.007157`, median `0.00409`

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
- 3d: sample `80`, primary_hit `0.625`, primary_closer `0.525`, primary_mae `0.015685`, avg `-0.002777`, median `-0.004194`
- 5d: sample `80`, primary_hit `0.6125`, primary_closer `0.5625`, primary_mae `0.021519`, avg `-0.005973`, median `-0.005269`
- 10d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.03082`, avg `-0.002217`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.071296`, avg `0.004252`, median `0.0102`
- 60d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.106458`, avg `0.015933`, median `0.029902`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.625, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.015685, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6125, 'primary_closer_than_secondary_rate': 0.5625, 'primary_mean_absolute_error': 0.021519, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5375, 'primary_closer_than_secondary_rate': 0.5625, 'primary_mean_absolute_error': 0.03082, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.071296, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4125, 'primary_closer_than_secondary_rate': 0.4125, 'primary_mean_absolute_error': 0.106458, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.625, 'secondary_hit_rate': 0.375, 'primary_vs_secondary_accuracy_spread': 0.25, 'primary_closer_than_secondary_rate': 0.525, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.013774, 'direction_hit_rate': 0.375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.016248, 'direction_hit_rate': 0.375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.625, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.015685, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6125, 'secondary_hit_rate': 0.3875, 'primary_vs_secondary_accuracy_spread': 0.225, 'primary_closer_than_secondary_rate': 0.5625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019704, 'direction_hit_rate': 0.3875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026149, 'direction_hit_rate': 0.3875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6125, 'primary_closer_than_secondary_rate': 0.5625, 'primary_mean_absolute_error': 0.021519, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.5625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025785, 'direction_hit_rate': 0.4625}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037696, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5375, 'primary_closer_than_secondary_rate': 0.5625, 'primary_mean_absolute_error': 0.03082, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4375, 'secondary_hit_rate': 0.5625, 'primary_vs_secondary_accuracy_spread': -0.125, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.043783, 'direction_hit_rate': 0.5625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.071296, 'direction_hit_rate': 0.4375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4375, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.071296, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.5875, 'primary_vs_secondary_accuracy_spread': -0.175, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.075756, 'direction_hit_rate': 0.5875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.106458, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4125, 'primary_closer_than_secondary_rate': 0.4125, 'primary_mean_absolute_error': 0.106458, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.01483`, avg `-0.009856`, median `-0.010064`
- 5d: sample `8`, primary_hit `0.875`, primary_closer `0.625`, primary_mae `0.015535`, avg `-0.010226`, median `-0.017664`
- 10d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.019649`, avg `6e-06`, median `-0.008236`
- 20d: sample `8`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.063407`, avg `0.030407`, median `0.033181`
- 60d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.122522`, avg `0.041916`, median `0.037982`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.75`, primary_closer `0.5`, primary_mae `0.013771`, avg `-0.009221`, median `-0.011081`
- 5d: sample `16`, primary_hit `0.6875`, primary_closer `0.5`, primary_mae `0.018285`, avg `-0.008447`, median `-0.008972`
- 10d: sample `16`, primary_hit `0.6875`, primary_closer `0.6875`, primary_mae `0.02066`, avg `-0.002289`, median `-0.008236`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.048533`, avg `0.011914`, median `0.017805`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.096899`, avg `0.004184`, median `-0.012556`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.022904`, avg `0.002626`, median `0.005568`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.029295`, avg `0.002247`, median `0.005438`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.3125`, primary_mae `0.054966`, avg `0.00866`, median `0.015002`
- 20d: sample `16`, primary_hit `0.375`, primary_closer `0.1875`, primary_mae `0.124218`, avg `0.030352`, median `0.032855`
- 60d: sample `16`, primary_hit `0.1875`, primary_closer `0.125`, primary_mae `0.176042`, avg `0.047734`, median `0.056744`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.625`, primary_closer `0.525`, primary_mae `0.015685`, avg `-0.002777`, median `-0.004194`
- 5d: sample `80`, primary_hit `0.6125`, primary_closer `0.5625`, primary_mae `0.021519`, avg `-0.005973`, median `-0.005269`
- 10d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.03082`, avg `-0.002217`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.071296`, avg `0.004252`, median `0.0102`
- 60d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.106458`, avg `0.015933`, median `0.029902`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.625`, primary_closer `0.525`, primary_mae `0.015685`, avg `-0.002777`, median `-0.004194`
- 5d: sample `80`, primary_hit `0.6125`, primary_closer `0.5625`, primary_mae `0.021519`, avg `-0.005973`, median `-0.005269`
- 10d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.03082`, avg `-0.002217`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.071296`, avg `0.004252`, median `0.0102`
- 60d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.106458`, avg `0.015933`, median `0.029902`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.65`, primary_closer `0.55`, primary_mae `0.012082`, avg `-0.004159`, median `-0.003773`
- 5d: sample `20`, primary_hit `0.6`, primary_closer `0.6`, primary_mae `0.024838`, avg `-0.00463`, median `-0.004222`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.55`, primary_mae `0.035565`, avg `-0.010506`, median `-0.014428`
- 20d: sample `20`, primary_hit `0.6`, primary_closer `0.55`, primary_mae `0.076493`, avg `-0.021011`, median `-0.035529`
- 60d: sample `20`, primary_hit `0.55`, primary_closer `0.6`, primary_mae `0.084919`, avg `-0.007164`, median `-0.045084`

### breadth_conflicted
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.6167`, primary_closer `0.5167`, primary_mae `0.016886`, avg `-0.002317`, median `-0.00529`
- 5d: sample `60`, primary_hit `0.6167`, primary_closer `0.55`, primary_mae `0.020412`, avg `-0.006421`, median `-0.007934`
- 10d: sample `60`, primary_hit `0.5333`, primary_closer `0.5667`, primary_mae `0.029238`, avg `0.000546`, median `-0.002405`
- 20d: sample `60`, primary_hit `0.3833`, primary_closer `0.35`, primary_mae `0.069563`, avg `0.012672`, median `0.020961`
- 60d: sample `60`, primary_hit `0.3667`, primary_closer `0.35`, primary_mae `0.113638`, avg `0.023633`, median `0.033305`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.625`, primary_closer `0.525`, primary_mae `0.015685`, avg `-0.002777`, median `-0.004194`
- 5d: sample `80`, primary_hit `0.6125`, primary_closer `0.5625`, primary_mae `0.021519`, avg `-0.005973`, median `-0.005269`
- 10d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.03082`, avg `-0.002217`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.071296`, avg `0.004252`, median `0.0102`
- 60d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.106458`, avg `0.015933`, median `0.029902`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.625`, primary_closer `0.525`, primary_mae `0.015685`, avg `-0.002777`, median `-0.004194`
- 5d: sample `80`, primary_hit `0.6125`, primary_closer `0.5625`, primary_mae `0.021519`, avg `-0.005973`, median `-0.005269`
- 10d: sample `80`, primary_hit `0.5375`, primary_closer `0.5625`, primary_mae `0.03082`, avg `-0.002217`, median `-0.003995`
- 20d: sample `80`, primary_hit `0.4375`, primary_closer `0.4`, primary_mae `0.071296`, avg `0.004252`, median `0.0102`
- 60d: sample `80`, primary_hit `0.4125`, primary_closer `0.4125`, primary_mae `0.106458`, avg `0.015933`, median `0.029902`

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
