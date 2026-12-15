# Forecast Accuracy Scorecard

Generated at: `2026-12-15T10:07:13.965157+00:00`

## Sample Counts

- total_forecasts: `508`
- raw_forecast_rows: `508`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `508`
- completed_3d: `504`
- completed_5d: `496`
- completed_10d: `476`
- completed_20d: `436`
- completed_60d: `276`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `508`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2717`
- primary_path_mean_absolute_error: `0.01153`
- primary_path_median_absolute_error: `0.009117`
- secondary_scenario_hit_rate: `0.3268`
- primary_vs_secondary_accuracy_spread: `-0.0551`
- primary_closer_than_secondary_rate: `0.3701`
- close_call_primary_closer_rate: `0.3466`

### 3d
- completed_count: `504`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2897`
- primary_path_mean_absolute_error: `0.019312`
- primary_path_median_absolute_error: `0.014814`
- secondary_scenario_hit_rate: `0.3036`
- primary_vs_secondary_accuracy_spread: `-0.0139`
- primary_closer_than_secondary_rate: `0.3988`
- close_call_primary_closer_rate: `0.4382`

### 5d
- completed_count: `496`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2722`
- primary_path_mean_absolute_error: `0.026166`
- primary_path_median_absolute_error: `0.020446`
- secondary_scenario_hit_rate: `0.2923`
- primary_vs_secondary_accuracy_spread: `-0.0202`
- primary_closer_than_secondary_rate: `0.381`
- close_call_primary_closer_rate: `0.3952`

### 10d
- completed_count: `476`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2899`
- primary_path_mean_absolute_error: `0.0344`
- primary_path_median_absolute_error: `0.028866`
- secondary_scenario_hit_rate: `0.3067`
- primary_vs_secondary_accuracy_spread: `-0.0168`
- primary_closer_than_secondary_rate: `0.3718`
- close_call_primary_closer_rate: `0.3504`

### 20d
- completed_count: `436`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2454`
- primary_path_mean_absolute_error: `0.058948`
- primary_path_median_absolute_error: `0.054296`
- secondary_scenario_hit_rate: `0.2775`
- primary_vs_secondary_accuracy_spread: `-0.0321`
- primary_closer_than_secondary_rate: `0.3807`
- close_call_primary_closer_rate: `0.3894`

### 60d
- completed_count: `276`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3007`
- primary_path_mean_absolute_error: `0.077612`
- primary_path_median_absolute_error: `0.06856`
- secondary_scenario_hit_rate: `0.1957`
- primary_vs_secondary_accuracy_spread: `0.1051`
- primary_closer_than_secondary_rate: `0.4783`
- close_call_primary_closer_rate: `0.5032`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
