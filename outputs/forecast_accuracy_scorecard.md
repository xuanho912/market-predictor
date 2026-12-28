# Forecast Accuracy Scorecard

Generated at: `2026-12-28T22:31:48.832525+00:00`

## Sample Counts

- total_forecasts: `544`
- raw_forecast_rows: `544`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `540`
- completed_3d: `532`
- completed_5d: `524`
- completed_10d: `508`
- completed_20d: `472`
- completed_60d: `312`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `540`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2667`
- primary_path_mean_absolute_error: `0.011646`
- primary_path_median_absolute_error: `0.009204`
- secondary_scenario_hit_rate: `0.3296`
- primary_vs_secondary_accuracy_spread: `-0.063`
- primary_closer_than_secondary_rate: `0.3685`
- close_call_primary_closer_rate: `0.3496`

### 3d
- completed_count: `532`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2914`
- primary_path_mean_absolute_error: `0.01968`
- primary_path_median_absolute_error: `0.014896`
- secondary_scenario_hit_rate: `0.3008`
- primary_vs_secondary_accuracy_spread: `-0.0094`
- primary_closer_than_secondary_rate: `0.3966`
- close_call_primary_closer_rate: `0.4427`

### 5d
- completed_count: `524`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2748`
- primary_path_mean_absolute_error: `0.026956`
- primary_path_median_absolute_error: `0.021857`
- secondary_scenario_hit_rate: `0.2901`
- primary_vs_secondary_accuracy_spread: `-0.0153`
- primary_closer_than_secondary_rate: `0.3817`
- close_call_primary_closer_rate: `0.3937`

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
- completed_count: `472`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2606`
- primary_path_mean_absolute_error: `0.059775`
- primary_path_median_absolute_error: `0.054073`
- secondary_scenario_hit_rate: `0.2754`
- primary_vs_secondary_accuracy_spread: `-0.0148`
- primary_closer_than_secondary_rate: `0.3856`
- close_call_primary_closer_rate: `0.3922`

### 60d
- completed_count: `312`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3429`
- primary_path_mean_absolute_error: `0.079632`
- primary_path_median_absolute_error: `0.067427`
- secondary_scenario_hit_rate: `0.1955`
- primary_vs_secondary_accuracy_spread: `0.1474`
- primary_closer_than_secondary_rate: `0.5064`
- close_call_primary_closer_rate: `0.5088`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
