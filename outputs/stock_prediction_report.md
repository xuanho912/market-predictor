# Stock Prediction Report

Generated at: `2026-12-24T00:34:41.645789+00:00`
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

- company_name: `Nvidia Corp`
- status: `available`
- current_price: `140.81`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `27.7%`
- secondary: `stock_failed_bounce` / `22.6%`
- risk: `stock_event_risk` / `14.9%`
- stock_confluence_score: `41.3` / `weak`
- stock_alpha_score_v1: `30.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `37.8%`
- 60d_expected_return: `-2.3%`
- risk_reward_ratio: `0.24`
- strongest_alert: `Stock Breakdown Warning` / `WATCH` / `46.46`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `159.98`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `159.98`
- breakout_level: `159.98`
- breakdown_level: `118.25`
- nearest_support: `134.58`
- nearest_resistance: `150.15`
- bounce_target_zone: `{"conservative": 145.48, "base": 145.48, "extended": 166.21, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 137.31, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `394.02`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.9%`
- secondary: `stock_downside_continuation` / `17.9%`
- risk: `stock_event_risk` / `15.6%`
- stock_confluence_score: `40.11` / `weak`
- stock_alpha_score_v1: `9.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `38.8%`
- 60d_expected_return: `-0.9%`
- risk_reward_ratio: `0.55`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `26.21`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `379.69`
- nearest_resistance: `415.51`
- bounce_target_zone: `{"conservative": 404.77, "base": 404.77, "extended": 444.83, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 385.96, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.86`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.1%`
- secondary: `stock_failed_bounce` / `18.2%`
- risk: `stock_event_risk` / `13.2%`
- stock_confluence_score: `36.55` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `27.5%`
- 60d_expected_return: `-4.2%`
- risk_reward_ratio: `0.35`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `78.79`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.51`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.51`
- nearest_support: `2.61`
- nearest_resistance: `3.24`
- bounce_target_zone: `{"conservative": 3.05, "base": 3.05, "extended": 4.28, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.72, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `281.66`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.1%`
- secondary: `stock_trend_repair` / `21.0%`
- risk: `stock_downside_continuation` / `17.3%`
- stock_confluence_score: `52.42` / `mixed`
- stock_alpha_score_v1: `54.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `70.1%`
- 60d_expected_return: `-0.3%`
- risk_reward_ratio: `0.65`
- strongest_alert: `Relative Strength Alert` / `WATCH` / `41.19`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `286.36`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `283.53`
- breakout_level: `286.36`
- breakdown_level: `225.43`
- nearest_support: `273.31`
- nearest_resistance: `283.53`
- bounce_target_zone: `{"conservative": 287.93, "base": 287.93, "extended": 291.88, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 276.64, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
