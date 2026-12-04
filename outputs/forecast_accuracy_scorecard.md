# Forecast Accuracy Scorecard

Generated at: `2026-12-04T04:50:10.995963+00:00`

## Sample Counts

- total_forecasts: `488`
- raw_forecast_rows: `488`
- deduped_legacy_rows: `0`
- pending_forecasts: `240`
- completed_1d: `484`
- completed_3d: `476`
- completed_5d: `468`
- completed_10d: `448`
- completed_20d: `408`
- completed_60d: `248`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `484`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2686`
- primary_path_mean_absolute_error: `0.011487`
- primary_path_median_absolute_error: `0.00912`
- secondary_scenario_hit_rate: `0.3306`
- primary_vs_secondary_accuracy_spread: `-0.062`
- primary_closer_than_secondary_rate: `0.3719`
- close_call_primary_closer_rate: `0.3473`

### 3d
- completed_count: `476`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2689`
- primary_path_mean_absolute_error: `0.019415`
- primary_path_median_absolute_error: `0.015278`
- secondary_scenario_hit_rate: `0.3109`
- primary_vs_secondary_accuracy_spread: `-0.042`
- primary_closer_than_secondary_rate: `0.3782`
- close_call_primary_closer_rate: `0.4231`

### 5d
- completed_count: `468`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2628`
- primary_path_mean_absolute_error: `0.026427`
- primary_path_median_absolute_error: `0.020493`
- secondary_scenario_hit_rate: `0.297`
- primary_vs_secondary_accuracy_spread: `-0.0342`
- primary_closer_than_secondary_rate: `0.3654`
- close_call_primary_closer_rate: `0.3783`

### 10d
- completed_count: `448`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2812`
- primary_path_mean_absolute_error: `0.034051`
- primary_path_median_absolute_error: `0.028799`
- secondary_scenario_hit_rate: `0.3125`
- primary_vs_secondary_accuracy_spread: `-0.0312`
- primary_closer_than_secondary_rate: `0.3661`
- close_call_primary_closer_rate: `0.345`

### 20d
- completed_count: `408`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2353`
- primary_path_mean_absolute_error: `0.057162`
- primary_path_median_absolute_error: `0.054137`
- secondary_scenario_hit_rate: `0.2745`
- primary_vs_secondary_accuracy_spread: `-0.0392`
- primary_closer_than_secondary_rate: `0.3799`
- close_call_primary_closer_rate: `0.3953`

### 60d
- completed_count: `248`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2419`
- primary_path_mean_absolute_error: `0.079756`
- primary_path_median_absolute_error: `0.070011`
- secondary_scenario_hit_rate: `0.2177`
- primary_vs_secondary_accuracy_spread: `0.0242`
- primary_closer_than_secondary_rate: `0.4395`
- close_call_primary_closer_rate: `0.4867`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
