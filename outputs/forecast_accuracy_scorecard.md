# Forecast Accuracy Scorecard

Generated at: `2026-12-22T02:53:29.567850+00:00`

## Sample Counts

- total_forecasts: `528`
- raw_forecast_rows: `528`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `524`
- completed_3d: `516`
- completed_5d: `508`
- completed_10d: `496`
- completed_20d: `456`
- completed_60d: `296`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `524`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2672`
- primary_path_mean_absolute_error: `0.011753`
- primary_path_median_absolute_error: `0.009388`
- secondary_scenario_hit_rate: `0.3302`
- primary_vs_secondary_accuracy_spread: `-0.063`
- primary_closer_than_secondary_rate: `0.3626`
- close_call_primary_closer_rate: `0.3425`

### 3d
- completed_count: `516`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2907`
- primary_path_mean_absolute_error: `0.019843`
- primary_path_median_absolute_error: `0.015195`
- secondary_scenario_hit_rate: `0.2984`
- primary_vs_secondary_accuracy_spread: `-0.0078`
- primary_closer_than_secondary_rate: `0.3973`
- close_call_primary_closer_rate: `0.4382`

### 5d
- completed_count: `508`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2795`
- primary_path_mean_absolute_error: `0.02635`
- primary_path_median_absolute_error: `0.020665`
- secondary_scenario_hit_rate: `0.2874`
- primary_vs_secondary_accuracy_spread: `-0.0079`
- primary_closer_than_secondary_rate: `0.3878`
- close_call_primary_closer_rate: `0.3984`

### 10d
- completed_count: `496`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3044`
- primary_path_mean_absolute_error: `0.03419`
- primary_path_median_absolute_error: `0.028495`
- secondary_scenario_hit_rate: `0.2984`
- primary_vs_secondary_accuracy_spread: `0.006`
- primary_closer_than_secondary_rate: `0.3891`
- close_call_primary_closer_rate: `0.379`

### 20d
- completed_count: `456`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2654`
- primary_path_mean_absolute_error: `0.059291`
- primary_path_median_absolute_error: `0.054073`
- secondary_scenario_hit_rate: `0.2719`
- primary_vs_secondary_accuracy_spread: `-0.0066`
- primary_closer_than_secondary_rate: `0.3947`
- close_call_primary_closer_rate: `0.3974`

### 60d
- completed_count: `296`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3277`
- primary_path_mean_absolute_error: `0.078353`
- primary_path_median_absolute_error: `0.067313`
- secondary_scenario_hit_rate: `0.2027`
- primary_vs_secondary_accuracy_spread: `0.125`
- primary_closer_than_secondary_rate: `0.4932`
- close_call_primary_closer_rate: `0.506`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
