# Historical Replay Benchmark

Generated at: `2026-12-25T01:52:18.571830+00:00`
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
- primary_hit_rate: `0.7625`
- secondary_hit_rate: `0.5875`
- primary_vs_secondary_accuracy_spread: `0.175`
- primary_closer_than_secondary_rate: `0.5125`
- primary_mean_absolute_error: `0.016222`
- secondary_mean_absolute_error: `0.01844`
- primary_error_advantage: `0.002218`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.55`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.725`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.025322`
- secondary_mean_absolute_error: `0.024851`
- primary_error_advantage: `-0.000471`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.5`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.75`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.0397`
- secondary_mean_absolute_error: `0.039748`
- primary_error_advantage: `4.8e-05`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.475`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.8125`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `0.2`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.055027`
- secondary_mean_absolute_error: `0.043794`
- primary_error_advantage: `-0.011233`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.4`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.8375`
- secondary_hit_rate: `0.6375`
- primary_vs_secondary_accuracy_spread: `0.2`
- primary_closer_than_secondary_rate: `0.4375`
- primary_mean_absolute_error: `0.065252`
- secondary_mean_absolute_error: `0.059752`
- primary_error_advantage: `-0.0055`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.45`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7625`, path_mae `0.014611`, as_primary `0`, as_primary_hit `None`, avg `0.010971`, median `0.012449`
- 5d: sample `80`, direction_hit `0.725`, path_mae `0.020585`, as_primary `0`, as_primary_hit `None`, avg `0.013932`, median `0.014317`
- 10d: sample `80`, direction_hit `0.75`, path_mae `0.031289`, as_primary `0`, as_primary_hit `None`, avg `0.020575`, median `0.017776`
- 20d: sample `80`, direction_hit `0.8125`, path_mae `0.038944`, as_primary `0`, as_primary_hit `None`, avg `0.040541`, median `0.037776`
- 60d: sample `80`, direction_hit `0.8375`, path_mae `0.054707`, as_primary `0`, as_primary_hit `None`, avg `0.078293`, median `0.099615`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7625`, path_mae `0.016222`, as_primary `80`, as_primary_hit `0.7625`, avg `0.010971`, median `0.012449`
- 5d: sample `80`, direction_hit `0.725`, path_mae `0.025322`, as_primary `80`, as_primary_hit `0.725`, avg `0.013932`, median `0.014317`
- 10d: sample `80`, direction_hit `0.75`, path_mae `0.0397`, as_primary `80`, as_primary_hit `0.75`, avg `0.020575`, median `0.017776`
- 20d: sample `80`, direction_hit `0.8125`, path_mae `0.055027`, as_primary `80`, as_primary_hit `0.8125`, avg `0.040541`, median `0.037776`
- 60d: sample `80`, direction_hit `0.8375`, path_mae `0.065252`, as_primary `80`, as_primary_hit `0.8375`, avg `0.078293`, median `0.099615`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.2375`, path_mae `0.019733`, as_primary `0`, as_primary_hit `None`, avg `0.010971`, median `0.012449`
- 5d: sample `80`, direction_hit `0.275`, path_mae `0.027418`, as_primary `0`, as_primary_hit `None`, avg `0.013932`, median `0.014317`
- 10d: sample `80`, direction_hit `0.25`, path_mae `0.047883`, as_primary `0`, as_primary_hit `None`, avg `0.020575`, median `0.017776`
- 20d: sample `80`, direction_hit `0.1875`, path_mae `0.057252`, as_primary `0`, as_primary_hit `None`, avg `0.040541`, median `0.037776`
- 60d: sample `80`, direction_hit `0.1625`, path_mae `0.061189`, as_primary `0`, as_primary_hit `None`, avg `0.078293`, median `0.099615`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.7625`, path_mae `0.0145`, as_primary `0`, as_primary_hit `None`, avg `0.010971`, median `0.012449`
- 5d: sample `80`, direction_hit `0.725`, path_mae `0.020053`, as_primary `0`, as_primary_hit `None`, avg `0.013932`, median `0.014317`
- 10d: sample `80`, direction_hit `0.75`, path_mae `0.030556`, as_primary `0`, as_primary_hit `None`, avg `0.020575`, median `0.017776`
- 20d: sample `80`, direction_hit `0.8125`, path_mae `0.036349`, as_primary `0`, as_primary_hit `None`, avg `0.040541`, median `0.037776`
- 60d: sample `80`, direction_hit `0.8375`, path_mae `0.053219`, as_primary `0`, as_primary_hit `None`, avg `0.078293`, median `0.099615`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.725`, primary_closer `0.55`, primary_mae `0.020328`, avg `0.011336`, median `0.017413`
- 5d: sample `40`, primary_hit `0.675`, primary_closer `0.5`, primary_mae `0.031598`, avg `0.013644`, median `0.016512`
- 10d: sample `40`, primary_hit `0.675`, primary_closer `0.475`, primary_mae `0.055387`, avg `0.021696`, median `0.024797`
- 20d: sample `40`, primary_hit `0.725`, primary_closer `0.4`, primary_mae `0.080813`, avg `0.040359`, median `0.037077`
- 60d: sample `40`, primary_hit `0.7`, primary_closer `0.45`, primary_mae `0.104346`, avg `0.066066`, median `0.113581`

### STRONG_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.8`, primary_closer `0.475`, primary_mae `0.012115`, avg `0.010606`, median `0.012314`
- 5d: sample `40`, primary_hit `0.775`, primary_closer `0.375`, primary_mae `0.019046`, avg `0.01422`, median `0.013632`
- 10d: sample `40`, primary_hit `0.825`, primary_closer `0.4`, primary_mae `0.024012`, avg `0.019455`, median `0.015518`
- 20d: sample `40`, primary_hit `0.9`, primary_closer `0.325`, primary_mae `0.02924`, avg `0.040722`, median `0.037776`
- 60d: sample `40`, primary_hit `0.975`, primary_closer `0.425`, primary_mae `0.026158`, avg `0.09052`, median `0.096112`

