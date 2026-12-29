# Historical Replay Benchmark

Generated at: `2026-12-29T20:01:56.053027+00:00`
Validation type: `historical_replay`
Status: `research_evaluation_only_not_forward_validation`
Sample size: `80`
Historical replay grade: `PROMISING`
Overfit warning: `{'level': 'low', 'reasons': [], 'rule': 'If historical replay is mixed and forward samples are insufficient, keep confidence capped and avoid adding new data blindly.'}`

> Historical replay is only a research benchmark. It is not forward validation and does not confirm alpha.

## Core Questions

- primary_scenario_beats_secondary: `yes_historical_replay`
- moderate_or_strong_edge_beats_no_edge: `insufficient_comparison_samples`
- signal_confirmation_high_samples_more_accurate: `historical_replay_supportive_but_not_forward_validated`
- data_enhancement_improves_prediction_quality: `historical_replay_available_compare_bucket_metrics_but_forward_validation_required`
- forward_validation_required: `yes_daily_forward_validation_remains_decisive`

## Primary vs Secondary Scenario

### 3d
- sample_size: `80`
- primary_hit_rate: `0.4875`
- secondary_hit_rate: `0.5125`
- primary_vs_secondary_accuracy_spread: `-0.025`
- primary_closer_than_secondary_rate: `0.55`
- primary_mean_absolute_error: `0.016765`
- secondary_mean_absolute_error: `0.016488`
- primary_error_advantage: `-0.000277`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.6`

### 5d
- sample_size: `80`
- primary_hit_rate: `0.525`
- secondary_hit_rate: `0.475`
- primary_vs_secondary_accuracy_spread: `0.05`
- primary_closer_than_secondary_rate: `0.5375`
- primary_mean_absolute_error: `0.020967`
- secondary_mean_absolute_error: `0.024239`
- primary_error_advantage: `0.003272`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.45`

### 10d
- sample_size: `80`
- primary_hit_rate: `0.45`
- secondary_hit_rate: `0.55`
- primary_vs_secondary_accuracy_spread: `-0.1`
- primary_closer_than_secondary_rate: `0.425`
- primary_mean_absolute_error: `0.031919`
- secondary_mean_absolute_error: `0.029783`
- primary_error_advantage: `-0.002136`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.35`

### 20d
- sample_size: `80`
- primary_hit_rate: `0.5375`
- secondary_hit_rate: `0.4625`
- primary_vs_secondary_accuracy_spread: `0.075`
- primary_closer_than_secondary_rate: `0.6125`
- primary_mean_absolute_error: `0.069315`
- secondary_mean_absolute_error: `0.076001`
- primary_error_advantage: `0.006686`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.65`

### 60d
- sample_size: `80`
- primary_hit_rate: `0.5125`
- secondary_hit_rate: `0.4875`
- primary_vs_secondary_accuracy_spread: `0.025`
- primary_closer_than_secondary_rate: `0.525`
- primary_mean_absolute_error: `0.100514`
- secondary_mean_absolute_error: `0.095018`
- primary_error_advantage: `-0.005496`
- close_call_sample_size: `20`
- close_call_primary_closer_rate: `0.65`

## Scenario Type Performance

### base_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5375`, path_mae `0.015675`, as_primary `0`, as_primary_hit `None`, avg `-0.001562`, median `0.000726`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.018201`, as_primary `0`, as_primary_hit `None`, avg `-0.00577`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.3`, path_mae `0.021867`, as_primary `0`, as_primary_hit `None`, avg `-0.008551`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.042089`, as_primary `0`, as_primary_hit `None`, avg `-0.006649`, median `-0.000995`
- 60d: sample `80`, direction_hit `0.5375`, path_mae `0.072514`, as_primary `0`, as_primary_hit `None`, avg `-0.006126`, median `0.005519`

### bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5375`, path_mae `0.014942`, as_primary `40`, as_primary_hit `0.525`, avg `-0.001562`, median `0.000726`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.022673`, as_primary `40`, as_primary_hit `0.475`, avg `-0.00577`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.3`, path_mae `0.03227`, as_primary `40`, as_primary_hit `0.25`, avg `-0.008551`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.070452`, as_primary `40`, as_primary_hit `0.525`, avg `-0.006649`, median `-0.000995`
- 60d: sample `80`, direction_hit `0.5375`, path_mae `0.091267`, as_primary `40`, as_primary_hit `0.55`, avg `-0.006126`, median `0.005519`

