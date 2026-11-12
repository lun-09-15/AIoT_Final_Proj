# Spec Delta

## Purpose

提供區間電量、尖峰小時與跨時段比較等確定性分析，所有結果帶單位、區間、比較基準與資料完整性狀態（模組 ④，對應 R01、R02）。

## ADDED Requirements

### Requirement: Interval energy query
系統 SHALL 回傳指定區間的電量（kWh）、資料涵蓋率、完整性標記與結果 ID。

#### Scenario: Daily total on complete day
- **WHEN** 查詢一個所有分鐘皆有效的日期
- **THEN** 系統回傳該日 kWh、COMPLETE_OBSERVED 與結果 ID

### Requirement: Peak hour definition
「最高用電時段」SHALL 定義為小時電量最高的完整小時，MUST NOT 宣稱為瞬間最大功率。

#### Scenario: Peak hour answer wording
- **WHEN** 使用者問「哪個時段用電最高」
- **THEN** 系統回報小時電量最高的區間與其 kWh，並說明不是瞬間尖峰

### Requirement: Period comparison with explicit baseline
比較 SHALL 使用相同單位與可比較區間，並明確標示比較基準；百分比變化以基準為分母。

#### Scenario: Zero baseline
- **WHEN** 比較基準的電量為 0 kWh
- **THEN** 系統只回報絕對差，標示百分比不適用

#### Scenario: Incomplete day comparison
- **WHEN** 被比較的兩日中有一日不完整
- **THEN** 系統不計算全日百分比變化，並說明哪一日不完整與涵蓋率