## Predictor Performance

### bounce_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.7333`, primary_closer `0.4667`, primary_mae `0.015076`, avg `0.008988`, median `0.012244`
- 5d: sample `60`, primary_hit `0.7167`, primary_closer `0.3833`, primary_mae `0.022617`, avg `0.011729`, median `0.012522`
- 10d: sample `60`, primary_hit `0.7333`, primary_closer `0.4`, primary_mae `0.03529`, avg `0.016498`, median `0.015518`
- 20d: sample `60`, primary_hit `0.7833`, primary_closer `0.3333`, primary_mae `0.045562`, avg `0.031247`, median `0.034841`
- 60d: sample `60`, primary_hit `0.8167`, primary_closer `0.4167`, primary_mae `0.061936`, avg `0.064643`, median `0.089023`

### downside_continuation_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### trend_reversal_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.85`, primary_closer `0.65`, primary_mae `0.019658`, avg `0.016921`, median `0.021694`
- 5d: sample `20`, primary_hit `0.75`, primary_closer `0.6`, primary_mae `0.033435`, avg `0.020541`, median `0.023346`
- 10d: sample `20`, primary_hit `0.8`, primary_closer `0.55`, primary_mae `0.052929`, avg `0.032809`, median `0.036191`
- 20d: sample `20`, primary_hit `0.9`, primary_closer `0.45`, primary_mae `0.083419`, avg `0.068421`, median `0.055075`
- 60d: sample `20`, primary_hit `0.9`, primary_closer `0.5`, primary_mae `0.075199`, avg `0.119242`, median `0.134085`

