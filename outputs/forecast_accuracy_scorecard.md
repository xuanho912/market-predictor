# Forecast Accuracy Scorecard

Generated at: `2026-12-10T11:15:02.642929+00:00`

## Sample Counts

- total_forecasts: `504`
- raw_forecast_rows: `504`
- deduped_legacy_rows: `0`
- pending_forecasts: `240`
- completed_1d: `500`
- completed_3d: `492`
- completed_5d: `484`
- completed_10d: `464`
- completed_20d: `424`
- completed_60d: `264`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `500`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.268`
- primary_path_mean_absolute_error: `0.011418`
- primary_path_median_absolute_error: `0.009055`
- secondary_scenario_hit_rate: `0.328`
- primary_vs_secondary_accuracy_spread: `-0.06`
- primary_closer_than_secondary_rate: `0.368`
- close_call_primary_closer_rate: `0.3427`

### 3d
- completed_count: `492`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2805`
- primary_path_mean_absolute_error: `0.019235`
- primary_path_median_absolute_error: `0.014606`
- secondary_scenario_hit_rate: `0.3069`
- primary_vs_secondary_accuracy_spread: `-0.0264`
- primary_closer_than_secondary_rate: `0.3902`
- close_call_primary_closer_rate: `0.4327`

### 5d
- completed_count: `484`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2624`
- primary_path_mean_absolute_error: `0.026086`
- primary_path_median_absolute_error: `0.020323`
- secondary_scenario_hit_rate: `0.2955`
- primary_vs_secondary_accuracy_spread: `-0.0331`
- primary_closer_than_secondary_rate: `0.3719`
- close_call_primary_closer_rate: `0.3849`

### 10d
- completed_count: `464`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.278`
- primary_path_mean_absolute_error: `0.034669`
- primary_path_median_absolute_error: `0.028866`
- secondary_scenario_hit_rate: `0.3082`
- primary_vs_secondary_accuracy_spread: `-0.0302`
- primary_closer_than_secondary_rate: `0.3621`
- close_call_primary_closer_rate: `0.3435`

### 20d
- completed_count: `424`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2453`
- primary_path_mean_absolute_error: `0.057585`
- primary_path_median_absolute_error: `0.054137`
- secondary_scenario_hit_rate: `0.2759`
- primary_vs_secondary_accuracy_spread: `-0.0307`
- primary_closer_than_secondary_rate: `0.3844`
- close_call_primary_closer_rate: `0.3955`

### 60d
- completed_count: `264`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2727`
- primary_path_mean_absolute_error: `0.078425`
- primary_path_median_absolute_error: `0.070011`
- secondary_scenario_hit_rate: `0.2045`
- primary_vs_secondary_accuracy_spread: `0.0682`
- primary_closer_than_secondary_rate: `0.4583`
- close_call_primary_closer_rate: `0.4901`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
