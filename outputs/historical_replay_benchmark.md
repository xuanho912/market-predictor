# Historical Replay Benchmark

Generated at: `2026-12-23T07:38:49.323371+00:00`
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
- primary_hit_rate: `0.8`
- secondary_hit_rate: `0.8`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.018382`
- secondary_mean_absolute_error: `0.01445`
- primary_error_advantage: `-0.003932`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.4`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.6875`
- secondary_hit_rate: `0.6875`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.027972`
- secondary_mean_absolute_error: `0.020418`
- primary_error_advantage: `-0.007554`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.375`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.7125`
- secondary_hit_rate: `0.7125`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.3625`
- primary_mean_absolute_error: `0.045588`
- secondary_mean_absolute_error: `0.032419`
- primary_error_advantage: `-0.013169`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.425`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.875`
- secondary_hit_rate: `0.875`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.35`
- primary_mean_absolute_error: `0.053028`
- secondary_mean_absolute_error: `0.035665`
- primary_error_advantage: `-0.017363`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.375`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.9125`
- secondary_hit_rate: `0.9125`
- primary_vs_secondary_accuracy_spread: `0.0`
- primary_closer_than_secondary_rate: `0.4125`
- primary_mean_absolute_error: `0.057157`
- secondary_mean_absolute_error: `0.047018`
- primary_error_advantage: `-0.010139`
- close_call_sample_size: `40`
- close_call_primary_closer_rate: `0.425`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.8`, path_mae `0.015214`, as_primary `0`, as_primary_hit `None`, avg `0.01033`, median `0.012114`
- 5d: sample `80`, direction_hit `0.6875`, path_mae `0.022039`, as_primary `0`, as_primary_hit `None`, avg `0.012682`, median `0.013403`
- 10d: sample `80`, direction_hit `0.7125`, path_mae `0.034068`, as_primary `0`, as_primary_hit `None`, avg `0.018279`, median `0.01818`
- 20d: sample `80`, direction_hit `0.875`, path_mae `0.037834`, as_primary `0`, as_primary_hit `None`, avg `0.045811`, median `0.040403`
- 60d: sample `80`, direction_hit `0.9125`, path_mae `0.046691`, as_primary `0`, as_primary_hit `None`, avg `0.089873`, median `0.100659`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.8`, path_mae `0.018382`, as_primary `80`, as_primary_hit `0.8`, avg `0.01033`, median `0.012114`
- 5d: sample `80`, direction_hit `0.6875`, path_mae `0.027972`, as_primary `80`, as_primary_hit `0.6875`, avg `0.012682`, median `0.013403`
- 10d: sample `80`, direction_hit `0.7125`, path_mae `0.045588`, as_primary `80`, as_primary_hit `0.7125`, avg `0.018279`, median `0.01818`
- 20d: sample `80`, direction_hit `0.875`, path_mae `0.053028`, as_primary `80`, as_primary_hit `0.875`, avg `0.045811`, median `0.040403`
- 60d: sample `80`, direction_hit `0.9125`, path_mae `0.057157`, as_primary `80`, as_primary_hit `0.9125`, avg `0.089873`, median `0.100659`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.2`, path_mae `0.019706`, as_primary `0`, as_primary_hit `None`, avg `0.01033`, median `0.012114`
- 5d: sample `80`, direction_hit `0.3125`, path_mae `0.025711`, as_primary `0`, as_primary_hit `None`, avg `0.012682`, median `0.013403`
- 10d: sample `80`, direction_hit `0.2875`, path_mae `0.051987`, as_primary `0`, as_primary_hit `None`, avg `0.018279`, median `0.01818`
- 20d: sample `80`, direction_hit `0.125`, path_mae `0.062146`, as_primary `0`, as_primary_hit `None`, avg `0.045811`, median `0.040403`
- 60d: sample `80`, direction_hit `0.0875`, path_mae `0.078076`, as_primary `0`, as_primary_hit `None`, avg `0.089873`, median `0.100659`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.8`, path_mae `0.01445`, as_primary `0`, as_primary_hit `None`, avg `0.01033`, median `0.012114`
- 5d: sample `80`, direction_hit `0.6875`, path_mae `0.020418`, as_primary `0`, as_primary_hit `None`, avg `0.012682`, median `0.013403`
- 10d: sample `80`, direction_hit `0.7125`, path_mae `0.032419`, as_primary `0`, as_primary_hit `None`, avg `0.018279`, median `0.01818`
- 20d: sample `80`, direction_hit `0.875`, path_mae `0.035665`, as_primary `0`, as_primary_hit `None`, avg `0.045811`, median `0.040403`
- 60d: sample `80`, direction_hit `0.9125`, path_mae `0.047018`, as_primary `0`, as_primary_hit `None`, avg `0.089873`, median `0.100659`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.8333`, primary_closer `0.3833`, primary_mae `0.016824`, avg `0.012472`, median `0.012678`
- 5d: sample `60`, primary_hit `0.7333`, primary_closer `0.3667`, primary_mae `0.025629`, avg `0.016164`, median `0.017855`
- 10d: sample `60`, primary_hit `0.7667`, primary_closer `0.35`, primary_mae `0.042138`, avg `0.021329`, median `0.018583`
- 20d: sample `60`, primary_hit `0.9167`, primary_closer `0.3333`, primary_mae `0.05004`, avg `0.050698`, median `0.042483`
- 60d: sample `60`, primary_hit `0.9333`, primary_closer `0.4167`, primary_mae `0.049205`, avg `0.097159`, median `0.102138`

### STRONG_EDGE
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.7`, primary_closer `0.35`, primary_mae `0.023054`, avg `0.003903`, median `0.005206`
- 5d: sample `20`, primary_hit `0.55`, primary_closer `0.35`, primary_mae `0.035002`, avg `0.002238`, median `0.002337`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.4`, primary_mae `0.05594`, avg `0.00913`, median `0.012909`
- 20d: sample `20`, primary_hit `0.75`, primary_closer `0.4`, primary_mae `0.061993`, avg `0.031151`, median `0.03048`
- 60d: sample `20`, primary_hit `0.85`, primary_closer `0.4`, primary_mae `0.081013`, avg `0.068014`, median `0.095616`

## Predictor Performance

### bounce_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.7667`, primary_closer `0.35`, primary_mae `0.018171`, avg `0.007918`, median `0.0112`
- 5d: sample `60`, primary_hit `0.6667`, primary_closer `0.35`, primary_mae `0.026626`, avg `0.009588`, median `0.011283`
- 10d: sample `60`, primary_hit `0.6833`, primary_closer `0.3333`, primary_mae `0.043401`, avg `0.013176`, median `0.013533`
- 20d: sample `60`, primary_hit `0.8667`, primary_closer `0.35`, primary_mae `0.043098`, avg `0.038074`, median `0.037133`
- 60d: sample `60`, primary_hit `0.9333`, primary_closer `0.4`, primary_mae `0.048297`, avg `0.082929`, median `0.096112`

