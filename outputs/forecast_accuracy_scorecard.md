# Forecast Accuracy Scorecard

Generated at: `2026-12-24T03:01:46.115758+00:00`

## Sample Counts

- total_forecasts: `536`
- raw_forecast_rows: `536`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `532`
- completed_3d: `524`
- completed_5d: `516`
- completed_10d: `504`
- completed_20d: `464`
- completed_60d: `304`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `532`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2688`
- primary_path_mean_absolute_error: `0.011737`
- primary_path_median_absolute_error: `0.009388`
- secondary_scenario_hit_rate: `0.3308`
- primary_vs_secondary_accuracy_spread: `-0.062`
- primary_closer_than_secondary_rate: `0.3647`
- close_call_primary_closer_rate: `0.3473`

### 3d
- completed_count: `524`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2863`
- primary_path_mean_absolute_error: `0.019781`
- primary_path_median_absolute_error: `0.015018`
- secondary_scenario_hit_rate: `0.3053`
- primary_vs_secondary_accuracy_spread: `-0.0191`
- primary_closer_than_secondary_rate: `0.3912`
- close_call_primary_closer_rate: `0.4331`

### 5d
- completed_count: `516`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2771`
- primary_path_mean_absolute_error: `0.026886`
- primary_path_median_absolute_error: `0.021313`
- secondary_scenario_hit_rate: `0.2849`
- primary_vs_secondary_accuracy_spread: `-0.0078`
- primary_closer_than_secondary_rate: `0.3857`
- close_call_primary_closer_rate: `0.3984`

### 10d
- completed_count: `504`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3056`
- primary_path_mean_absolute_error: `0.033992`
- primary_path_median_absolute_error: `0.028313`
- secondary_scenario_hit_rate: `0.2937`
- primary_vs_secondary_accuracy_spread: `0.0119`
- primary_closer_than_secondary_rate: `0.3889`
- close_call_primary_closer_rate: `0.3785`

### 20d
- completed_count: `464`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2629`
- primary_path_mean_absolute_error: `0.059227`
- primary_path_median_absolute_error: `0.053986`
- secondary_scenario_hit_rate: `0.2759`
- primary_vs_secondary_accuracy_spread: `-0.0129`
- primary_closer_than_secondary_rate: `0.3901`
- close_call_primary_closer_rate: `0.3957`

### 60d
- completed_count: `304`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3355`
- primary_path_mean_absolute_error: `0.079216`
- primary_path_median_absolute_error: `0.067427`
- secondary_scenario_hit_rate: `0.1974`
- primary_vs_secondary_accuracy_spread: `0.1382`
- primary_closer_than_secondary_rate: `0.5`
- close_call_primary_closer_rate: `0.5089`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
