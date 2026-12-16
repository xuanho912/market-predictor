# Forecast Accuracy Scorecard

Generated at: `2026-12-16T10:23:39.684586+00:00`

## Sample Counts

- total_forecasts: `512`
- raw_forecast_rows: `512`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `508`
- completed_3d: `504`
- completed_5d: `500`
- completed_10d: `480`
- completed_20d: `440`
- completed_60d: `280`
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
- completed_count: `500`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.278`
- primary_path_mean_absolute_error: `0.026211`
- primary_path_median_absolute_error: `0.020564`
- secondary_scenario_hit_rate: `0.29`
- primary_vs_secondary_accuracy_spread: `-0.012`
- primary_closer_than_secondary_rate: `0.386`
- close_call_primary_closer_rate: `0.3952`

### 10d
- completed_count: `480`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2938`
- primary_path_mean_absolute_error: `0.034545`
- primary_path_median_absolute_error: `0.028866`
- secondary_scenario_hit_rate: `0.3063`
- primary_vs_secondary_accuracy_spread: `-0.0125`
- primary_closer_than_secondary_rate: `0.375`
- close_call_primary_closer_rate: `0.3544`

### 20d
- completed_count: `440`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2523`
- primary_path_mean_absolute_error: `0.058779`
- primary_path_median_absolute_error: `0.054275`
- secondary_scenario_hit_rate: `0.275`
- primary_vs_secondary_accuracy_spread: `-0.0227`
- primary_closer_than_secondary_rate: `0.3864`
- close_call_primary_closer_rate: `0.3974`

### 60d
- completed_count: `280`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3071`
- primary_path_mean_absolute_error: `0.077696`
- primary_path_median_absolute_error: `0.06856`
- secondary_scenario_hit_rate: `0.1964`
- primary_vs_secondary_accuracy_spread: `0.1107`
- primary_closer_than_secondary_rate: `0.4821`
- close_call_primary_closer_rate: `0.5063`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
