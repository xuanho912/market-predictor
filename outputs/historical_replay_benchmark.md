# Historical Replay Benchmark

Generated at: `2026-12-02T10:57:29.167395+00:00`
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
- primary_hit_rate: `0.575`
- secondary_hit_rate: `0.425`
- primary_vs_secondary_accuracy_spread: `0.15`
- primary_closer_than_secondary_rate: `0.525`
- primary_mean_absolute_error: `0.020227`
- secondary_mean_absolute_error: `0.020853`
- primary_error_advantage: `0.000626`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.55`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.023731`
- secondary_mean_absolute_error: `0.025008`
- primary_error_advantage: `0.001277`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.6`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.6625`
- secondary_hit_rate: `0.3375`
- primary_vs_secondary_accuracy_spread: `0.325`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.038847`
- secondary_mean_absolute_error: `0.038964`
- primary_error_advantage: `0.000117`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.6`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.072564`
- secondary_mean_absolute_error: `0.066031`
- primary_error_advantage: `-0.006533`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.5`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.5125`
- primary_mean_absolute_error: `0.115358`
- secondary_mean_absolute_error: `0.127712`
- primary_error_advantage: `0.012354`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.55`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.018804`, as_primary `0`, as_primary_hit `None`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.023258`, as_primary `0`, as_primary_hit `None`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.033009`, as_primary `0`, as_primary_hit `None`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.052284`, as_primary `0`, as_primary_hit `None`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.100885`, as_primary `0`, as_primary_hit `None`, avg `0.004227`, median `0.002834`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.020585`, as_primary `0`, as_primary_hit `None`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.025903`, as_primary `0`, as_primary_hit `None`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.04466`, as_primary `0`, as_primary_hit `None`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.078283`, as_primary `0`, as_primary_hit `None`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.141656`, as_primary `0`, as_primary_hit `None`, avg `0.004227`, median `0.002834`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.020227`, as_primary `80`, as_primary_hit `0.425`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.023731`, as_primary `80`, as_primary_hit `0.475`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.6625`, path_mae `0.038847`, as_primary `80`, as_primary_hit `0.3375`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.072564`, as_primary `80`, as_primary_hit `0.4875`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.115358`, as_primary `80`, as_primary_hit `0.5125`, avg `0.004227`, median `0.002834`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.01883`, as_primary `0`, as_primary_hit `None`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.02271`, as_primary `0`, as_primary_hit `None`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.030855`, as_primary `0`, as_primary_hit `None`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.048886`, as_primary `0`, as_primary_hit `None`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.095231`, as_primary `0`, as_primary_hit `None`, avg `0.004227`, median `0.002834`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.525`, primary_mae `0.020227`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.55`, primary_mae `0.023731`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.45`, primary_mae `0.038847`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.45`, primary_mae `0.072564`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.5125`, primary_mae `0.115358`, avg `0.004227`, median `0.002834`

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
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.525`, primary_mae `0.020227`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.55`, primary_mae `0.023731`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.45`, primary_mae `0.038847`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.45`, primary_mae `0.072564`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.5125`, primary_mae `0.115358`, avg `0.004227`, median `0.002834`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.020227, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.023731, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6625, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.038847, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.072564, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.5125, 'primary_mean_absolute_error': 0.115358, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.575, 'secondary_hit_rate': 0.425, 'primary_vs_secondary_accuracy_spread': 0.15, 'primary_closer_than_secondary_rate': 0.525, 'best_scenario_type': {'scenario': 'base_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018804, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020585, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.575, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.020227, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02271, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025903, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.55, 'primary_mean_absolute_error': 0.023731, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6625, 'secondary_hit_rate': 0.3375, 'primary_vs_secondary_accuracy_spread': 0.325, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030855, 'direction_hit_rate': 0.3375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.04466, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6625, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.038847, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048886, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.078283, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5125, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.072564, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.5125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.095231, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.141656, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.5125, 'primary_mean_absolute_error': 0.115358, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.021887`, avg `0.002435`, median `-0.007445`
- 5d: sample `8`, primary_hit `0.625`, primary_closer `0.75`, primary_mae `0.025486`, avg `0.003928`, median `-0.005203`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.037579`, avg `0.004578`, median `-0.013146`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.060309`, avg `0.011746`, median `-0.008081`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.108684`, avg `-0.024977`, median `-0.05826`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.018587`, avg `-0.000472`, median `-0.002737`
- 5d: sample `16`, primary_hit `0.5625`, primary_closer `0.6875`, primary_mae `0.02455`, avg `-0.001834`, median `-0.004222`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.6875`, primary_mae `0.033689`, avg `-0.000908`, median `-0.009306`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.5625`, primary_mae `0.06707`, avg `0.01928`, median `0.007474`
- 60d: sample `16`, primary_hit `0.5625`, primary_closer `0.5625`, primary_mae `0.112669`, avg `-0.013385`, median `-0.030359`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.024449`, avg `0.016219`, median `0.028008`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.5625`, primary_mae `0.031198`, avg `0.014758`, median `0.028092`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.048234`, avg `0.023653`, median `0.013886`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.098443`, avg `0.02937`, median `0.017568`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.375`, primary_mae `0.191838`, avg `0.015074`, median `0.033689`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.525`, primary_mae `0.020227`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.55`, primary_mae `0.023731`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.45`, primary_mae `0.038847`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.45`, primary_mae `0.072564`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.5125`, primary_mae `0.115358`, avg `0.004227`, median `0.002834`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.525`, primary_mae `0.020227`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.55`, primary_mae `0.023731`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.45`, primary_mae `0.038847`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.45`, primary_mae `0.072564`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.5125`, primary_mae `0.115358`, avg `0.004227`, median `0.002834`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.6667`, primary_closer `0.55`, primary_mae `0.019289`, avg `-0.004756`, median `-0.008299`
- 5d: sample `60`, primary_hit `0.6`, primary_closer `0.5667`, primary_mae `0.022252`, avg `-0.007639`, median `-0.006942`
- 10d: sample `60`, primary_hit `0.7167`, primary_closer `0.4333`, primary_mae `0.037019`, avg `-0.009404`, median `-0.016078`
- 20d: sample `60`, primary_hit `0.5167`, primary_closer `0.4833`, primary_mae `0.066125`, avg `0.004573`, median `-0.001364`
- 60d: sample `60`, primary_hit `0.5`, primary_closer `0.5667`, primary_mae `0.09235`, avg `0.004155`, median `-0.000696`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.45`, primary_mae `0.023042`, avg `0.013606`, median `0.025164`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.5`, primary_mae `0.028169`, avg `0.014223`, median `0.018155`
- 10d: sample `20`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.044332`, avg `0.018276`, median `0.004947`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.35`, primary_mae `0.091881`, avg `0.024405`, median `0.003252`
- 60d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.184383`, avg `0.004441`, median `0.004007`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.575`, primary_closer `0.525`, primary_mae `0.020227`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.55`, primary_mae `0.023731`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6625`, primary_closer `0.45`, primary_mae `0.038847`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5125`, primary_closer `0.45`, primary_mae `0.072564`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.5125`, primary_mae `0.115358`, avg `0.004227`, median `0.002834`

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
