# Historical Replay Benchmark

Generated at: `2026-12-01T21:59:34.535684+00:00`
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
- primary_hit_rate: `0.55`
- secondary_hit_rate: `0.45`
- primary_vs_secondary_accuracy_spread: `0.1`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.020235`
- secondary_mean_absolute_error: `0.02026`
- primary_error_advantage: `2.5e-05`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.5`
- primary_mean_absolute_error: `0.024501`
- secondary_mean_absolute_error: `0.024238`
- primary_error_advantage: `-0.000263`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.6875`
- secondary_hit_rate: `0.3125`
- primary_vs_secondary_accuracy_spread: `0.375`
- primary_closer_than_secondary_rate: `0.4`
- primary_mean_absolute_error: `0.041567`
- secondary_mean_absolute_error: `0.036245`
- primary_error_advantage: `-0.005322`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.3667`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5625`
- secondary_hit_rate: `0.4375`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.45`
- primary_mean_absolute_error: `0.072674`
- secondary_mean_absolute_error: `0.065921`
- primary_error_advantage: `-0.006753`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.4833`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.4875`
- primary_mean_absolute_error: `0.122339`
- secondary_mean_absolute_error: `0.12073`
- primary_error_advantage: `-0.001609`
- close_call_sample_size: `60`
- close_call_primary_closer_rate: `0.5333`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.019212`, as_primary `0`, as_primary_hit `None`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.023258`, as_primary `0`, as_primary_hit `None`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.033009`, as_primary `0`, as_primary_hit `None`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.052284`, as_primary `0`, as_primary_hit `None`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.100885`, as_primary `0`, as_primary_hit `None`, avg `0.004227`, median `0.002834`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.020948`, as_primary `20`, as_primary_hit `0.45`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.025903`, as_primary `20`, as_primary_hit `0.5`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.04466`, as_primary `20`, as_primary_hit `0.55`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.078283`, as_primary `20`, as_primary_hit `0.6`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.141656`, as_primary `20`, as_primary_hit `0.5`, avg `0.004227`, median `0.002834`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.575`, path_mae `0.019313`, as_primary `60`, as_primary_hit `0.4167`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.525`, path_mae `0.023731`, as_primary `60`, as_primary_hit `0.4667`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.6625`, path_mae `0.038847`, as_primary `60`, as_primary_hit `0.2667`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.072564`, as_primary `60`, as_primary_hit `0.45`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.4875`, path_mae `0.115358`, as_primary `60`, as_primary_hit `0.5167`, avg `0.004227`, median `0.002834`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.425`, path_mae `0.018927`, as_primary `0`, as_primary_hit `None`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, direction_hit `0.475`, path_mae `0.02271`, as_primary `0`, as_primary_hit `None`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, direction_hit `0.3375`, path_mae `0.030855`, as_primary `0`, as_primary_hit `None`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.048886`, as_primary `0`, as_primary_hit `None`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, direction_hit `0.5125`, path_mae `0.095231`, as_primary `0`, as_primary_hit `None`, avg `0.004227`, median `0.002834`

## Edge Status Performance

### MODERATE_EDGE
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.022387`, avg `0.001863`, median `-0.002737`
- 5d: sample `20`, primary_hit `0.5`, primary_closer `0.4`, primary_mae `0.030886`, avg `0.002984`, median `-1.3e-05`
- 10d: sample `20`, primary_hit `0.55`, primary_closer `0.4`, primary_mae `0.052652`, avg `0.007572`, median `0.001114`
- 20d: sample `20`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.076498`, avg `0.027432`, median `0.022373`
- 60d: sample `20`, primary_hit `0.5`, primary_closer `0.45`, primary_mae `0.155114`, avg `0.008182`, median `0.002771`

### RISK_WARNING
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.45`, primary_mae `0.022623`, avg `0.013606`, median `0.025164`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.5`, primary_mae `0.028169`, avg `0.014223`, median `0.018155`
- 10d: sample `20`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.044332`, avg `0.018276`, median `0.004947`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.35`, primary_mae `0.091881`, avg `0.024405`, median `0.003252`
- 60d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.184383`, avg `0.004441`, median `0.004007`

