# Forecast Accuracy Scorecard

Generated at: `2026-12-23T07:38:48.930638+00:00`

## Sample Counts

- total_forecasts: `532`
- raw_forecast_rows: `532`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `528`
- completed_3d: `520`
- completed_5d: `512`
- completed_10d: `500`
- completed_20d: `460`
- completed_60d: `300`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `528`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.267`
- primary_path_mean_absolute_error: `0.011712`
- primary_path_median_absolute_error: `0.009306`
- secondary_scenario_hit_rate: `0.3295`
- primary_vs_secondary_accuracy_spread: `-0.0625`
- primary_closer_than_secondary_rate: `0.3636`
- close_call_primary_closer_rate: `0.345`

### 3d
- completed_count: `520`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2885`
- primary_path_mean_absolute_error: `0.019826`
- primary_path_median_absolute_error: `0.015195`
- secondary_scenario_hit_rate: `0.3019`
- primary_vs_secondary_accuracy_spread: `-0.0135`
- primary_closer_than_secondary_rate: `0.3942`
- close_call_primary_closer_rate: `0.4348`

### 5d
- completed_count: `512`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2773`
- primary_path_mean_absolute_error: `0.026638`
- primary_path_median_absolute_error: `0.020975`
- secondary_scenario_hit_rate: `0.2871`
- primary_vs_secondary_accuracy_spread: `-0.0098`
- primary_closer_than_secondary_rate: `0.3848`
- close_call_primary_closer_rate: `0.3984`

### 10d
- completed_count: `500`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.306`
- primary_path_mean_absolute_error: `0.034044`
- primary_path_median_absolute_error: `0.028396`
- secondary_scenario_hit_rate: `0.296`
- primary_vs_secondary_accuracy_spread: `0.01`
- primary_closer_than_secondary_rate: `0.39`
- close_call_primary_closer_rate: `0.379`

### 20d
- completed_count: `460`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.263`
- primary_path_mean_absolute_error: `0.059204`
- primary_path_median_absolute_error: `0.054029`
- secondary_scenario_hit_rate: `0.2761`
- primary_vs_secondary_accuracy_spread: `-0.013`
- primary_closer_than_secondary_rate: `0.3913`
- close_call_primary_closer_rate: `0.3974`

### 60d
- completed_count: `300`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3267`
- primary_path_mean_absolute_error: `0.079361`
- primary_path_median_absolute_error: `0.06856`
- secondary_scenario_hit_rate: `0.2`
- primary_vs_secondary_accuracy_spread: `0.1267`
- primary_closer_than_secondary_rate: `0.4933`
- close_call_primary_closer_rate: `0.5089`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
