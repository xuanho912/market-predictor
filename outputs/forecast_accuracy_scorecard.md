# Forecast Accuracy Scorecard

Generated at: `2026-12-30T19:35:58.603158+00:00`

## Sample Counts

- total_forecasts: `548`
- raw_forecast_rows: `548`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `544`
- completed_3d: `536`
- completed_5d: `528`
- completed_10d: `508`
- completed_20d: `476`
- completed_60d: `316`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `544`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2684`
- primary_path_mean_absolute_error: `0.011591`
- primary_path_median_absolute_error: `0.00912`
- secondary_scenario_hit_rate: `0.329`
- primary_vs_secondary_accuracy_spread: `-0.0607`
- primary_closer_than_secondary_rate: `0.3713`
- close_call_primary_closer_rate: `0.3521`

### 3d
- completed_count: `536`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2892`
- primary_path_mean_absolute_error: `0.019602`
- primary_path_median_absolute_error: `0.014814`
- secondary_scenario_hit_rate: `0.3022`
- primary_vs_secondary_accuracy_spread: `-0.0131`
- primary_closer_than_secondary_rate: `0.3974`
- close_call_primary_closer_rate: `0.4432`

### 5d
- completed_count: `528`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2765`
- primary_path_mean_absolute_error: `0.026825`
- primary_path_median_absolute_error: `0.021717`
- secondary_scenario_hit_rate: `0.2879`
- primary_vs_secondary_accuracy_spread: `-0.0114`
- primary_closer_than_secondary_rate: `0.3864`
- close_call_primary_closer_rate: `0.4031`

### 10d
- completed_count: `508`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3031`
- primary_path_mean_absolute_error: `0.034185`
- primary_path_median_absolute_error: `0.028396`
- secondary_scenario_hit_rate: `0.2933`
- primary_vs_secondary_accuracy_spread: `0.0098`
- primary_closer_than_secondary_rate: `0.3858`
- close_call_primary_closer_rate: `0.3785`

### 20d
- completed_count: `476`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2584`
- primary_path_mean_absolute_error: `0.05965`
- primary_path_median_absolute_error: `0.054029`
- secondary_scenario_hit_rate: `0.2752`
- primary_vs_secondary_accuracy_spread: `-0.0168`
- primary_closer_than_secondary_rate: `0.3887`
- close_call_primary_closer_rate: `0.3974`

### 60d
- completed_count: `316`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3513`
- primary_path_mean_absolute_error: `0.079461`
- primary_path_median_absolute_error: `0.067427`
- secondary_scenario_hit_rate: `0.193`
- primary_vs_secondary_accuracy_spread: `0.1582`
- primary_closer_than_secondary_rate: `0.5127`
- close_call_primary_closer_rate: `0.5088`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