### WEAK_EDGE
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.725`, primary_closer `0.575`, primary_mae `0.017966`, avg `-0.008065`, median `-0.010064`
- 5d: sample `40`, primary_hit `0.65`, primary_closer `0.55`, primary_mae `0.019474`, avg `-0.01295`, median `-0.017944`
- 10d: sample `40`, primary_hit `0.85`, primary_closer `0.35`, primary_mae `0.034642`, avg `-0.017892`, median `-0.016722`
- 20d: sample `40`, primary_hit `0.575`, primary_closer `0.475`, primary_mae `0.061158`, avg `-0.006856`, median `-0.005132`
- 60d: sample `40`, primary_hit `0.5`, primary_closer `0.575`, primary_mae `0.07493`, avg `0.002142`, median `-0.010689`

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
- 3d: sample `80`, primary_hit `0.55`, primary_closer `0.4875`, primary_mae `0.020235`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5`, primary_mae `0.024501`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6875`, primary_closer `0.4`, primary_mae `0.041567`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5625`, primary_closer `0.45`, primary_mae `0.072674`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.122339`, avg `0.004227`, median `0.002834`

## Best Predictor By Horizon

- 3d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.020235, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.024501, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6875, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.041567, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5625, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.072674, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.122339, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.55, 'secondary_hit_rate': 0.45, 'primary_vs_secondary_accuracy_spread': 0.1, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018927, 'direction_hit_rate': 0.425}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020948, 'direction_hit_rate': 0.425}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.020235, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.5, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.02271, 'direction_hit_rate': 0.475}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.025903, 'direction_hit_rate': 0.475}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.5, 'primary_mean_absolute_error': 0.024501, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.6875, 'secondary_hit_rate': 0.3125, 'primary_vs_secondary_accuracy_spread': 0.375, 'primary_closer_than_secondary_rate': 0.4, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.030855, 'direction_hit_rate': 0.3375}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.04466, 'direction_hit_rate': 0.3375}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.6875, 'primary_closer_than_secondary_rate': 0.4, 'primary_mean_absolute_error': 0.041567, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5625, 'secondary_hit_rate': 0.4375, 'primary_vs_secondary_accuracy_spread': 0.125, 'primary_closer_than_secondary_rate': 0.45, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.048886, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.078283, 'direction_hit_rate': 0.4875}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.5625, 'primary_closer_than_secondary_rate': 0.45, 'primary_mean_absolute_error': 0.072674, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.4875, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.095231, 'direction_hit_rate': 0.5125}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.141656, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'risk_expansion_predictor', 'sample_size': 80, 'primary_hit_rate': 0.4875, 'primary_closer_than_secondary_rate': 0.4875, 'primary_mean_absolute_error': 0.122339, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.026213`, avg `0.002435`, median `-0.007445`
- 5d: sample `8`, primary_hit `0.375`, primary_closer `0.25`, primary_mae `0.034182`, avg `0.003928`, median `-0.005203`
- 10d: sample `8`, primary_hit `0.5`, primary_closer `0.25`, primary_mae `0.058062`, avg `0.004578`, median `-0.013146`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.375`, primary_mae `0.089588`, avg `0.011746`, median `-0.008081`
- 60d: sample `8`, primary_hit `0.375`, primary_closer `0.375`, primary_mae `0.186636`, avg `-0.024977`, median `-0.05826`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.022071`, avg `-0.000472`, median `-0.002737`
- 5d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.031379`, avg `-0.001834`, median `-0.004222`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.3125`, primary_mae `0.05333`, avg `-0.000908`, median `-0.009306`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.4375`, primary_mae `0.082055`, avg `0.01928`, median `0.007474`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.4375`, primary_mae `0.170973`, avg `-0.013385`, median `-0.030359`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.023401`, avg `0.016219`, median `0.028008`
- 5d: sample `16`, primary_hit `0.3125`, primary_closer `0.5625`, primary_mae `0.031198`, avg `0.014758`, median `0.028092`
- 10d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.048234`, avg `0.023653`, median `0.013886`
- 20d: sample `16`, primary_hit `0.4375`, primary_closer `0.3125`, primary_mae `0.098443`, avg `0.02937`, median `0.017568`
- 60d: sample `16`, primary_hit `0.4375`, primary_closer `0.375`, primary_mae `0.191838`, avg `0.015074`, median `0.033689`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.55`, primary_closer `0.4875`, primary_mae `0.020235`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5`, primary_mae `0.024501`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6875`, primary_closer `0.4`, primary_mae `0.041567`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5625`, primary_closer `0.45`, primary_mae `0.072674`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.122339`, avg `0.004227`, median `0.002834`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.55`, primary_closer `0.4875`, primary_mae `0.020235`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5`, primary_mae `0.024501`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6875`, primary_closer `0.4`, primary_mae `0.041567`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5625`, primary_closer `0.45`, primary_mae `0.072674`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.122339`, avg `0.004227`, median `0.002834`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `60`
- 3d: sample `60`, primary_hit `0.6333`, primary_closer `0.5`, primary_mae `0.019439`, avg `-0.004756`, median `-0.008299`
- 5d: sample `60`, primary_hit `0.6`, primary_closer `0.5`, primary_mae `0.023278`, avg `-0.007639`, median `-0.006942`
- 10d: sample `60`, primary_hit `0.75`, primary_closer `0.3667`, primary_mae `0.040645`, avg `-0.009404`, median `-0.016078`
- 20d: sample `60`, primary_hit `0.5833`, primary_closer `0.4833`, primary_mae `0.066271`, avg `0.004573`, median `-0.001364`
- 60d: sample `60`, primary_hit `0.5`, primary_closer `0.5333`, primary_mae `0.101658`, avg `0.004155`, median `-0.000696`

### breadth_conflicted
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.3`, primary_closer `0.45`, primary_mae `0.022623`, avg `0.013606`, median `0.025164`
- 5d: sample `20`, primary_hit `0.3`, primary_closer `0.5`, primary_mae `0.028169`, avg `0.014223`, median `0.018155`
- 10d: sample `20`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.044332`, avg `0.018276`, median `0.004947`
- 20d: sample `20`, primary_hit `0.5`, primary_closer `0.35`, primary_mae `0.091881`, avg `0.024405`, median `0.003252`
- 60d: sample `20`, primary_hit `0.45`, primary_closer `0.35`, primary_mae `0.184383`, avg `0.004441`, median `0.004007`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.55`, primary_closer `0.4875`, primary_mae `0.020235`, avg `-0.000166`, median `-0.005938`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5`, primary_mae `0.024501`, avg `-0.002173`, median `-0.004011`
- 10d: sample `80`, primary_hit `0.6875`, primary_closer `0.4`, primary_mae `0.041567`, avg `-0.002484`, median `-0.014285`
- 20d: sample `80`, primary_hit `0.5625`, primary_closer `0.45`, primary_mae `0.072674`, avg `0.009531`, median `-0.001364`
- 60d: sample `80`, primary_hit `0.4875`, primary_closer `0.4875`, primary_mae `0.122339`, avg `0.004227`, median `0.002834`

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
