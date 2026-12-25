# Forecast Accuracy Scorecard

Generated at: `2026-12-25T01:52:18.186968+00:00`

## Sample Counts

- total_forecasts: `540`
- raw_forecast_rows: `540`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `536`
- completed_3d: `528`
- completed_5d: `520`
- completed_10d: `504`
- completed_20d: `468`
- completed_60d: `308`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `536`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2668`
- primary_path_mean_absolute_error: `0.011719`
- primary_path_median_absolute_error: `0.009377`
- secondary_scenario_hit_rate: `0.3321`
- primary_vs_secondary_accuracy_spread: `-0.0653`
- primary_closer_than_secondary_rate: `0.3638`
- close_call_primary_closer_rate: `0.3447`

### 3d
- completed_count: `528`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2879`
- primary_path_mean_absolute_error: `0.019688`
- primary_path_median_absolute_error: `0.014814`
- secondary_scenario_hit_rate: `0.303`
- primary_vs_secondary_accuracy_spread: `-0.0152`
- primary_closer_than_secondary_rate: `0.3939`
- close_call_primary_closer_rate: `0.438`

### 5d
- completed_count: `520`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2769`
- primary_path_mean_absolute_error: `0.026987`
- primary_path_median_absolute_error: `0.021717`
- secondary_scenario_hit_rate: `0.2865`
- primary_vs_secondary_accuracy_spread: `-0.0096`
- primary_closer_than_secondary_rate: `0.3846`
- close_call_primary_closer_rate: `0.3953`

### 10d
- completed_count: `504`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3056`
- primary_path_mean_absolute_error: `0.033992`
- primary_path_median_absolute_error: `0.028313`
- secondary_scenario_hit_rate: `0.2937`
- primary_vs_secondary_accuracy_spread: `0.0119`
- primary_closer_than_secondary_rate: `0.3889`
- close_call_primary_closer_rate: `0.3785`

### 20d
- completed_count: `468`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2607`
- primary_path_mean_absolute_error: `0.059765`
- primary_path_median_absolute_error: `0.054073`
- secondary_scenario_hit_rate: `0.2778`
- primary_vs_secondary_accuracy_spread: `-0.0171`
- primary_closer_than_secondary_rate: `0.3868`
- close_call_primary_closer_rate: `0.3957`

### 60d
- completed_count: `308`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3344`
- primary_path_mean_absolute_error: `0.079877`
- primary_path_median_absolute_error: `0.06856`
- secondary_scenario_hit_rate: `0.1981`
- primary_vs_secondary_accuracy_spread: `0.1364`
- primary_closer_than_secondary_rate: `0.5`
- close_call_primary_closer_rate: `0.5088`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
