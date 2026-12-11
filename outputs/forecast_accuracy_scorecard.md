# Forecast Accuracy Scorecard

Generated at: `2026-12-11T12:01:21.984166+00:00`

## Sample Counts

- total_forecasts: `504`
- raw_forecast_rows: `504`
- deduped_legacy_rows: `0`
- pending_forecasts: `236`
- completed_1d: `504`
- completed_3d: `496`
- completed_5d: `488`
- completed_10d: `468`
- completed_20d: `428`
- completed_60d: `268`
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
- completed_count: `496`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2843`
- primary_path_mean_absolute_error: `0.019222`
- primary_path_median_absolute_error: `0.014606`
- secondary_scenario_hit_rate: `0.3065`
- primary_vs_secondary_accuracy_spread: `-0.0222`
- primary_closer_than_secondary_rate: `0.3931`
- close_call_primary_closer_rate: `0.4355`

### 5d
- completed_count: `488`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2664`
- primary_path_mean_absolute_error: `0.026171`
- primary_path_median_absolute_error: `0.020446`
- secondary_scenario_hit_rate: `0.293`
- primary_vs_secondary_accuracy_spread: `-0.0266`
- primary_closer_than_secondary_rate: `0.377`
- close_call_primary_closer_rate: `0.3926`

### 10d
- completed_count: `468`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2799`
- primary_path_mean_absolute_error: `0.034557`
- primary_path_median_absolute_error: `0.028866`
- secondary_scenario_hit_rate: `0.3098`
- primary_vs_secondary_accuracy_spread: `-0.0299`
- primary_closer_than_secondary_rate: `0.3632`
- close_call_primary_closer_rate: `0.3435`

### 20d
- completed_count: `428`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2453`
- primary_path_mean_absolute_error: `0.058036`
- primary_path_median_absolute_error: `0.054226`
- secondary_scenario_hit_rate: `0.2757`
- primary_vs_secondary_accuracy_spread: `-0.0304`
- primary_closer_than_secondary_rate: `0.3832`
- close_call_primary_closer_rate: `0.3901`

### 60d
- completed_count: `268`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2799`
- primary_path_mean_absolute_error: `0.078205`
- primary_path_median_absolute_error: `0.070011`
- secondary_scenario_hit_rate: `0.2015`
- primary_vs_secondary_accuracy_spread: `0.0784`
- primary_closer_than_secondary_rate: `0.4627`
- close_call_primary_closer_rate: `0.4901`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
