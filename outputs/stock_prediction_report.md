# Stock Prediction Report

Generated at: `2026-12-09T07:39:11.448960+00:00`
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
- current_price: `129.86`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.0%`
- secondary: `stock_failed_bounce` / `23.9%`
- risk: `stock_event_risk` / `13.6%`
- stock_confluence_score: `43.59` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `29.0%`
- 60d_expected_return: `-5.3%`
- risk_reward_ratio: `0.37`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `76.71`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `177.54`
- primary_invalidation_level: `121.38`
- risk_scenario_activation_level: `115.50`
- trend_repair_confirmation_level: `177.54`
- breakout_level: `177.54`
- breakdown_level: `115.50`
- nearest_support: `124.50`
- nearest_resistance: `145.52`
- bounce_target_zone: `{"conservative": 137.69, "base": 137.69, "extended": 187.98, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 123.99, "critical_warning": 121.38, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `364.70`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `29.1%`
- secondary: `stock_downside_continuation` / `19.0%`
- risk: `stock_event_risk` / `14.7%`
- stock_confluence_score: `41.0` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `38.7%`
- 60d_expected_return: `-1.8%`
- risk_reward_ratio: `0.52`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `29.13`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `344.33`
- risk_scenario_activation_level: `340.00`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `340.00`
- nearest_support: `346.73`
- nearest_resistance: `391.65`
- bounce_target_zone: `{"conservative": 378.17, "base": 378.17, "extended": 448.47, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 354.59, "critical_warning": 344.33, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.22`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `36.8%`
- secondary: `stock_failed_bounce` / `22.1%`
- risk: `stock_event_risk` / `12.7%`
- stock_confluence_score: `42.05` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `8.8%`
- 60d_expected_return: `-6.8%`
- risk_reward_ratio: `0.27`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `92.61`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.54`
- primary_invalidation_level: `2.97`
- risk_scenario_activation_level: `2.82`
- trend_repair_confirmation_level: `5.54`
- breakout_level: `5.54`
- breakdown_level: `2.82`
- nearest_support: `2.97`
- nearest_resistance: `3.65`
- bounce_target_zone: `{"conservative": 3.44, "base": 3.44, "extended": 5.83, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.06, "critical_warning": 2.97, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `240.12`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `28.9%`
- secondary: `stock_failed_bounce` / `25.2%`
- risk: `stock_event_risk` / `10.6%`
- stock_confluence_score: `30.0` / `weak`
- stock_alpha_score_v1: `27.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `41.6%`
- 60d_expected_return: `-2.2%`
- risk_reward_ratio: `0.47`
- strongest_alert: `Relative Weakness Alert` / `NO_ALERT` / `33.07`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `226.63`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `226.63`
- nearest_support: `230.53`
- nearest_resistance: `254.84`
- bounce_target_zone: `{"conservative": 247.48, "base": 247.48, "extended": 294.78, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 234.6, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
