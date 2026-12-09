# Historical Replay Benchmark

Generated at: `2026-12-09T12:51:48.302439+00:00`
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
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.021691`
- secondary_mean_absolute_error: `0.019936`
- primary_error_advantage: `-0.001755`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.023958`
- secondary_mean_absolute_error: `0.022528`
- primary_error_advantage: `-0.00143`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.475`
- primary_mean_absolute_error: `0.032422`
- secondary_mean_absolute_error: `0.031759`
- primary_error_advantage: `-0.000663`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.375`
- primary_mean_absolute_error: `0.074754`
- secondary_mean_absolute_error: `0.053282`
- primary_error_advantage: `-0.021472`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.3625`
- secondary_hit_rate: `0.6375`
- primary_vs_secondary_accuracy_spread: `-0.275`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.102586`
- secondary_mean_absolute_error: `0.080548`
- primary_error_advantage: `-0.022038`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.019849`, as_primary `0`, as_primary_hit `None`, avg `-0.002414`, median `-0.004889`
- 5d: sample `80`, direction_hit `0.4875`, path_mae `0.022009`, as_primary `0`, as_primary_hit `None`, avg `-0.002215`, median `-0.0034`
- 10d: sample `80`, direction_hit `0.4875`, path_mae `0.030164`, as_primary `0`, as_primary_hit `None`, avg `0.003068`, median `-0.002237`
- 20d: sample `80`, direction_hit `0.575`, path_mae `0.04666`, as_primary `0`, as_primary_hit `None`, avg `0.013513`, median `0.022182`
- 60d: sample `80`, direction_hit `0.6375`, path_mae `0.080747`, as_primary `0`, as_primary_hit `None`, avg `0.032157`, median `0.051408`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.021456`, as_primary `0`, as_primary_hit `None`, avg `-0.002414`, median `-0.004889`
- 5d: sample `80`, direction_hit `0.4875`, path_mae `0.023667`, as_primary `0`, as_primary_hit `None`, avg `-0.002215`, median `-0.0034`
- 10d: sample `80`, direction_hit `0.4875`, path_mae `0.037746`, as_primary `0`, as_primary_hit `None`, avg `0.003068`, median `-0.002237`
- 20d: sample `80`, direction_hit `0.575`, path_mae `0.069057`, as_primary `0`, as_primary_hit `None`, avg `0.013513`, median `0.022182`
- 60d: sample `80`, direction_hit `0.6375`, path_mae `0.098861`, as_primary `0`, as_primary_hit `None`, avg `0.032157`, median `0.051408`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.021691`, as_primary `80`, as_primary_hit `0.425`, avg `-0.002414`, median `-0.004889`
- 5d: sample `80`, direction_hit `0.5125`, path_mae `0.023958`, as_primary `80`, as_primary_hit `0.4875`, avg `-0.002215`, median `-0.0034`
- 10d: sample `80`, direction_hit `0.5125`, path_mae `0.032422`, as_primary `80`, as_primary_hit `0.4875`, avg `0.003068`, median `-0.002237`
- 20d: sample `80`, direction_hit `0.425`, path_mae `0.074754`, as_primary `80`, as_primary_hit `0.575`, avg `0.013513`, median `0.022182`
- 60d: sample `80`, direction_hit `0.3625`, path_mae `0.102586`, as_primary `80`, as_primary_hit `0.6375`, avg `0.032157`, median `0.051408`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.019385`, as_primary `0`, as_primary_hit `None`, avg `-0.002414`, median `-0.004889`
- 5d: sample `80`, direction_hit `0.4875`, path_mae `0.021638`, as_primary `0`, as_primary_hit `None`, avg `-0.002215`, median `-0.0034`
- 10d: sample `80`, direction_hit `0.4875`, path_mae `0.028386`, as_primary `0`, as_primary_hit `None`, avg `0.003068`, median `-0.002237`
- 20d: sample `80`, direction_hit `0.575`, path_mae `0.046463`, as_primary `0`, as_primary_hit `None`, avg `0.013513`, median `0.022182`
- 60d: sample `80`, direction_hit `0.6375`, path_mae `0.075257`, as_primary `0`, as_primary_hit `None`, avg `0.032157`, median `0.051408`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.45`, primary_mae `0.021691`, avg `-0.002414`, median `-0.004889`
- 5d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.023958`, avg `-0.002215`, median `-0.0034`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.032422`, avg `0.003068`, median `-0.002237`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.375`, primary_mae `0.074754`, avg `0.013513`, median `0.022182`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.4`, primary_mae `0.102586`, avg `0.032157`, median `0.051408`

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
- 3d: sample `20`, primary_hit `0.65`, primary_closer `0.5`, primary_mae `0.027213`, avg `-0.00471`, median `-0.010508`
- 5d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.032082`, avg `0.006403`, median `0.003836`
- 10d: sample `20`, primary_hit `0.35`, primary_closer `0.4`, primary_mae `0.041385`, avg `0.022956`, median `0.021179`
- 20d: sample `20`, primary_hit `0.55`, primary_closer `0.3`, primary_mae `0.091376`, avg `-0.001832`, median `-0.020035`
- 60d: sample `20`, primary_hit `0.7`, primary_closer `0.6`, primary_mae `0.105357`, avg `-0.017435`, median `-0.066621`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.55`, primary_closer `0.4333`, primary_mae `0.019851`, avg `-0.001649`, median `-0.002206`
- 5d: sample `60`, primary_hit `0.5333`, primary_closer `0.4833`, primary_mae `0.02125`, avg `-0.005088`, median `-0.005659`
- 10d: sample `60`, primary_hit `0.5667`, primary_closer `0.5`, primary_mae `0.029435`, avg `-0.003562`, median `-0.006475`
- 20d: sample `60`, primary_hit `0.3833`, primary_closer `0.4`, primary_mae `0.069214`, avg `0.018628`, median `0.028999`
- 60d: sample `60`, primary_hit `0.25`, primary_closer `0.3333`, primary_mae `0.101663`, avg `0.048688`, median `0.059055`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.4333, 'primary_mean_absolute_error': 0.019851, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5333, 'primary_closer_than_secondary_rate': 0.4833, 'primary_mean_absolute_error': 0.02125, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5667, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.029435, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.3833, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.069214, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.3333, 'primary_mean_absolute_error': 0.101663, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019385, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021691, 'direction_hit_rate': 0.575}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.4333, 'primary_mean_absolute_error': 0.019851, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.021638, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.023958, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5333, 'primary_closer_than_secondary_rate': 0.4833, 'primary_mean_absolute_error': 0.02125, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.475, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.028386, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.037746, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.5667, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.029435, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046463, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.074754, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.3833, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.069214, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3625, 'secondary_hit_rate': 0.6375, 'primary_vs_secondary_accuracy_spread': -0.275, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.075257, 'direction_hit_rate': 0.6375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.102586, 'direction_hit_rate': 0.3625}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 60, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.3333, 'primary_mean_absolute_error': 0.101663, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.016686`, avg `-0.013534`, median `-0.01401`
- 5d: sample `8`, primary_hit `0.875`, primary_closer `0.875`, primary_mae `0.014567`, avg `-0.023761`, median `-0.022596`
- 10d: sample `8`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.013956`, avg `-0.007321`, median `-0.008236`
- 20d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.058156`, avg `0.016663`, median `-0.005394`
- 60d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.078181`, avg `0.032989`, median `0.003168`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.4375`, primary_mae `0.018775`, avg `-0.002305`, median `0.001049`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.5`, primary_mae `0.01977`, avg `-0.006368`, median `-0.008522`
- 10d: sample `16`, primary_hit `0.625`, primary_closer `0.5625`, primary_mae `0.021248`, avg `-0.00102`, median `-0.005954`
- 20d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.066893`, avg `0.022418`, median `0.020895`
- 60d: sample `16`, primary_hit `0.3125`, primary_closer `0.4375`, primary_mae `0.102119`, avg `0.058406`, median `0.099675`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.75`, primary_closer `0.625`, primary_mae `0.023043`, avg `-0.012762`, median `-0.019841`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.02447`, avg `-0.003859`, median `-0.008877`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.4375`, primary_mae `0.034219`, avg `0.015156`, median `0.015305`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.3125`, primary_mae `0.093015`, avg `-0.000798`, median `-0.020035`
- 60d: sample `16`, primary_hit `0.625`, primary_closer `0.5`, primary_mae `0.112115`, avg `0.009866`, median `-0.034736`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.45`, primary_mae `0.021691`, avg `-0.002414`, median `-0.004889`
- 5d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.023958`, avg `-0.002215`, median `-0.0034`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.032422`, avg `0.003068`, median `-0.002237`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.375`, primary_mae `0.074754`, avg `0.013513`, median `0.022182`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.4`, primary_mae `0.102586`, avg `0.032157`, median `0.051408`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.45`, primary_mae `0.021691`, avg `-0.002414`, median `-0.004889`
- 5d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.023958`, avg `-0.002215`, median `-0.0034`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.032422`, avg `0.003068`, median `-0.002237`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.375`, primary_mae `0.074754`, avg `0.013513`, median `0.022182`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.4`, primary_mae `0.102586`, avg `0.032157`, median `0.051408`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.55`, primary_closer `0.475`, primary_mae `0.017285`, avg `-0.002995`, median `-0.002206`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.525`, primary_mae `0.018257`, avg `-0.007837`, median `-0.010937`
- 10d: sample `40`, primary_hit `0.6`, primary_closer `0.575`, primary_mae `0.024458`, avg `-0.00729`, median `-0.008146`
- 20d: sample `40`, primary_hit `0.375`, primary_closer `0.45`, primary_mae `0.058281`, avg `0.017961`, median `0.022224`
- 60d: sample `40`, primary_hit `0.3`, primary_closer `0.4`, primary_mae `0.088558`, avg `0.042403`, median `0.052147`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.6`, primary_closer `0.425`, primary_mae `0.026097`, avg `-0.001833`, median `-0.00732`
- 5d: sample `40`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.029659`, avg `0.003407`, median `0.002033`
- 10d: sample `40`, primary_hit `0.425`, primary_closer `0.375`, primary_mae `0.040386`, avg `0.013425`, median `0.008526`
- 20d: sample `40`, primary_hit `0.475`, primary_closer `0.3`, primary_mae `0.091228`, avg `0.009064`, median `0.021406`
- 60d: sample `40`, primary_hit `0.425`, primary_closer `0.4`, primary_mae `0.116614`, avg `0.021911`, median `0.031563`

### options_confirmed
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.45`, primary_mae `0.021691`, avg `-0.002414`, median `-0.004889`
- 5d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.023958`, avg `-0.002215`, median `-0.0034`
- 10d: sample `80`, primary_hit `0.5125`, primary_closer `0.475`, primary_mae `0.032422`, avg `0.003068`, median `-0.002237`
- 20d: sample `80`, primary_hit `0.425`, primary_closer `0.375`, primary_mae `0.074754`, avg `0.013513`, median `0.022182`
- 60d: sample `80`, primary_hit `0.3625`, primary_closer `0.4`, primary_mae `0.102586`, avg `0.032157`, median `0.051408`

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
