# Forecast Accuracy Scorecard

Generated at: `2026-12-03T03:09:29.036312+00:00`

## Sample Counts

- total_forecasts: `484`
- raw_forecast_rows: `484`
- deduped_legacy_rows: `0`
- pending_forecasts: `240`
- completed_1d: `480`
- completed_3d: `472`
- completed_5d: `464`
- completed_10d: `444`
- completed_20d: `404`
- completed_60d: `244`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `480`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2708`
- primary_path_mean_absolute_error: `0.011551`
- primary_path_median_absolute_error: `0.009306`
- secondary_scenario_hit_rate: `0.3312`
- primary_vs_secondary_accuracy_spread: `-0.0604`
- primary_closer_than_secondary_rate: `0.3729`
- close_call_primary_closer_rate: `0.346`

### 3d
- completed_count: `472`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2712`
- primary_path_mean_absolute_error: `0.019354`
- primary_path_median_absolute_error: `0.015195`
- secondary_scenario_hit_rate: `0.3093`
- primary_vs_secondary_accuracy_spread: `-0.0381`
- primary_closer_than_secondary_rate: `0.3814`
- close_call_primary_closer_rate: `0.4267`

### 5d
- completed_count: `464`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2651`
- primary_path_mean_absolute_error: `0.0262`
- primary_path_median_absolute_error: `0.0204`
- secondary_scenario_hit_rate: `0.2974`
- primary_vs_secondary_accuracy_spread: `-0.0323`
- primary_closer_than_secondary_rate: `0.3685`
- close_call_primary_closer_rate: `0.3783`

### 10d
- completed_count: `444`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2838`
- primary_path_mean_absolute_error: `0.033895`
- primary_path_median_absolute_error: `0.028495`
- secondary_scenario_hit_rate: `0.3108`
- primary_vs_secondary_accuracy_spread: `-0.027`
- primary_closer_than_secondary_rate: `0.3694`
- close_call_primary_closer_rate: `0.345`

### 20d
- completed_count: `404`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2351`
- primary_path_mean_absolute_error: `0.056899`
- primary_path_median_absolute_error: `0.054073`
- secondary_scenario_hit_rate: `0.2698`
- primary_vs_secondary_accuracy_spread: `-0.0347`
- primary_closer_than_secondary_rate: `0.3812`
- close_call_primary_closer_rate: `0.4009`

### 60d
- completed_count: `244`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2295`
- primary_path_mean_absolute_error: `0.08031`
- primary_path_median_absolute_error: `0.070618`
- secondary_scenario_hit_rate: `0.2213`
- primary_vs_secondary_accuracy_spread: `0.0082`
- primary_closer_than_secondary_rate: `0.4303`
- close_call_primary_closer_rate: `0.4797`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
