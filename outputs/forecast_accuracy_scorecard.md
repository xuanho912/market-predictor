# Forecast Accuracy Scorecard

Generated at: `2026-12-31T08:01:28.897464+00:00`

## Sample Counts

- total_forecasts: `552`
- raw_forecast_rows: `552`
- deduped_legacy_rows: `0`
- pending_forecasts: `232`
- completed_1d: `548`
- completed_3d: `540`
- completed_5d: `532`
- completed_10d: `512`
- completed_20d: `480`
- completed_60d: `320`
- current_evidence_level: `stronger_evidence`
- validation_warning: Forward validation evidence is accumulating; do not promote models without horizon-specific proof.

## Primary Scenario Accuracy

### 1d
- completed_count: `548`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2701`
- primary_path_mean_absolute_error: `0.011564`
- primary_path_median_absolute_error: `0.00912`
- secondary_scenario_hit_rate: `0.3266`
- primary_vs_secondary_accuracy_spread: `-0.0566`
- primary_closer_than_secondary_rate: `0.3723`
- close_call_primary_closer_rate: `0.3545`

### 3d
- completed_count: `540`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2889`
- primary_path_mean_absolute_error: `0.01955`
- primary_path_median_absolute_error: `0.014814`
- secondary_scenario_hit_rate: `0.3019`
- primary_vs_secondary_accuracy_spread: `-0.013`
- primary_closer_than_secondary_rate: `0.4`
- close_call_primary_closer_rate: `0.4474`

### 5d
- completed_count: `532`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2763`
- primary_path_mean_absolute_error: `0.026699`
- primary_path_median_absolute_error: `0.021313`
- secondary_scenario_hit_rate: `0.2876`
- primary_vs_secondary_accuracy_spread: `-0.0113`
- primary_closer_than_secondary_rate: `0.3891`
- close_call_primary_closer_rate: `0.4084`

### 10d
- completed_count: `512`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3008`
- primary_path_mean_absolute_error: `0.034575`
- primary_path_median_absolute_error: `0.028628`
- secondary_scenario_hit_rate: `0.293`
- primary_vs_secondary_accuracy_spread: `0.0078`
- primary_closer_than_secondary_rate: `0.3828`
- close_call_primary_closer_rate: `0.3785`

### 20d
- completed_count: `480`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.2562`
- primary_path_mean_absolute_error: `0.059786`
- primary_path_median_absolute_error: `0.054073`
- secondary_scenario_hit_rate: `0.2771`
- primary_vs_secondary_accuracy_spread: `-0.0208`
- primary_closer_than_secondary_rate: `0.3896`
- close_call_primary_closer_rate: `0.4008`

### 60d
- completed_count: `320`
- sample_gate: `stronger_evidence`
- primary_scenario_hit_rate: `0.3594`
- primary_path_mean_absolute_error: `0.07916`
- primary_path_median_absolute_error: `0.067427`
- secondary_scenario_hit_rate: `0.1906`
- primary_vs_secondary_accuracy_spread: `0.1688`
- primary_closer_than_secondary_rate: `0.5188`
- close_call_primary_closer_rate: `0.5145`

## Core Questions

- edge_vs_no_edge: `moderate_or_strong_edge_not_better_than_no_edge_keep_confidence_capped`
- high_confidence_better: `high_confidence_not_better_than_all_samples_keep_confidence_capped`
- primary_beats_secondary: `primary_path_not_better_than_secondary`

## Guardrails

- This validates forecast accuracy, not paper trading, PnL or execution.
- Alpha v1 remains a research forecast input with frozen threshold 0.32534311.
