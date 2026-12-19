# Forecast Accuracy Scorecard

Generated at: `2026-12-19T01:59:00.136600+00:00`

## Sample Counts

- total_forecasts: `524`
- raw_forecast_rows: `524`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `520`
- completed_3d: `512`
- completed_5d: `508`
- completed_10d: `492`
- completed_20d: `452`
- completed_60d: `292`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `520`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2692`
- primary_path_mean_absolute_error: `0.011797`
- primary_path_median_absolute_error: `0.009469`
- secondary_scenario_hit_rate: `0.325`
- primary_vs_secondary_accuracy_spread: `-0.0558`
- primary_closer_than_secondary_rate: `0.3654`
- close_call_primary_closer_rate: `0.3439`

### 3d
- completed_count: `512`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2891`
- primary_path_mean_absolute_error: `0.019633`
- primary_path_median_absolute_error: `0.014896`
- secondary_scenario_hit_rate: `0.3008`
- primary_vs_secondary_accuracy_spread: `-0.0117`
- primary_closer_than_secondary_rate: `0.3965`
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
- completed_count: `492`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3028`
- primary_path_mean_absolute_error: `0.034346`
- primary_path_median_absolute_error: `0.028628`
- secondary_scenario_hit_rate: `0.2988`
- primary_vs_secondary_accuracy_spread: `0.0041`
- primary_closer_than_secondary_rate: `0.3862`
- close_call_primary_closer_rate: `0.3714`

### 20d
- completed_count: `452`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2677`
- primary_path_mean_absolute_error: `0.058029`
- primary_path_median_absolute_error: `0.053986`
- secondary_scenario_hit_rate: `0.2721`
- primary_vs_secondary_accuracy_spread: `-0.0044`
- primary_closer_than_secondary_rate: `0.3982`
- close_call_primary_closer_rate: `0.3974`

### 60d
- completed_count: `292`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3185`
- primary_path_mean_absolute_error: `0.078764`
- primary_path_median_absolute_error: `0.06856`
- secondary_scenario_hit_rate: `0.2055`
- primary_vs_secondary_accuracy_spread: `0.113`
- primary_closer_than_secondary_rate: `0.4863`
- close_call_primary_closer_rate: `0.5`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
