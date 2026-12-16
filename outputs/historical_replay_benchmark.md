# Historical Replay Benchmark

Generated at: `2026-12-16T14:54:22.850458+00:00`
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
- primary_hit_rate: `0.4125`
- secondary_hit_rate: `0.5875`
- primary_vs_secondary_accuracy_spread: `-0.175`
- primary_closer_than_secondary_rate: `0.3`
- primary_mean_absolute_error: `0.026335`
- secondary_mean_absolute_error: `0.019373`
- primary_error_advantage: `-0.006962`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.425`
- secondary_hit_rate: `0.575`
- primary_vs_secondary_accuracy_spread: `-0.15`
- primary_closer_than_secondary_rate: `0.3875`
- primary_mean_absolute_error: `0.029577`
- secondary_mean_absolute_error: `0.024689`
- primary_error_advantage: `-0.004888`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.4`
- secondary_hit_rate: `0.6`
- primary_vs_secondary_accuracy_spread: `-0.2`
- primary_closer_than_secondary_rate: `0.2625`
- primary_mean_absolute_error: `0.048358`
- secondary_mean_absolute_error: `0.031252`
- primary_error_advantage: `-0.017106`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.3875`
- secondary_hit_rate: `0.6125`
- primary_vs_secondary_accuracy_spread: `-0.225`
- primary_closer_than_secondary_rate: `0.225`
- primary_mean_absolute_error: `0.075265`
- secondary_mean_absolute_error: `0.041969`
- primary_error_advantage: `-0.033296`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.1375`
- secondary_hit_rate: `0.8625`
- primary_vs_secondary_accuracy_spread: `-0.725`
- primary_closer_than_secondary_rate: `0.275`
- primary_mean_absolute_error: `0.065148`
- secondary_mean_absolute_error: `0.046822`
- primary_error_advantage: `-0.018326`
- close_call_sample_size: `0`
- close_call_primary_closer_rate: `None`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.019755`, as_primary `0`, as_primary_hit `None`, avg `0.003726`, median `0.006086`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.026149`, as_primary `0`, as_primary_hit `None`, avg `0.008431`, median `0.007017`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.032219`, as_primary `0`, as_primary_hit `None`, avg `0.008943`, median `0.006589`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.043959`, as_primary `0`, as_primary_hit `None`, avg `0.011665`, median `0.008837`
- 60d: sample `80`, direction_hit `0.8625`, path_mae `0.051218`, as_primary `0`, as_primary_hit `None`, avg `0.061225`, median `0.06847`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.021328`, as_primary `0`, as_primary_hit `None`, avg `0.003726`, median `0.006086`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.030759`, as_primary `0`, as_primary_hit `None`, avg `0.008431`, median `0.007017`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.040103`, as_primary `0`, as_primary_hit `None`, avg `0.008943`, median `0.006589`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.072066`, as_primary `0`, as_primary_hit `None`, avg `0.011665`, median `0.008837`
- 60d: sample `80`, direction_hit `0.8625`, path_mae `0.052329`, as_primary `0`, as_primary_hit `None`, avg `0.061225`, median `0.06847`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4125`, path_mae `0.026335`, as_primary `80`, as_primary_hit `0.5875`, avg `0.003726`, median `0.006086`
- 5d: sample `80`, direction_hit `0.425`, path_mae `0.029577`, as_primary `80`, as_primary_hit `0.575`, avg `0.008431`, median `0.007017`
- 10d: sample `80`, direction_hit `0.4`, path_mae `0.048358`, as_primary `80`, as_primary_hit `0.6`, avg `0.008943`, median `0.006589`
- 20d: sample `80`, direction_hit `0.3875`, path_mae `0.075265`, as_primary `80`, as_primary_hit `0.6125`, avg `0.011665`, median `0.008837`
- 60d: sample `80`, direction_hit `0.1375`, path_mae `0.065148`, as_primary `80`, as_primary_hit `0.8625`, avg `0.061225`, median `0.06847`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5875`, path_mae `0.019373`, as_primary `0`, as_primary_hit `None`, avg `0.003726`, median `0.006086`
- 5d: sample `80`, direction_hit `0.575`, path_mae `0.024689`, as_primary `0`, as_primary_hit `None`, avg `0.008431`, median `0.007017`
- 10d: sample `80`, direction_hit `0.6`, path_mae `0.031252`, as_primary `0`, as_primary_hit `None`, avg `0.008943`, median `0.006589`
- 20d: sample `80`, direction_hit `0.6125`, path_mae `0.041969`, as_primary `0`, as_primary_hit `None`, avg `0.011665`, median `0.008837`
- 60d: sample `80`, direction_hit `0.8625`, path_mae `0.046822`, as_primary `0`, as_primary_hit `None`, avg `0.061225`, median `0.06847`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.3`, primary_mae `0.026335`, avg `0.003726`, median `0.006086`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.029577`, avg `0.008431`, median `0.007017`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2625`, primary_mae `0.048358`, avg `0.008943`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.075265`, avg `0.011665`, median `0.008837`
- 60d: sample `80`, primary_hit `0.1375`, primary_closer `0.275`, primary_mae `0.065148`, avg `0.061225`, median `0.06847`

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
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.3`, primary_mae `0.026335`, avg `0.003726`, median `0.006086`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.029577`, avg `0.008431`, median `0.007017`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2625`, primary_mae `0.048358`, avg `0.008943`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.075265`, avg `0.011665`, median `0.008837`
- 60d: sample `80`, primary_hit `0.1375`, primary_closer `0.275`, primary_mae `0.065148`, avg `0.061225`, median `0.06847`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4125, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.026335, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.029577, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.2625, 'primary_mean_absolute_error': 0.048358, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.225, 'primary_mean_absolute_error': 0.075265, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.1375, 'primary_closer_than_secondary_rate': 0.275, 'primary_mean_absolute_error': 0.065148, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4125, 'secondary_hit_rate': 0.5875, 'primary_vs_secondary_accuracy_spread': -0.175, 'primary_closer_than_secondary_rate': 0.3, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.019373, 'direction_hit_rate': 0.5875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.026335, 'direction_hit_rate': 0.4125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4125, 'primary_closer_than_secondary_rate': 0.3, 'primary_mean_absolute_error': 0.026335, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.425, 'secondary_hit_rate': 0.575, 'primary_vs_secondary_accuracy_spread': -0.15, 'primary_closer_than_secondary_rate': 0.3875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.024689, 'direction_hit_rate': 0.575}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030759, 'direction_hit_rate': 0.575}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.425, 'primary_closer_than_secondary_rate': 0.3875, 'primary_mean_absolute_error': 0.029577, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4, 'secondary_hit_rate': 0.6, 'primary_vs_secondary_accuracy_spread': -0.2, 'primary_closer_than_secondary_rate': 0.2625, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.031252, 'direction_hit_rate': 0.6}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048358, 'direction_hit_rate': 0.4}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4, 'primary_closer_than_secondary_rate': 0.2625, 'primary_mean_absolute_error': 0.048358, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.3875, 'secondary_hit_rate': 0.6125, 'primary_vs_secondary_accuracy_spread': -0.225, 'primary_closer_than_secondary_rate': 0.225, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.041969, 'direction_hit_rate': 0.6125}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.075265, 'direction_hit_rate': 0.3875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.3875, 'primary_closer_than_secondary_rate': 0.225, 'primary_mean_absolute_error': 0.075265, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.1375, 'secondary_hit_rate': 0.8625, 'primary_vs_secondary_accuracy_spread': -0.725, 'primary_closer_than_secondary_rate': 0.275, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.046822, 'direction_hit_rate': 0.8625}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.065148, 'direction_hit_rate': 0.1375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.1375, 'primary_closer_than_secondary_rate': 0.275, 'primary_mean_absolute_error': 0.065148, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.020422`, avg `0.007951`, median `0.013855`
- 5d: sample `8`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.027941`, avg `0.006932`, median `0.005928`
- 10d: sample `8`, primary_hit `0.375`, primary_closer `0.125`, primary_mae `0.071597`, avg `0.017868`, median `0.018957`
- 20d: sample `8`, primary_hit `0.125`, primary_closer `0.125`, primary_mae `0.087049`, avg `0.045288`, median `0.052048`
- 60d: sample `8`, primary_hit `0.0`, primary_closer `0.375`, primary_mae `0.052102`, avg `0.094636`, median `0.077953`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.019013`, avg `0.006097`, median `0.009917`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.031984`, avg `0.009654`, median `0.014582`
- 10d: sample `16`, primary_hit `0.375`, primary_closer `0.1875`, primary_mae `0.080306`, avg `0.011001`, median `0.027354`
- 20d: sample `16`, primary_hit `0.1875`, primary_closer `0.1875`, primary_mae `0.093129`, avg `0.051368`, median `0.051703`
- 60d: sample `16`, primary_hit `0.0`, primary_closer `0.4375`, primary_mae `0.05803`, avg `0.097983`, median `0.077953`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.3125`, primary_closer `0.25`, primary_mae `0.039719`, avg `0.00764`, median `0.021289`
- 5d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.040666`, avg `0.027761`, median `0.047265`
- 10d: sample `16`, primary_hit `0.1875`, primary_closer `0.1875`, primary_mae `0.040024`, avg `0.021903`, median `0.020415`
- 20d: sample `16`, primary_hit `0.75`, primary_closer `0.1875`, primary_mae `0.084599`, avg `-0.011842`, median `-0.032025`
- 60d: sample `16`, primary_hit `0.125`, primary_closer `0.125`, primary_mae `0.118255`, avg `0.074447`, median `0.076197`

