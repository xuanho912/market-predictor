# Forecast Accuracy Scorecard

Generated at: `2026-12-12T10:41:42.549424+00:00`

## Sample Counts

- total_forecasts: `508`
- raw_forecast_rows: `508`
- deduped_legacy_rows: `0`
- pending_forecasts: `236`
- completed_1d: `504`
- completed_3d: `500`
- completed_5d: `492`
- completed_10d: `472`
- completed_20d: `432`
- completed_60d: `272`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `504`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2698`
- primary_path_mean_absolute_error: `0.011563`
- primary_path_median_absolute_error: `0.009117`
- secondary_scenario_hit_rate: `0.3274`
- primary_vs_secondary_accuracy_spread: `-0.0575`
- primary_closer_than_secondary_rate: `0.369`
- close_call_primary_closer_rate: `0.3466`

### 3d
- completed_count: `500`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.288`
- primary_path_mean_absolute_error: `0.019183`
- primary_path_median_absolute_error: `0.014606`
- secondary_scenario_hit_rate: `0.304`
- primary_vs_secondary_accuracy_spread: `-0.016`
- primary_closer_than_secondary_rate: `0.398`
- close_call_primary_closer_rate: `0.4355`

### 5d
- completed_count: `492`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2683`
- primary_path_mean_absolute_error: `0.026155`
- primary_path_median_absolute_error: `0.020446`
- secondary_scenario_hit_rate: `0.2947`
- primary_vs_secondary_accuracy_spread: `-0.0264`
- primary_closer_than_secondary_rate: `0.378`
- close_call_primary_closer_rate: `0.3918`

### 10d
- completed_count: `472`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2839`
- primary_path_mean_absolute_error: `0.034458`
- primary_path_median_absolute_error: `0.028866`
- secondary_scenario_hit_rate: `0.3093`
- primary_vs_secondary_accuracy_spread: `-0.0254`
- primary_closer_than_secondary_rate: `0.3665`
- close_call_primary_closer_rate: `0.3448`

### 20d
- completed_count: `432`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2454`
- primary_path_mean_absolute_error: `0.058541`
- primary_path_median_absolute_error: `0.054275`
- secondary_scenario_hit_rate: `0.2731`
- primary_vs_secondary_accuracy_spread: `-0.0278`
- primary_closer_than_secondary_rate: `0.3819`
- close_call_primary_closer_rate: `0.3884`

### 60d
- completed_count: `272`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2904`
- primary_path_mean_absolute_error: `0.077799`
- primary_path_median_absolute_error: `0.06856`
- secondary_scenario_hit_rate: `0.1985`
- primary_vs_secondary_accuracy_spread: `0.0919`
- primary_closer_than_secondary_rate: `0.4706`
- close_call_primary_closer_rate: `0.4967`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
