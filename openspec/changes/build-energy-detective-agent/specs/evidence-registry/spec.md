# Spec Delta

## Purpose

為每個資料、分析、預測與知識結果建立可引用的結果 ID 與完整中繼資料，讓回答中的數字、圖表與建議都能追溯（模組 ⑥，對應 R05）。

## ADDED Requirements

### Requirement: Evidence record fields
每筆證據 SHALL 記錄結果 ID、資料版本、回放時點、時間區間、欄位、品質狀態、工具或模型版本、參數、結果值、單位與來源 ID。

#### Scenario: Query result recorded
- **WHEN** 區間電量工具成功執行
- **THEN** 證據紀錄新增一筆含上述所有欄位的紀錄，並回傳結果 ID

### Requirement: Failures are recorded
失敗的工具呼叫 SHALL 以結構化失敗原因寫入紀錄，MUST NOT 被記為成功結果。

#### Scenario: Tool timeout
- **WHEN** 預測工具逾時
- **THEN** 證據紀錄保存 FAILURE 與原因，回答不得引用該呼叫作為數值來源

### Requirement: Internal reasoning not required
證據紀錄 MUST 保存外部工具與可核對結果，MUST NOT 要求保存 LLM 內部思考過程作為證據。

#### Scenario: Audit an answer
- **WHEN** 評分者稽核一則回答
- **THEN** 評分者可只用結果 ID 與工具紀錄重現每個數字
