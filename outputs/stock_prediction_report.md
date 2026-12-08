# Stock Prediction Report

Generated at: `2026-12-08T07:57:09.484719+00:00`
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
- current_price: `130.87`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.1%`
- secondary: `stock_failed_bounce` / `22.7%`
- risk: `stock_event_risk` / `13.6%`
- stock_confluence_score: `42.37` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `24.9%`
- 60d_expected_return: `-5.4%`
- risk_reward_ratio: `0.38`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `77.68`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `179.92`
- primary_invalidation_level: `122.22`
- risk_scenario_activation_level: `116.22`
- trend_repair_confirmation_level: `179.92`
- breakout_level: `179.92`
- breakdown_level: `116.22`
- nearest_support: `124.50`
- nearest_resistance: `146.85`
- bounce_target_zone: `{"conservative": 138.86, "base": 138.86, "extended": 190.57, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 124.88, "critical_warning": 122.22, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `368.12`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `27.9%`
- secondary: `stock_downside_continuation` / `17.1%`
- risk: `stock_event_risk` / `14.7%`
- stock_confluence_score: `50.28` / `mixed`
- stock_alpha_score_v1: `11.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `46.3%`
- 60d_expected_return: `-1.2%`
- risk_reward_ratio: `0.57`
- strongest_alert: `Liquidity / Gap Risk Alert` / `NO_ALERT` / `33.1`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `344.33`
- risk_scenario_activation_level: `344.01`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `344.01`
- nearest_support: `350.58`
- nearest_resistance: `394.43`
- bounce_target_zone: `{"conservative": 381.27, "base": 381.27, "extended": 448.04, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 358.26, "critical_warning": 344.33, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.24`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `36.3%`
- secondary: `stock_failed_bounce` / `21.3%`
- risk: `stock_event_risk` / `13.1%`
- stock_confluence_score: `42.2` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `9.7%`
- 60d_expected_return: `-6.5%`
- risk_reward_ratio: `0.29`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `93.58`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.60`
- primary_invalidation_level: `2.97`
- risk_scenario_activation_level: `2.84`
- trend_repair_confirmation_level: `5.60`
- breakout_level: `5.60`
- breakdown_level: `2.84`
- nearest_support: `2.97`
- nearest_resistance: `3.68`
- bounce_target_zone: `{"conservative": 3.46, "base": 3.46, "extended": 5.89, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.07, "critical_warning": 2.97, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `243.23`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `25.0%`
- secondary: `stock_downside_continuation` / `23.8%`
- risk: `stock_event_risk` / `14.4%`
- stock_confluence_score: `31.34` / `weak`
- stock_alpha_score_v1: `22.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `46.4%`
- 60d_expected_return: `-1.9%`
- risk_reward_ratio: `0.49`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `31.26`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `229.40`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `229.40`
- nearest_support: `233.17`
- nearest_resistance: `258.32`
- bounce_target_zone: `{"conservative": 250.78, "base": 250.78, "extended": 295.03, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 237.57, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