- effectiveness_question: `historical_replay_mixed_or_not_better_keep_confidence_capped`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.3`, primary_mae `0.026335`, avg `0.003726`, median `0.006086`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.029577`, avg `0.008431`, median `0.007017`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2625`, primary_mae `0.048358`, avg `0.008943`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.075265`, avg `0.011665`, median `0.008837`
- 60d: sample `80`, primary_hit `0.1375`, primary_closer `0.275`, primary_mae `0.065148`, avg `0.061225`, median `0.06847`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.3`, primary_mae `0.026335`, avg `0.003726`, median `0.006086`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.029577`, avg `0.008431`, median `0.007017`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2625`, primary_mae `0.048358`, avg `0.008943`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.075265`, avg `0.011665`, median `0.008837`
- 60d: sample `80`, primary_hit `0.1375`, primary_closer `0.275`, primary_mae `0.065148`, avg `0.061225`, median `0.06847`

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
- 3d: sample `60`, primary_hit `0.4333`, primary_closer `0.2833`, primary_mae `0.029075`, avg `0.002609`, median `0.00517`
- 5d: sample `60`, primary_hit `0.4333`, primary_closer `0.3833`, primary_mae `0.029157`, avg `0.008615`, median `0.005688`
- 10d: sample `60`, primary_hit `0.4`, primary_closer `0.2833`, primary_mae `0.039477`, avg `0.008987`, median `0.00624`
- 20d: sample `60`, primary_hit `0.4167`, primary_closer `0.2`, primary_mae `0.071217`, avg `0.003906`, median `0.006435`
- 60d: sample `60`, primary_hit `0.1667`, primary_closer `0.2`, primary_mae `0.069213`, avg `0.05324`, median `0.069353`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.3`, primary_mae `0.026335`, avg `0.003726`, median `0.006086`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.029577`, avg `0.008431`, median `0.007017`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2625`, primary_mae `0.048358`, avg `0.008943`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.075265`, avg `0.011665`, median `0.008837`
- 60d: sample `80`, primary_hit `0.1375`, primary_closer `0.275`, primary_mae `0.065148`, avg `0.061225`, median `0.06847`

### options_conflicted
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4125`, primary_closer `0.3`, primary_mae `0.026335`, avg `0.003726`, median `0.006086`
- 5d: sample `80`, primary_hit `0.425`, primary_closer `0.3875`, primary_mae `0.029577`, avg `0.008431`, median `0.007017`
- 10d: sample `80`, primary_hit `0.4`, primary_closer `0.2625`, primary_mae `0.048358`, avg `0.008943`, median `0.006589`
- 20d: sample `80`, primary_hit `0.3875`, primary_closer `0.225`, primary_mae `0.075265`, avg `0.011665`, median `0.008837`
- 60d: sample `80`, primary_hit `0.1375`, primary_closer `0.275`, primary_mae `0.065148`, avg `0.061225`, median `0.06847`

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
