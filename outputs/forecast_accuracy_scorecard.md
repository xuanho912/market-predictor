# Forecast Accuracy Scorecard

Generated at: `2026-12-09T04:56:31.684224+00:00`

## Sample Counts

- total_forecasts: `500`
- raw_forecast_rows: `500`
- deduped_legacy_rows: `0`
- pending_forecasts: `240`
- completed_1d: `496`
- completed_3d: `488`
- completed_5d: `480`
- completed_10d: `460`
- completed_20d: `420`
- completed_60d: `260`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `496`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2702`
- primary_path_mean_absolute_error: `0.011452`
- primary_path_median_absolute_error: `0.009055`
- secondary_scenario_hit_rate: `0.3286`
- primary_vs_secondary_accuracy_spread: `-0.0585`
- primary_closer_than_secondary_rate: `0.371`
- close_call_primary_closer_rate: `0.3427`

### 3d
- completed_count: `488`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2787`
- primary_path_mean_absolute_error: `0.019352`
- primary_path_median_absolute_error: `0.014896`
- secondary_scenario_hit_rate: `0.3074`
- primary_vs_secondary_accuracy_spread: `-0.0287`
- primary_closer_than_secondary_rate: `0.3873`
- close_call_primary_closer_rate: `0.4298`

### 5d
- completed_count: `480`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2604`
- primary_path_mean_absolute_error: `0.026214`
- primary_path_median_absolute_error: `0.0204`
- secondary_scenario_hit_rate: `0.2979`
- primary_vs_secondary_accuracy_spread: `-0.0375`
- primary_closer_than_secondary_rate: `0.3667`
- close_call_primary_closer_rate: `0.3797`

### 10d
- completed_count: `460`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2804`
- primary_path_mean_absolute_error: `0.034873`
- primary_path_median_absolute_error: `0.029143`
- secondary_scenario_hit_rate: `0.3065`
- primary_vs_secondary_accuracy_spread: `-0.0261`
- primary_closer_than_secondary_rate: `0.363`
- close_call_primary_closer_rate: `0.345`

### 20d
- completed_count: `420`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2429`
- primary_path_mean_absolute_error: `0.05762`
- primary_path_median_absolute_error: `0.054137`
- secondary_scenario_hit_rate: `0.2738`
- primary_vs_secondary_accuracy_spread: `-0.031`
- primary_closer_than_secondary_rate: `0.3833`
- close_call_primary_closer_rate: `0.3935`

### 60d
- completed_count: `260`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2654`
- primary_path_mean_absolute_error: `0.078883`
- primary_path_median_absolute_error: `0.070011`
- secondary_scenario_hit_rate: `0.2077`
- primary_vs_secondary_accuracy_spread: `0.0577`
- primary_closer_than_secondary_rate: `0.4538`
- close_call_primary_closer_rate: `0.4901`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