### failed_bounce_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.4625`, path_mae `0.018312`, as_primary `40`, as_primary_hit `0.55`, avg `-0.001562`, median `0.000726`
- 5d: sample `80`, direction_hit `0.55`, path_mae `0.022533`, as_primary `40`, as_primary_hit `0.425`, avg `-0.00577`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.7`, path_mae `0.029433`, as_primary `40`, as_primary_hit `0.35`, avg `-0.008551`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.5125`, path_mae `0.074865`, as_primary `40`, as_primary_hit `0.45`, avg `-0.006649`, median `-0.000995`
- 60d: sample `80`, direction_hit `0.4625`, path_mae `0.104265`, as_primary `40`, as_primary_hit `0.525`, avg `-0.006126`, median `0.005519`

### analog_average_path
- sample_size: `80`
- 3d: sample `80`, direction_hit `0.5375`, path_mae `0.014746`, as_primary `0`, as_primary_hit `None`, avg `-0.001562`, median `0.000726`
- 5d: sample `80`, direction_hit `0.45`, path_mae `0.017028`, as_primary `0`, as_primary_hit `None`, avg `-0.00577`, median `-0.002989`
- 10d: sample `80`, direction_hit `0.3`, path_mae `0.020528`, as_primary `0`, as_primary_hit `None`, avg `-0.008551`, median `-0.013365`
- 20d: sample `80`, direction_hit `0.4875`, path_mae `0.040519`, as_primary `0`, as_primary_hit `None`, avg `-0.006649`, median `-0.000995`
- 60d: sample `80`, direction_hit `0.5375`, path_mae `0.069728`, as_primary `0`, as_primary_hit `None`, avg `-0.006126`, median `0.005519`

## Edge Status Performance

### RISK_WARNING
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.55`, primary_mae `0.016765`, avg `-0.001562`, median `0.000726`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.020967`, avg `-0.00577`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.031919`, avg `-0.008551`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.6125`, primary_mae `0.069315`, avg `-0.006649`, median `-0.000995`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.525`, primary_mae `0.100514`, avg `-0.006126`, median `0.005519`

## Predictor Performance

### bounce_predictor
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.525`, primary_closer `0.65`, primary_mae `0.015261`, avg `-0.003238`, median `0.000402`
- 5d: sample `40`, primary_hit `0.475`, primary_closer `0.525`, primary_mae `0.014352`, avg `-0.006871`, median `-0.002483`
- 10d: sample `40`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.025549`, avg `-0.007804`, median `-0.013365`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.65`, primary_mae `0.05217`, avg `-9e-06`, median `0.003942`
- 60d: sample `40`, primary_hit `0.55`, primary_closer `0.575`, primary_mae `0.082258`, avg `0.006781`, median `0.005352`

### downside_continuation_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.25`, primary_mae `0.019264`, avg `-0.002171`, median `0.000726`
- 5d: sample `20`, primary_hit `0.65`, primary_closer `0.4`, primary_mae `0.027007`, avg `-0.007659`, median `-0.004222`
- 10d: sample `20`, primary_hit `0.85`, primary_closer `0.55`, primary_mae `0.02688`, avg `-0.024175`, median `-0.028388`
- 20d: sample `20`, primary_hit `0.75`, primary_closer `0.6`, primary_mae `0.073789`, avg `-0.042658`, median `-0.048843`
- 60d: sample `20`, primary_hit `0.7`, primary_closer `0.7`, primary_mae `0.087563`, avg `-0.051755`, median `-0.072213`

### trend_reversal_predictor
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### risk_expansion_predictor
- sample_size: `20`
- 3d: sample `20`, primary_hit `0.45`, primary_closer `0.65`, primary_mae `0.017274`, avg `0.002397`, median `0.003841`
- 5d: sample `20`, primary_hit `0.5`, primary_closer `0.7`, primary_mae `0.028158`, avg `-0.00168`, median `-0.000777`
- 10d: sample `20`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.0497`, avg `0.005581`, median `0.006069`
- 20d: sample `20`, primary_hit `0.35`, primary_closer `0.55`, primary_mae `0.099131`, avg `0.016081`, median `0.013206`
- 60d: sample `20`, primary_hit `0.25`, primary_closer `0.25`, primary_mae `0.149978`, avg `0.013687`, median `0.034003`

## Best Predictor By Horizon

- 3d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.015261, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 5d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.014352, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 10d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.025549, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 20d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.05217, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`
- 60d: `{'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.082258, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}`

## Horizon Performance