### risk_expansion_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7333, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.015076, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7167, 'primary_closer_than_secondary_rate': 0.3833, 'primary_mean_absolute_error': 0.022617, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7333, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.03529, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7833, 'primary_closer_than_secondary_rate': 0.3333, 'primary_mean_absolute_error': 0.045562, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.8167, 'primary_closer_than_secondary_rate': 0.4167, 'primary_mean_absolute_error': 0.061936, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.7625, 'secondary_hit_rate': 0.5875, 'primary_vs_secondary_accuracy_spread': 0.175, 'primary_closer_than_secondary_rate': 0.5125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.0145, 'direction_hit_rate': 0.7625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019733, 'direction_hit_rate': 0.2375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7333, 'primary_closer_than_secondary_rate': 0.4667, 'primary_mean_absolute_error': 0.015076, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.725, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020053, 'direction_hit_rate': 0.725}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027418, 'direction_hit_rate': 0.275}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7167, 'primary_closer_than_secondary_rate': 0.3833, 'primary_mean_absolute_error': 0.022617, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.75, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030556, 'direction_hit_rate': 0.75}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.047883, 'direction_hit_rate': 0.25}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7333, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.03529, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.8125, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': 0.2, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.036349, 'direction_hit_rate': 0.8125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.057252, 'direction_hit_rate': 0.1875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7833, 'primary_closer_than_secondary_rate': 0.3333, 'primary_mean_absolute_error': 0.045562, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.8375, 'secondary_hit_rate': 0.6375, 'primary_vs_secondary_accuracy_spread': 0.2, 'primary_closer_than_secondary_rate': 0.4375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.053219, 'direction_hit_rate': 0.8375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.065252, 'direction_hit_rate': 0.8375}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.8167, 'primary_closer_than_secondary_rate': 0.4167, 'primary_mean_absolute_error': 0.061936, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `1.0`, primary_closer `0.625`, primary_mae `0.00773`, avg `0.020794`, median `0.021989`
- 5d: sample `8`, primary_hit `0.875`, primary_closer `0.5`, primary_mae `0.019054`, avg `0.023467`, median `0.026166`
- 10d: sample `8`, primary_hit `1.0`, primary_closer `0.375`, primary_mae `0.030315`, avg `0.031896`, median `0.033393`
- 20d: sample `8`, primary_hit `1.0`, primary_closer `0.5`, primary_mae `0.028046`, avg `0.059807`, median `0.069475`
- 60d: sample `8`, primary_hit `1.0`, primary_closer `0.125`, primary_mae `0.022306`, avg `0.095475`, median `0.091366`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.75`, primary_closer `0.4375`, primary_mae `0.016122`, avg `0.012746`, median `0.016447`
- 5d: sample `16`, primary_hit `0.8125`, primary_closer `0.375`, primary_mae `0.025063`, avg `0.018724`, median `0.020961`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.375`, primary_mae `0.035551`, avg `0.024587`, median `0.019404`
- 20d: sample `16`, primary_hit `0.9375`, primary_closer `0.375`, primary_mae `0.035137`, avg `0.052414`, median `0.054299`
- 60d: sample `16`, primary_hit `1.0`, primary_closer `0.375`, primary_mae `0.023828`, avg `0.097382`, median `0.098383`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.75`, primary_closer `0.4375`, primary_mae `0.016122`, avg `0.012746`, median `0.016447`
- 5d: sample `16`, primary_hit `0.8125`, primary_closer `0.375`, primary_mae `0.025063`, avg `0.018724`, median `0.020961`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.375`, primary_mae `0.035551`, avg `0.024587`, median `0.019404`
- 20d: sample `16`, primary_hit `0.9375`, primary_closer `0.375`, primary_mae `0.035137`, avg `0.052414`, median `0.054299`
- 60d: sample `16`, primary_hit `1.0`, primary_closer `0.375`, primary_mae `0.023828`, avg `0.097382`, median `0.098383`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.7625`, primary_closer `0.5125`, primary_mae `0.016222`, avg `0.010971`, median `0.012449`
- 5d: sample `80`, primary_hit `0.725`, primary_closer `0.4375`, primary_mae `0.025322`, avg `0.013932`, median `0.014317`
- 10d: sample `80`, primary_hit `0.75`, primary_closer `0.4375`, primary_mae `0.0397`, avg `0.020575`, median `0.017776`
- 20d: sample `80`, primary_hit `0.8125`, primary_closer `0.3625`, primary_mae `0.055027`, avg `0.040541`, median `0.037776`
- 60d: sample `80`, primary_hit `0.8375`, primary_closer `0.4375`, primary_mae `0.065252`, avg `0.078293`, median `0.099615`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.7625`, primary_closer `0.5125`, primary_mae `0.016222`, avg `0.010971`, median `0.012449`
- 5d: sample `80`, primary_hit `0.725`, primary_closer `0.4375`, primary_mae `0.025322`, avg `0.013932`, median `0.014317`
- 10d: sample `80`, primary_hit `0.75`, primary_closer `0.4375`, primary_mae `0.0397`, avg `0.020575`, median `0.017776`
- 20d: sample `80`, primary_hit `0.8125`, primary_closer `0.3625`, primary_mae `0.055027`, avg `0.040541`, median `0.037776`
- 60d: sample `80`, primary_hit `0.8375`, primary_closer `0.4375`, primary_mae `0.065252`, avg `0.078293`, median `0.099615`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.8`, primary_closer `0.475`, primary_mae `0.012115`, avg `0.010606`, median `0.012314`
- 5d: sample `40`, primary_hit `0.775`, primary_closer `0.375`, primary_mae `0.019046`, avg `0.01422`, median `0.013632`
- 10d: sample `40`, primary_hit `0.825`, primary_closer `0.4`, primary_mae `0.024012`, avg `0.019455`, median `0.015518`
- 20d: sample `40`, primary_hit `0.9`, primary_closer `0.325`, primary_mae `0.02924`, avg `0.040722`, median `0.037776`
- 60d: sample `40`, primary_hit `0.975`, primary_closer `0.425`, primary_mae `0.026158`, avg `0.09052`, median `0.096112`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.725`, primary_closer `0.55`, primary_mae `0.020328`, avg `0.011336`, median `0.017413`
- 5d: sample `40`, primary_hit `0.675`, primary_closer `0.5`, primary_mae `0.031598`, avg `0.013644`, median `0.016512`
- 10d: sample `40`, primary_hit `0.675`, primary_closer `0.475`, primary_mae `0.055387`, avg `0.021696`, median `0.024797`
- 20d: sample `40`, primary_hit `0.725`, primary_closer `0.4`, primary_mae `0.080813`, avg `0.040359`, median `0.037077`
- 60d: sample `40`, primary_hit `0.7`, primary_closer `0.45`, primary_mae `0.104346`, avg `0.066066`, median `0.113581`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.7625`, primary_closer `0.5125`, primary_mae `0.016222`, avg `0.010971`, median `0.012449`
- 5d: sample `80`, primary_hit `0.725`, primary_closer `0.4375`, primary_mae `0.025322`, avg `0.013932`, median `0.014317`
- 10d: sample `80`, primary_hit `0.75`, primary_closer `0.4375`, primary_mae `0.0397`, avg `0.020575`, median `0.017776`
- 20d: sample `80`, primary_hit `0.8125`, primary_closer `0.3625`, primary_mae `0.055027`, avg `0.040541`, median `0.037776`
- 60d: sample `80`, primary_hit `0.8375`, primary_closer `0.4375`, primary_mae `0.065252`, avg `0.078293`, median `0.099615`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.7625`, primary_closer `0.5125`, primary_mae `0.016222`, avg `0.010971`, median `0.012449`
- 5d: sample `80`, primary_hit `0.725`, primary_closer `0.4375`, primary_mae `0.025322`, avg `0.013932`, median `0.014317`
- 10d: sample `80`, primary_hit `0.75`, primary_closer `0.4375`, primary_mae `0.0397`, avg `0.020575`, median `0.017776`
- 20d: sample `80`, primary_hit `0.8125`, primary_closer `0.3625`, primary_mae `0.055027`, avg `0.040541`, median `0.037776`
- 60d: sample `80`, primary_hit `0.8375`, primary_closer `0.4375`, primary_mae `0.065252`, avg `0.078293`, median `0.099615`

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
