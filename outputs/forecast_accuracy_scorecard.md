# Forecast Accuracy Scorecard

Generated at: `2027-01-02T10:52:02.178321+00:00`

## Sample Counts

- total_forecasts: `556`
- raw_forecast_rows: `556`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `552`
- completed_3d: `544`
- completed_5d: `536`
- completed_10d: `516`
- completed_20d: `484`
- completed_60d: `324`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `552`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2699`
- primary_path_mean_absolute_error: `0.011526`
- primary_path_median_absolute_error: `0.00912`
- secondary_scenario_hit_rate: `0.3261`
- primary_vs_secondary_accuracy_spread: `-0.0562`
- primary_closer_than_secondary_rate: `0.3732`
- close_call_primary_closer_rate: `0.3519`

### 3d
- completed_count: `544`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2904`
- primary_path_mean_absolute_error: `0.019552`
- primary_path_median_absolute_error: `0.014896`
- secondary_scenario_hit_rate: `0.3033`
- primary_vs_secondary_accuracy_spread: `-0.0129`
- primary_closer_than_secondary_rate: `0.4007`
- close_call_primary_closer_rate: `0.4494`

### 5d
- completed_count: `536`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.278`
- primary_path_mean_absolute_error: `0.026572`
- primary_path_median_absolute_error: `0.020975`
- secondary_scenario_hit_rate: `0.2892`
- primary_vs_secondary_accuracy_spread: `-0.0112`
- primary_closer_than_secondary_rate: `0.3899`
- close_call_primary_closer_rate: `0.4129`

### 10d
- completed_count: `516`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2984`
- primary_path_mean_absolute_error: `0.034823`
- primary_path_median_absolute_error: `0.028866`
- secondary_scenario_hit_rate: `0.2907`
- primary_vs_secondary_accuracy_spread: `0.0078`
- primary_closer_than_secondary_rate: `0.3818`
- close_call_primary_closer_rate: `0.3785`

### 20d
- completed_count: `484`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2583`
- primary_path_mean_absolute_error: `0.059524`
- primary_path_median_absolute_error: `0.053986`
- secondary_scenario_hit_rate: `0.2769`
- primary_vs_secondary_accuracy_spread: `-0.0186`
- primary_closer_than_secondary_rate: `0.3926`
- close_call_primary_closer_rate: `0.4059`

### 60d
- completed_count: `324`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3642`
- primary_path_mean_absolute_error: `0.07913`
- primary_path_median_absolute_error: `0.067427`
- secondary_scenario_hit_rate: `0.1883`
- primary_vs_secondary_accuracy_spread: `0.1759`
- primary_closer_than_secondary_rate: `0.5247`
- close_call_primary_closer_rate: `0.5227`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
