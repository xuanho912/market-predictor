# Forecast Accuracy Scorecard

Generated at: `2026-12-01T09:28:19.011907+00:00`

## Sample Counts

- total_forecasts: `476`
- raw_forecast_rows: `476`
- deduped_legacy_rows: `0`
- pending_forecasts: `240`
- completed_1d: `472`
- completed_3d: `464`
- completed_5d: `456`
- completed_10d: `436`
- completed_20d: `396`
- completed_60d: `236`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `472`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2712`
- primary_path_mean_absolute_error: `0.011571`
- primary_path_median_absolute_error: `0.009204`
- secondary_scenario_hit_rate: `0.3263`
- primary_vs_secondary_accuracy_spread: `-0.0551`
- primary_closer_than_secondary_rate: `0.375`
- close_call_primary_closer_rate: `0.3491`

### 3d
- completed_count: `464`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2759`
- primary_path_mean_absolute_error: `0.018957`
- primary_path_median_absolute_error: `0.014814`
- secondary_scenario_hit_rate: `0.3082`
- primary_vs_secondary_accuracy_spread: `-0.0323`
- primary_closer_than_secondary_rate: `0.3879`
- close_call_primary_closer_rate: `0.4304`

### 5d
- completed_count: `456`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2697`
- primary_path_mean_absolute_error: `0.025985`
- primary_path_median_absolute_error: `0.020263`
- secondary_scenario_hit_rate: `0.2982`
- primary_vs_secondary_accuracy_spread: `-0.0285`
- primary_closer_than_secondary_rate: `0.3728`
- close_call_primary_closer_rate: `0.3799`

### 10d
- completed_count: `436`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2867`
- primary_path_mean_absolute_error: `0.034137`
- primary_path_median_absolute_error: `0.028628`
- secondary_scenario_hit_rate: `0.3096`
- primary_vs_secondary_accuracy_spread: `-0.0229`
- primary_closer_than_secondary_rate: `0.3716`
- close_call_primary_closer_rate: `0.3407`

### 20d
- completed_count: `396`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2247`
- primary_path_mean_absolute_error: `0.057649`
- primary_path_median_absolute_error: `0.054275`
- secondary_scenario_hit_rate: `0.2702`
- primary_vs_secondary_accuracy_spread: `-0.0455`
- primary_closer_than_secondary_rate: `0.3737`
- close_call_primary_closer_rate: `0.3894`

### 60d
- completed_count: `236`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2076`
- primary_path_mean_absolute_error: `0.081458`
- primary_path_median_absolute_error: `0.072083`
- secondary_scenario_hit_rate: `0.2288`
- primary_vs_secondary_accuracy_spread: `-0.0212`
- primary_closer_than_secondary_rate: `0.411`
- close_call_primary_closer_rate: `0.4726`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
