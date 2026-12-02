# Stock Prediction Report

Generated at: `2026-12-02T16:18:01.496116+00:00`
Model version: `stock_baseline_v1`

This module extends the dashboard to watchlist stocks. It is not a trading system and does not produce execution instructions.

## Summary

- supported_symbols: `4`
- watchlist_size: `4`
- strongest_stock_symbol: `SMR`
- stock_data_quality_score: `100.0`
- validation_status: `not_yet_validated`
- missing_high_value_data: `['single_stock_options']`

## Symbols

### NVDA

- company_name: `NVIDIA Corporation`
- status: `available`
- current_price: `152.02`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.3%`
- secondary: `stock_failed_bounce` / `19.6%`
- risk: `stock_event_risk` / `14.7%`
- stock_confluence_score: `38.06` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `28.5%`
- 60d_expected_return: `-4.2%`
- risk_reward_ratio: `0.47`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `61.12`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `206.79`
- primary_invalidation_level: `124.50`
- risk_scenario_activation_level: `124.50`
- trend_repair_confirmation_level: `206.79`
- breakout_level: `206.79`
- breakdown_level: `124.50`
- nearest_support: `140.67`
- nearest_resistance: `169.04`
- bounce_target_zone: `{"conservative": 160.53, "base": 160.53, "extended": 218.14, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 145.64, "critical_warning": 124.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `423.10`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.3%`
- secondary: `stock_trend_repair` / `19.3%`
- risk: `stock_downside_continuation` / `17.5%`
- stock_confluence_score: `51.75` / `mixed`
- stock_alpha_score_v1: `17.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `52.2%`
- 60d_expected_return: `-0.6%`
- risk_reward_ratio: `0.62`
- strongest_alert: `Relative Strength Alert` / `WATCH` / `46.76`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `431.81`
- primary_invalidation_level: `338.15`
- risk_scenario_activation_level: `338.15`
- trend_repair_confirmation_level: `425.66`
- breakout_level: `431.81`
- breakdown_level: `338.15`
- nearest_support: `407.61`
- nearest_resistance: `425.66`
- bounce_target_zone: `{"conservative": 434.71, "base": 434.71, "extended": 441.15, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 413.82, "critical_warning": 338.15, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.90`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `34.4%`
- secondary: `stock_failed_bounce` / `18.1%`
- risk: `stock_event_risk` / `14.4%`
- stock_confluence_score: `39.26` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `17.1%`
- 60d_expected_return: `-4.6%`
- risk_reward_ratio: `0.27`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `77.26`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.64`
- primary_invalidation_level: `2.97`
- risk_scenario_activation_level: `2.97`
- trend_repair_confirmation_level: `5.64`
- breakout_level: `5.64`
- breakdown_level: `2.97`
- nearest_support: `3.60`
- nearest_resistance: `4.35`
- bounce_target_zone: `{"conservative": 4.12, "base": 4.12, "extended": 5.94, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.73, "critical_warning": 2.97, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `259.27`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `25.6%`
- secondary: `stock_downside_continuation` / `23.4%`
- risk: `stock_event_risk` / `11.7%`
- stock_confluence_score: `33.65` / `weak`
- stock_alpha_score_v1: `31.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `50.9%`
- 60d_expected_return: `-1.6%`
- risk_reward_ratio: `0.49`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `35.2`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `230.53`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `230.53`
- nearest_support: `249.66`
- nearest_resistance: `273.67`
- bounce_target_zone: `{"conservative": 266.47, "base": 266.47, "extended": 294.57, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 253.86, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
