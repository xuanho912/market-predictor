# Forecast Accuracy Scorecard

Generated at: `2026-12-08T07:57:08.411149+00:00`

## Sample Counts

- total_forecasts: `496`
- raw_forecast_rows: `496`
- deduped_legacy_rows: `0`
- pending_forecasts: `240`
- completed_1d: `492`
- completed_3d: `484`
- completed_5d: `476`
- completed_10d: `456`
- completed_20d: `416`
- completed_60d: `256`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `492`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2724`
- primary_path_mean_absolute_error: `0.011428`
- primary_path_median_absolute_error: `0.009055`
- secondary_scenario_hit_rate: `0.3272`
- primary_vs_secondary_accuracy_spread: `-0.0549`
- primary_closer_than_secondary_rate: `0.374`
- close_call_primary_closer_rate: `0.3469`

### 3d
- completed_count: `484`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2769`
- primary_path_mean_absolute_error: `0.019364`
- primary_path_median_absolute_error: `0.015018`
- secondary_scenario_hit_rate: `0.3079`
- primary_vs_secondary_accuracy_spread: `-0.031`
- primary_closer_than_secondary_rate: `0.3843`
- close_call_primary_closer_rate: `0.4268`

### 5d
- completed_count: `476`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2626`
- primary_path_mean_absolute_error: `0.026202`
- primary_path_median_absolute_error: `0.0204`
- secondary_scenario_hit_rate: `0.2941`
- primary_vs_secondary_accuracy_spread: `-0.0315`
- primary_closer_than_secondary_rate: `0.3676`
- close_call_primary_closer_rate: `0.3803`

### 10d
- completed_count: `456`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2785`
- primary_path_mean_absolute_error: `0.034999`
- primary_path_median_absolute_error: `0.029143`
- secondary_scenario_hit_rate: `0.3092`
- primary_vs_secondary_accuracy_spread: `-0.0307`
- primary_closer_than_secondary_rate: `0.3618`
- close_call_primary_closer_rate: `0.345`

### 20d
- completed_count: `416`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.238`
- primary_path_mean_absolute_error: `0.057836`
- primary_path_median_absolute_error: `0.054226`
- secondary_scenario_hit_rate: `0.274`
- primary_vs_secondary_accuracy_spread: `-0.0361`
- primary_closer_than_secondary_rate: `0.3798`
- close_call_primary_closer_rate: `0.3953`

### 60d
- completed_count: `256`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2578`
- primary_path_mean_absolute_error: `0.079206`
- primary_path_median_absolute_error: `0.070011`
- secondary_scenario_hit_rate: `0.2109`
- primary_vs_secondary_accuracy_spread: `0.0469`
- primary_closer_than_secondary_rate: `0.4492`
- close_call_primary_closer_rate: `0.4901`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
