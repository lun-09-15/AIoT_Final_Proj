# Spec Delta

## Purpose

在回答輸出前核對其與證據紀錄的一致性，失敗時至多修正一次，否則以固定結構只回覆已確認部分與限制（模組 ⑦，對應 R05、R06、R07）。

## ADDED Requirements

### Requirement: Objective checks before rendering
系統 SHALL 檢查回答草稿中的數字、日期、時間區間、單位、增減方向、圖表 ID 與引用是否存在且與證據一致。

#### Scenario: Direction mismatch
- **WHEN** 證據顯示比前日增加 8%，草稿卻寫「下降 8%」
- **THEN** 檢查不通過，問題清單包含 DIRECTION_MISMATCH

#### Scenario: Rounding tolerance
- **WHEN** 證據值為 12.3449 kWh，草稿保留兩位小數寫 12.34 kWh
- **THEN** 差距在 0.005 容許範圍內，該項通過

### Requirement: At most one repair
未通過檢查的草稿 MUST 最多修正 1 次；修正後仍不通過時 MUST 以固定結構回覆已確認事實或限制理由。

#### Scenario: Second failure
- **WHEN** 修正後的草稿仍有日期不符
- **THEN** 系統不輸出該草稿，回覆 VALIDATION_FAILED 的已確認部分與限制

### Requirement: Device-group attribution guard
當證據只涵蓋設備群時，回答 MUST NOT 斷定單一電器為原因。

#### Scenario: Laundry room group increase
- **WHEN** Sub_metering_2（洗衣間設備群）電量增加且草稿寫「洗衣機耗電增加」
- **THEN** 檢查標記 UNSUPPORTED_DEVICE_ATTRIBUTION，修正為指出設備群與時段並追問使用情況

### Requirement: Free-text reasoning flagged for human review
無法以固定規則判斷的推論與建議 SHALL 標記為需人工評估，MUST NOT 被宣稱為已自動驗證。

#### Scenario: Advice quality
- **WHEN** 回答包含「建議先檢查晚間 19–21 時」的建議
- **THEN** 評估紀錄將其列入人工評分項目（證據支持、推論界線、可採取性）
