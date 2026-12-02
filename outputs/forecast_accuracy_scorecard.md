# Forecast Accuracy Scorecard

Generated at: `2026-12-02T16:18:00.416107+00:00`

## Sample Counts

- total_forecasts: `480`
- raw_forecast_rows: `480`
- deduped_legacy_rows: `0`
- pending_forecasts: `240`
- completed_1d: `476`
- completed_3d: `468`
- completed_5d: `460`
- completed_10d: `440`
- completed_20d: `400`
- completed_60d: `240`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `476`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2689`
- primary_path_mean_absolute_error: `0.01159`
- primary_path_median_absolute_error: `0.009306`
- secondary_scenario_hit_rate: `0.3298`
- primary_vs_secondary_accuracy_spread: `-0.0609`
- primary_closer_than_secondary_rate: `0.3718`
- close_call_primary_closer_rate: `0.3462`

### 3d
- completed_count: `468`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2735`
- primary_path_mean_absolute_error: `0.019262`
- primary_path_median_absolute_error: `0.015018`
- secondary_scenario_hit_rate: `0.3056`
- primary_vs_secondary_accuracy_spread: `-0.0321`
- primary_closer_than_secondary_rate: `0.3846`
- close_call_primary_closer_rate: `0.4304`

### 5d
- completed_count: `460`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2674`
- primary_path_mean_absolute_error: `0.026069`
- primary_path_median_absolute_error: `0.020323`
- secondary_scenario_hit_rate: `0.2978`
- primary_vs_secondary_accuracy_spread: `-0.0304`
- primary_closer_than_secondary_rate: `0.3696`
- close_call_primary_closer_rate: `0.3799`

### 10d
- completed_count: `440`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2864`
- primary_path_mean_absolute_error: `0.034035`
- primary_path_median_absolute_error: `0.028628`
- secondary_scenario_hit_rate: `0.3068`
- primary_vs_secondary_accuracy_spread: `-0.0205`
- primary_closer_than_secondary_rate: `0.3727`
- close_call_primary_closer_rate: `0.345`

### 20d
- completed_count: `400`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.23`
- primary_path_mean_absolute_error: `0.057265`
- primary_path_median_absolute_error: `0.054226`
- secondary_scenario_hit_rate: `0.27`
- primary_vs_secondary_accuracy_spread: `-0.04`
- primary_closer_than_secondary_rate: `0.3775`
- close_call_primary_closer_rate: `0.3952`

### 60d
- completed_count: `240`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2208`
- primary_path_mean_absolute_error: `0.080894`
- primary_path_median_absolute_error: `0.071055`
- secondary_scenario_hit_rate: `0.225`
- primary_vs_secondary_accuracy_spread: `-0.0042`
- primary_closer_than_secondary_rate: `0.4208`
- close_call_primary_closer_rate: `0.4762`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
