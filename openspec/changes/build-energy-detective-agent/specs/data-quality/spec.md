# Spec Delta

## Purpose

提供唯讀用電資料視圖，負責單位換算、完整性判定與缺值處理，確保分析結果不把缺值當零、不把部分觀測當完整總量（模組 ③，對應 R02、R03）。

## ADDED Requirements

### Requirement: Read-only data view
資料工具 SHALL 以唯讀方式存取原始紀錄；任何檢查或模擬失敗 MUST NOT 修改原始資料。

#### Scenario: Validation does not mutate data
- **WHEN** 評估腳本在測試視圖中遮蔽部分資料
- **THEN** 原始資料檔案的雜湊值保持不變

### Requirement: Unit conversion by field
系統 SHALL 將總有功功率（kW，分鐘均值）以 Σ(P_i/60) 換算為 kWh，將設備群電量（Wh）以 Σ(e_i)/1000 換算為 kWh；不支援的欄位 MUST 回傳限制。

#### Scenario: Global active power converted
- **WHEN** 一小時內 60 筆 Global_active_power 皆為 2.0 kW
- **THEN** 該小時電量回報為 2.0 kWh

#### Scenario: Unsupported field
- **WHEN** 要求以 Voltage 欄位加總電量
- **THEN** 系統回傳 FIELD_NOT_SUPPORTED_FOR_ENERGY_SUM，不輸出數值

### Requirement: Complete hour definition
一個小時 MUST 恰有 60 個不同且有效的分鐘紀錄才標示為 COMPLETE_OBSERVED；否則標示 PARTIAL_OBSERVED 並附涵蓋率。

#### Scenario: Half hour missing
- **WHEN** 某小時只有 30 個有效分鐘紀錄
- **THEN** 系統回報已觀測電量、涵蓋率 50% 與 PARTIAL_OBSERVED，不外推為完整小時電量

### Requirement: Missing values are not zero
NaN、非數值及未解決衝突的紀錄 MUST NOT 視為零；初版 MUST NOT 自動補值。

#### Scenario: No valid observations
- **WHEN** 查詢區間內沒有任何有效紀錄
- **THEN** 系統回傳 NO_VALID_OBSERVATIONS，不回答「沒有用電」

### Requirement: Duplicate and conflicting records
完全相同的重複紀錄 SHALL 去重；同時間戳但數值衝突的紀錄 MUST 標為無法確認，不任意挑選。

#### Scenario: Conflicting duplicates
- **WHEN** 同一分鐘有兩筆不同的 Global_active_power
- **THEN** 該分鐘視為無效，並計入涵蓋率缺口
