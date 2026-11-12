# Spec Delta

## Purpose

定義規劃 Agent 如何理解五類用電任務、澄清模糊需求、選擇工具與遵守工具呼叫上限；LLM 只負責協調，不自行產生計算結果（模組 ②，對應 R01、R06）。

## ADDED Requirements

### Requirement: Five supported task types
系統 SHALL 支援查詢、比較、異常候選、下一小時預測與檢查建議五類任務，並將每個需求歸入其一或要求澄清。

#### Scenario: Comparison task routed to tools
- **WHEN** 使用者問「昨天比前一天多用多少電？」
- **THEN** Agent 選用比較工具，取得兩日電量與差異後才產生回答草稿

### Requirement: Numbers come only from tools
Agent MUST NOT 在回答中輸出任何未出現在證據紀錄中的電量、差值、比例或預測值。

#### Scenario: LLM-generated number rejected
- **WHEN** 回答草稿包含一個沒有對應結果 ID 的數值
- **THEN** 該草稿不得直接輸出，必須進入回答檢查與修正流程

### Requirement: Bounded tool calls
每個任務 MUST 最多發出 8 次 Agent 工具呼叫，失敗呼叫也計入；回答修正後的工具呼叫沿用同一計數。

#### Scenario: Ninth tool call blocked
- **WHEN** 任務已累計 8 次工具呼叫且 Agent 要求第 9 次
- **THEN** 系統不執行該呼叫，改以現有證據回覆已確認部分或限制說明，並記錄原因 TOOL_BUDGET

### Requirement: Out-of-scope requests narrowed
當需求超出資料能力（單一電器成因、台灣電費、實際節電）時，Agent SHALL 澄清、縮小結論範圍或說明限制。

#### Scenario: Taiwan tariff question
- **WHEN** 使用者詢問「以台電費率這個月要繳多少錢」
- **THEN** 系統說明資料不含適用費率與帳期，不套用國外或過時費率，並詢問是否提供費率資訊

### Requirement: Service failure is reported, not fabricated
當 LLM 服務未設定或中斷時，系統 MUST 回覆服務限制並記錄未完成原因，MUST NOT 編造工具結果。

#### Scenario: LLM unavailable
- **WHEN** 雲端 LLM 服務逾時
- **THEN** 系統回覆服務暫時不可用與已完成的部分（若有），任務狀態記為 SERVICE_ERROR