### downside_continuation_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### trend_reversal_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.9`, primary_closer `0.45`, primary_mae `0.019014`, avg `0.017565`, median `0.021694`
- 5d: sample `20`, primary_hit `0.75`, primary_closer `0.4`, primary_mae `0.032011`, avg `0.021965`, median `0.023346`
- 10d: sample `20`, primary_hit `0.8`, primary_closer `0.45`, primary_mae `0.052149`, avg `0.03359`, median `0.036191`
- 20d: sample `20`, primary_hit `0.9`, primary_closer `0.35`, primary_mae `0.082818`, avg `0.069022`, median `0.055075`
- 60d: sample `20`, primary_hit `0.85`, primary_closer `0.45`, primary_mae `0.083734`, avg `0.110707`, median `0.134085`

### risk_expansion_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7667, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.018171, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.6667, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.026626, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.6833, 'primary_closer_than_secondary_rate': 0.3333, 'primary_mean_absolute_error': 0.043401, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.8667, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.043098, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.9333, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.048297, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.8, 'secondary_hit_rate': 0.8, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.01445, 'direction_hit_rate': 0.8}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019706, 'direction_hit_rate': 0.2}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.7667, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.018171, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6875, 'secondary_hit_rate': 0.6875, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020418, 'direction_hit_rate': 0.6875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.027972, 'direction_hit_rate': 0.6875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.6667, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.026626, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.7125, 'secondary_hit_rate': 0.7125, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.3625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.032419, 'direction_hit_rate': 0.7125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.051987, 'direction_hit_rate': 0.2875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.6833, 'primary_closer_than_secondary_rate': 0.3333, 'primary_mean_absolute_error': 0.043401, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.875, 'secondary_hit_rate': 0.875, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.35, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.035665, 'direction_hit_rate': 0.875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.062146, 'direction_hit_rate': 0.125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.8667, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.043098, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.9125, 'secondary_hit_rate': 0.9125, 'primary_vs_secondary_accuracy_spread': 0.0, 'primary_closer_than_secondary_rate': 0.4125, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046691, 'direction_hit_rate': 0.9125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.078076, 'direction_hit_rate': 0.0875}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 60, 'primary_hit_rate': 0.9333, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.048297, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `1.0`, primary_closer `0.625`, primary_mae `0.007731`, avg `0.020794`, median `0.021989`
- 5d: sample `8`, primary_hit `0.875`, primary_closer `0.5`, primary_mae `0.019054`, avg `0.023467`, median `0.026166`
- 10d: sample `8`, primary_hit `1.0`, primary_closer `0.5`, primary_mae `0.030315`, avg `0.031896`, median `0.033393`
- 20d: sample `8`, primary_hit `1.0`, primary_closer `0.5`, primary_mae `0.028046`, avg `0.059807`, median `0.069475`
- 60d: sample `8`, primary_hit `1.0`, primary_closer `0.125`, primary_mae `0.022306`, avg `0.095475`, median `0.091366`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.6875`, primary_closer `0.375`, primary_mae `0.017964`, avg `0.009907`, median `0.01387`
- 5d: sample `16`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.027573`, avg `0.015985`, median `0.017098`
- 10d: sample `16`, primary_hit `0.75`, primary_closer `0.4375`, primary_mae `0.039864`, avg `0.021407`, median `0.019404`
- 20d: sample `16`, primary_hit `0.9375`, primary_closer `0.4375`, primary_mae `0.032034`, avg `0.05685`, median `0.060676`
- 60d: sample `16`, primary_hit `1.0`, primary_closer `0.375`, primary_mae `0.022537`, avg `0.100718`, median `0.098383`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.6875`, primary_closer `0.375`, primary_mae `0.017964`, avg `0.009907`, median `0.01387`
- 5d: sample `16`, primary_hit `0.75`, primary_closer `0.375`, primary_mae `0.027573`, avg `0.015985`, median `0.017098`
- 10d: sample `16`, primary_hit `0.75`, primary_closer `0.4375`, primary_mae `0.039864`, avg `0.021407`, median `0.019404`
- 20d: sample `16`, primary_hit `0.9375`, primary_closer `0.4375`, primary_mae `0.032034`, avg `0.05685`, median `0.060676`
- 60d: sample `16`, primary_hit `1.0`, primary_closer `0.375`, primary_mae `0.022537`, avg `0.100718`, median `0.098383`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.8`, primary_closer `0.375`, primary_mae `0.018382`, avg `0.01033`, median `0.012114`
- 5d: sample `80`, primary_hit `0.6875`, primary_closer `0.3625`, primary_mae `0.027972`, avg `0.012682`, median `0.013403`
- 10d: sample `80`, primary_hit `0.7125`, primary_closer `0.3625`, primary_mae `0.045588`, avg `0.018279`, median `0.01818`
- 20d: sample `80`, primary_hit `0.875`, primary_closer `0.35`, primary_mae `0.053028`, avg `0.045811`, median `0.040403`
- 60d: sample `80`, primary_hit `0.9125`, primary_closer `0.4125`, primary_mae `0.057157`, avg `0.089873`, median `0.100659`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.8`, primary_closer `0.375`, primary_mae `0.018382`, avg `0.01033`, median `0.012114`
- 5d: sample `80`, primary_hit `0.6875`, primary_closer `0.3625`, primary_mae `0.027972`, avg `0.012682`, median `0.013403`
- 10d: sample `80`, primary_hit `0.7125`, primary_closer `0.3625`, primary_mae `0.045588`, avg `0.018279`, median `0.01818`
- 20d: sample `80`, primary_hit `0.875`, primary_closer `0.35`, primary_mae `0.053028`, avg `0.045811`, median `0.040403`
- 60d: sample `80`, primary_hit `0.9125`, primary_closer `0.4125`, primary_mae `0.057157`, avg `0.089873`, median `0.100659`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.7667`, primary_closer `0.35`, primary_mae `0.018171`, avg `0.007918`, median `0.0112`
- 5d: sample `60`, primary_hit `0.6667`, primary_closer `0.35`, primary_mae `0.026626`, avg `0.009588`, median `0.011283`
- 10d: sample `60`, primary_hit `0.6833`, primary_closer `0.3333`, primary_mae `0.043401`, avg `0.013176`, median `0.013533`
- 20d: sample `60`, primary_hit `0.8667`, primary_closer `0.35`, primary_mae `0.043098`, avg `0.038074`, median `0.037133`
- 60d: sample `60`, primary_hit `0.9333`, primary_closer `0.4`, primary_mae `0.048297`, avg `0.082929`, median `0.096112`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.9`, primary_closer `0.45`, primary_mae `0.019014`, avg `0.017565`, median `0.021694`
- 5d: sample `20`, primary_hit `0.75`, primary_closer `0.4`, primary_mae `0.032011`, avg `0.021965`, median `0.023346`
- 10d: sample `20`, primary_hit `0.8`, primary_closer `0.45`, primary_mae `0.052149`, avg `0.03359`, median `0.036191`
- 20d: sample `20`, primary_hit `0.9`, primary_closer `0.35`, primary_mae `0.082818`, avg `0.069022`, median `0.055075`
- 60d: sample `20`, primary_hit `0.85`, primary_closer `0.45`, primary_mae `0.083734`, avg `0.110707`, median `0.134085`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.8`, primary_closer `0.375`, primary_mae `0.018382`, avg `0.01033`, median `0.012114`
- 5d: sample `80`, primary_hit `0.6875`, primary_closer `0.3625`, primary_mae `0.027972`, avg `0.012682`, median `0.013403`
- 10d: sample `80`, primary_hit `0.7125`, primary_closer `0.3625`, primary_mae `0.045588`, avg `0.018279`, median `0.01818`
- 20d: sample `80`, primary_hit `0.875`, primary_closer `0.35`, primary_mae `0.053028`, avg `0.045811`, median `0.040403`
- 60d: sample `80`, primary_hit `0.9125`, primary_closer `0.4125`, primary_mae `0.057157`, avg `0.089873`, median `0.100659`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.8`, primary_closer `0.375`, primary_mae `0.018382`, avg `0.01033`, median `0.012114`
- 5d: sample `80`, primary_hit `0.6875`, primary_closer `0.3625`, primary_mae `0.027972`, avg `0.012682`, median `0.013403`
- 10d: sample `80`, primary_hit `0.7125`, primary_closer `0.3625`, primary_mae `0.045588`, avg `0.018279`, median `0.01818`
- 20d: sample `80`, primary_hit `0.875`, primary_closer `0.35`, primary_mae `0.053028`, avg `0.045811`, median `0.040403`
- 60d: sample `80`, primary_hit `0.9125`, primary_closer `0.4125`, primary_mae `0.057157`, avg `0.089873`, median `0.100659`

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