- 3d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.4875, 'secondary_hit_rate': 0.5125, 'primary_vs_secondary_accuracy_spread': -0.025, 'primary_closer_than_secondary_rate': 0.55, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.014746, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.018312, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.015261, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 5d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.525, 'secondary_hit_rate': 0.475, 'primary_vs_secondary_accuracy_spread': 0.05, 'primary_closer_than_secondary_rate': 0.5375, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.017028, 'direction_hit_rate': 0.45}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.022673, 'direction_hit_rate': 0.45}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.475, 'primary_closer_than_secondary_rate': 0.525, 'primary_mean_absolute_error': 0.014352, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 10d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.45, 'secondary_hit_rate': 0.55, 'primary_vs_secondary_accuracy_spread': -0.1, 'primary_closer_than_secondary_rate': 0.425, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.020528, 'direction_hit_rate': 0.3}, 'worst_scenario_type': {'scenario': 'bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.03227, 'direction_hit_rate': 0.3}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.25, 'primary_closer_than_secondary_rate': 0.35, 'primary_mean_absolute_error': 0.025549, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 20d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5375, 'secondary_hit_rate': 0.4625, 'primary_vs_secondary_accuracy_spread': 0.075, 'primary_closer_than_secondary_rate': 0.6125, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.040519, 'direction_hit_rate': 0.4875}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.074865, 'direction_hit_rate': 0.5125}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.525, 'primary_closer_than_secondary_rate': 0.65, 'primary_mean_absolute_error': 0.05217, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`
- 60d: `{'sample_size': 80, 'sample_gate': 'moderate_evidence', 'primary_hit_rate': 0.5125, 'secondary_hit_rate': 0.4875, 'primary_vs_secondary_accuracy_spread': 0.025, 'primary_closer_than_secondary_rate': 0.525, 'best_scenario_type': {'scenario': 'analog_average_path', 'sample_size': 80, 'path_mean_absolute_error': 0.069728, 'direction_hit_rate': 0.5375}, 'worst_scenario_type': {'scenario': 'failed_bounce_path', 'sample_size': 80, 'path_mean_absolute_error': 0.104265, 'direction_hit_rate': 0.4625}, 'best_predictor': {'predictor': 'bounce_predictor', 'sample_size': 40, 'primary_hit_rate': 0.55, 'primary_closer_than_secondary_rate': 0.575, 'primary_mean_absolute_error': 0.082258, 'selection_method': 'lowest primary path error, tie-broken by hit rate and primary-vs-secondary closeness'}}`

## Signal Confirmation Effectiveness

### top_10
- sample_size: `8`
- 3d: sample `8`, primary_hit `0.5`, primary_closer `0.75`, primary_mae `0.013381`, avg `-0.004613`, median `-0.003912`
- 5d: sample `8`, primary_hit `0.375`, primary_closer `0.625`, primary_mae `0.012445`, avg `-0.009485`, median `-0.008736`
- 10d: sample `8`, primary_hit `0.25`, primary_closer `0.375`, primary_mae `0.024161`, avg `-0.008571`, median `-0.013277`
- 20d: sample `8`, primary_hit `0.5`, primary_closer `0.625`, primary_mae `0.059704`, avg `0.004735`, median `0.005646`
- 60d: sample `8`, primary_hit `0.625`, primary_closer `0.625`, primary_mae `0.09396`, avg `0.016515`, median `0.033628`

### top_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.4375`, primary_closer `0.6875`, primary_mae `0.017625`, avg `-0.007188`, median `-0.009708`
- 5d: sample `16`, primary_hit `0.375`, primary_closer `0.5625`, primary_mae `0.021224`, avg `-0.010942`, median `-0.009012`
- 10d: sample `16`, primary_hit `0.25`, primary_closer `0.3125`, primary_mae `0.030401`, avg `-0.006076`, median `-0.013277`
- 20d: sample `16`, primary_hit `0.5625`, primary_closer `0.625`, primary_mae `0.064309`, avg `0.0018`, median `0.007211`
- 60d: sample `16`, primary_hit `0.5`, primary_closer `0.5`, primary_mae `0.112229`, avg `-0.003467`, median `-0.009359`

### bottom_20
- sample_size: `16`
- 3d: sample `16`, primary_hit `0.5`, primary_closer `0.3125`, primary_mae `0.018702`, avg `-0.003441`, median `0.000272`
- 5d: sample `16`, primary_hit `0.6875`, primary_closer `0.5`, primary_mae `0.025612`, avg `-0.010239`, median `-0.007371`
- 10d: sample `16`, primary_hit `0.8125`, primary_closer `0.625`, primary_mae `0.026567`, avg `-0.025482`, median `-0.029544`
- 20d: sample `16`, primary_hit `0.6875`, primary_closer `0.625`, primary_mae `0.072216`, avg `-0.04531`, median `-0.050417`
- 60d: sample `16`, primary_hit `0.75`, primary_closer `0.75`, primary_mae `0.085966`, avg `-0.052048`, median `-0.072213`

- effectiveness_question: `historical_replay_supportive_but_not_forward_validated`

## Data Completeness / Evidence Buckets

### high_data_completeness
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.55`, primary_mae `0.016765`, avg `-0.001562`, median `0.000726`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.020967`, avg `-0.00577`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.031919`, avg `-0.008551`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.6125`, primary_mae `0.069315`, avg `-0.006649`, median `-0.000995`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.525`, primary_mae `0.100514`, avg `-0.006126`, median `0.005519`

### low_data_completeness
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### fred_available
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.55`, primary_mae `0.016765`, avg `-0.001562`, median `0.000726`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.020967`, avg `-0.00577`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.031919`, avg `-0.008551`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.6125`, primary_mae `0.069315`, avg `-0.006649`, median `-0.000995`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.525`, primary_mae `0.100514`, avg `-0.006126`, median `0.005519`

### fred_missing
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### breadth_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.525`, primary_closer `0.65`, primary_mae `0.015261`, avg `-0.003238`, median `0.000402`
- 5d: sample `40`, primary_hit `0.475`, primary_closer `0.525`, primary_mae `0.014352`, avg `-0.006871`, median `-0.002483`
- 10d: sample `40`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.025549`, avg `-0.007804`, median `-0.013365`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.65`, primary_mae `0.05217`, avg `-9e-06`, median `0.003942`
- 60d: sample `40`, primary_hit `0.55`, primary_closer `0.575`, primary_mae `0.082258`, avg `0.006781`, median `0.005352`

### breadth_conflicted
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.45`, primary_closer `0.45`, primary_mae `0.018269`, avg `0.000113`, median `0.001423`
- 5d: sample `40`, primary_hit `0.575`, primary_closer `0.55`, primary_mae `0.027583`, avg `-0.004669`, median `-0.003518`
- 10d: sample `40`, primary_hit `0.65`, primary_closer `0.5`, primary_mae `0.03829`, avg `-0.009297`, median `-0.013362`
- 20d: sample `40`, primary_hit `0.55`, primary_closer `0.575`, primary_mae `0.08646`, avg `-0.013289`, median `-0.00268`
- 60d: sample `40`, primary_hit `0.475`, primary_closer `0.475`, primary_mae `0.11877`, avg `-0.019034`, median `0.012278`

### options_confirmed
- sample_size: `80`
- 3d: sample `80`, primary_hit `0.4875`, primary_closer `0.55`, primary_mae `0.016765`, avg `-0.001562`, median `0.000726`
- 5d: sample `80`, primary_hit `0.525`, primary_closer `0.5375`, primary_mae `0.020967`, avg `-0.00577`, median `-0.002989`
- 10d: sample `80`, primary_hit `0.45`, primary_closer `0.425`, primary_mae `0.031919`, avg `-0.008551`, median `-0.013365`
- 20d: sample `80`, primary_hit `0.5375`, primary_closer `0.6125`, primary_mae `0.069315`, avg `-0.006649`, median `-0.000995`
- 60d: sample `80`, primary_hit `0.5125`, primary_closer `0.525`, primary_mae `0.100514`, avg `-0.006126`, median `0.005519`

### options_conflicted
- sample_size: `0`
- 3d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 5d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 10d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 20d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`
- 60d: sample `0`, primary_hit `None`, primary_closer `None`, primary_mae `None`, avg `None`, median `None`

### flow_confirmed
- sample_size: `40`
- 3d: sample `40`, primary_hit `0.525`, primary_closer `0.65`, primary_mae `0.015261`, avg `-0.003238`, median `0.000402`
- 5d: sample `40`, primary_hit `0.475`, primary_closer `0.525`, primary_mae `0.014352`, avg `-0.006871`, median `-0.002483`
- 10d: sample `40`, primary_hit `0.25`, primary_closer `0.35`, primary_mae `0.025549`, avg `-0.007804`, median `-0.013365`
- 20d: sample `40`, primary_hit `0.525`, primary_closer `0.65`, primary_mae `0.05217`, avg `-9e-06`, median `0.003942`
- 60d: sample `40`, primary_hit `0.55`, primary_closer `0.575`, primary_mae `0.082258`, avg `0.006781`, median `0.005352`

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
