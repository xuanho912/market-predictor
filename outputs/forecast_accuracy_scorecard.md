# Forecast Accuracy Scorecard

Generated at: `2026-12-18T02:03:52.696465+00:00`

## Sample Counts

- total_forecasts: `520`
- raw_forecast_rows: `520`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `516`
- completed_3d: `508`
- completed_5d: `504`
- completed_10d: `488`
- completed_20d: `448`
- completed_60d: `288`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `516`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2713`
- primary_path_mean_absolute_error: `0.011777`
- primary_path_median_absolute_error: `0.009388`
- secondary_scenario_hit_rate: `0.3217`
- primary_vs_secondary_accuracy_spread: `-0.0504`
- primary_closer_than_secondary_rate: `0.3682`
- close_call_primary_closer_rate: `0.3466`

### 3d
- completed_count: `508`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2913`
- primary_path_mean_absolute_error: `0.019244`
- primary_path_median_absolute_error: `0.014606`
- secondary_scenario_hit_rate: `0.3031`
- primary_vs_secondary_accuracy_spread: `-0.0118`
- primary_closer_than_secondary_rate: `0.3996`
- close_call_primary_closer_rate: `0.4382`

### 5d
- completed_count: `504`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2817`
- primary_path_mean_absolute_error: `0.026261`
- primary_path_median_absolute_error: `0.020622`
- secondary_scenario_hit_rate: `0.2877`
- primary_vs_secondary_accuracy_spread: `-0.006`
- primary_closer_than_secondary_rate: `0.3889`
- close_call_primary_closer_rate: `0.3984`

### 10d
- completed_count: `488`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3033`
- primary_path_mean_absolute_error: `0.034312`
- primary_path_median_absolute_error: `0.028628`
- secondary_scenario_hit_rate: `0.3012`
- primary_vs_secondary_accuracy_spread: `0.002`
- primary_closer_than_secondary_rate: `0.3852`
- close_call_primary_closer_rate: `0.3678`

### 20d
- completed_count: `448`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2612`
- primary_path_mean_absolute_error: `0.05843`
- primary_path_median_absolute_error: `0.054073`
- secondary_scenario_hit_rate: `0.2746`
- primary_vs_secondary_accuracy_spread: `-0.0134`
- primary_closer_than_secondary_rate: `0.3929`
- close_call_primary_closer_rate: `0.3974`

### 60d
- completed_count: `288`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.309`
- primary_path_mean_absolute_error: `0.079146`
- primary_path_median_absolute_error: `0.070618`
- secondary_scenario_hit_rate: `0.2083`
- primary_vs_secondary_accuracy_spread: `0.1007`
- primary_closer_than_secondary_rate: `0.4792`
- close_call_primary_closer_rate: `0.497`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
