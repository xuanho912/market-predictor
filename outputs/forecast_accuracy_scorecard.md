# Forecast Accuracy Scorecard

Generated at: `2026-12-17T02:22:22.347206+00:00`

## Sample Counts

- total_forecasts: `516`
- raw_forecast_rows: `516`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `512`
- completed_3d: `508`
- completed_5d: `504`
- completed_10d: `484`
- completed_20d: `444`
- completed_60d: `284`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `512`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2695`
- primary_path_mean_absolute_error: `0.011623`
- primary_path_median_absolute_error: `0.009204`
- secondary_scenario_hit_rate: `0.3242`
- primary_vs_secondary_accuracy_spread: `-0.0547`
- primary_closer_than_secondary_rate: `0.3672`
- close_call_primary_closer_rate: `0.3466`

### 3d
- completed_count: `508`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2913`
- primary_path_mean_absolute_error: `0.019244`
- primary_path_median_absolute_error: `0.014606`
- secondary_scenario_hit_rate: `0.3031`
- primary_vs_secondary_accuracy_spread: `-0.0118`
- primary_closer_than_secondary_rate: `0.3996`
- close_call_primary_closer_rate: `0.4382`

### 5d
- completed_count: `504`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2817`
- primary_path_mean_absolute_error: `0.026261`
- primary_path_median_absolute_error: `0.020622`
- secondary_scenario_hit_rate: `0.2877`
- primary_vs_secondary_accuracy_spread: `-0.006`
- primary_closer_than_secondary_rate: `0.3889`
- close_call_primary_closer_rate: `0.3984`

### 10d
- completed_count: `484`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2996`
- primary_path_mean_absolute_error: `0.03451`
- primary_path_median_absolute_error: `0.028866`
- secondary_scenario_hit_rate: `0.3037`
- primary_vs_secondary_accuracy_spread: `-0.0041`
- primary_closer_than_secondary_rate: `0.3802`
- close_call_primary_closer_rate: `0.3598`

### 20d
- completed_count: `444`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.259`
- primary_path_mean_absolute_error: `0.058624`
- primary_path_median_absolute_error: `0.054226`
- secondary_scenario_hit_rate: `0.2725`
- primary_vs_secondary_accuracy_spread: `-0.0135`
- primary_closer_than_secondary_rate: `0.3919`
- close_call_primary_closer_rate: `0.3974`

### 60d
- completed_count: `284`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3063`
- primary_path_mean_absolute_error: `0.078675`
- primary_path_median_absolute_error: `0.070011`
- secondary_scenario_hit_rate: `0.2042`
- primary_vs_secondary_accuracy_spread: `0.1021`
- primary_closer_than_secondary_rate: `0.4789`
- close_call_primary_closer_rate: `0.4969`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
