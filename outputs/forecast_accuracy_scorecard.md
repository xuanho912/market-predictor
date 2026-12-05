# Forecast Accuracy Scorecard

Generated at: `2026-12-05T20:33:14.626638+00:00`

## Sample Counts

- total_forecasts: `492`
- raw_forecast_rows: `492`
- deduped_legacy_rows: `0`
- pending_forecasts: `240`
- completed_1d: `488`
- completed_3d: `480`
- completed_5d: `472`
- completed_10d: `452`
- completed_20d: `412`
- completed_60d: `252`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `488`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2705`
- primary_path_mean_absolute_error: `0.011472`
- primary_path_median_absolute_error: `0.009117`
- secondary_scenario_hit_rate: `0.3279`
- primary_vs_secondary_accuracy_spread: `-0.0574`
- primary_closer_than_secondary_rate: `0.373`
- close_call_primary_closer_rate: `0.3471`

### 3d
- completed_count: `480`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2708`
- primary_path_mean_absolute_error: `0.019386`
- primary_path_median_absolute_error: `0.015195`
- secondary_scenario_hit_rate: `0.3104`
- primary_vs_secondary_accuracy_spread: `-0.0396`
- primary_closer_than_secondary_rate: `0.3792`
- close_call_primary_closer_rate: `0.4219`

### 5d
- completed_count: `472`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2606`
- primary_path_mean_absolute_error: `0.026375`
- primary_path_median_absolute_error: `0.020493`
- secondary_scenario_hit_rate: `0.2966`
- primary_vs_secondary_accuracy_spread: `-0.036`
- primary_closer_than_secondary_rate: `0.3623`
- close_call_primary_closer_rate: `0.375`

### 10d
- completed_count: `452`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.281`
- primary_path_mean_absolute_error: `0.034122`
- primary_path_median_absolute_error: `0.028866`
- secondary_scenario_hit_rate: `0.3119`
- primary_vs_secondary_accuracy_spread: `-0.031`
- primary_closer_than_secondary_rate: `0.365`
- close_call_primary_closer_rate: `0.345`

### 20d
- completed_count: `412`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2354`
- primary_path_mean_absolute_error: `0.057709`
- primary_path_median_absolute_error: `0.054226`
- secondary_scenario_hit_rate: `0.2743`
- primary_vs_secondary_accuracy_spread: `-0.0388`
- primary_closer_than_secondary_rate: `0.3786`
- close_call_primary_closer_rate: `0.3953`

### 60d
- completed_count: `252`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.25`
- primary_path_mean_absolute_error: `0.079413`
- primary_path_median_absolute_error: `0.070011`
- secondary_scenario_hit_rate: `0.2143`
- primary_vs_secondary_accuracy_spread: `0.0357`
- primary_closer_than_secondary_rate: `0.4444`
- close_call_primary_closer_rate: `0.4867`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
