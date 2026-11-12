# Spec Delta

## Purpose

以使用者可理解的方式呈現通過檢查的回答、圖表、證據與限制，並清楚區分歷史觀測、預測與資料不足狀態（模組 ⑧）。

## ADDED Requirements

### Requirement: Answer with expandable evidence
介面 SHALL 顯示回答與圖表，並可展開查看時間區間、方法、資料涵蓋率與來源 ID。

#### Scenario: Expand evidence
- **WHEN** 使用者點開回答下方的「依據」
- **THEN** 介面顯示該回答引用的每個結果 ID 及其區間、方法與涵蓋率

### Requirement: Observation, forecast and hypothesis labelled
回答 MUST 以不同標記區分直接觀察、模型預測與原因假設。

#### Scenario: Mixed answer
- **WHEN** 回答同時包含昨日電量與下一小時預測
- **THEN** 兩者以「觀測」「預測」標籤分開呈現

### Requirement: Charts share result IDs with text
圖表與文字 MUST 由同一結果 ID 產生，不得出現不同日期或數值來源。

#### Scenario: Chart date consistency
- **WHEN** 回答文字引用 2008-03-14 的電量
- **THEN** 對應圖表的資料來源為同一結果 ID 與同一日期
