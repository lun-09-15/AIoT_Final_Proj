# Spec Delta

## Purpose

在不看未來的前提下預測下一小時用電量，並永遠與兩個簡單基準並列呈現，避免把單一預測包裝成保證（模組 ④，對應 R01、R04）。

## ADDED Requirements

### Requirement: Baselines always reported
系統 SHALL 在資料可用時同時輸出 Persistence（y_(h-1)）與 Daily Seasonal Naive（y_(h-24)）兩個基準估計。

#### Scenario: Forecast with baselines
- **WHEN** 使用者要求預測下一小時用電且所需歷史完整
- **THEN** 回答包含 RF 預測、兩個基準估計、方法名稱與模型版本

### Requirement: Past-only features
預測特徵 MUST 只使用 h 之前的完整小時（lag 1、2、24、168；3 與 24 小時均值與標準差）與已知日曆特徵。

#### Scenario: Missing lag feature
- **WHEN** y_(h-168) 不存在或不完整
- **THEN** 系統不產生 RF 預測，回報 FEATURES_INCOMPLETE 並保留可用的基準估計

### Requirement: Model training cutoff respected
若模型訓練資料截止時間晚於 h，系統 MUST NOT 使用該模型。

#### Scenario: Model trained on later data
- **WHEN** 回放時點早於模型的 training_cutoff
- **THEN** 系統回報 MODEL_UNAVAILABLE_AT_TIME，只呈現已標示名稱的基準

### Requirement: No uncalibrated interval
系統 MUST NOT 輸出未經校準的預測區間或信心百分比。

#### Scenario: User asks for certainty
- **WHEN** 使用者問「這個預測有多準」
- **THEN** 系統引用評估階段的 MAE／RMSE（若已存在）並說明不提供單次預測的保證
