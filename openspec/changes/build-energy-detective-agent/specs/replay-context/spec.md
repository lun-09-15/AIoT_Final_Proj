# Spec Delta

## Purpose

固定每個任務的歷史回放時點 h，統一解讀相對時間，並保證資料、特徵與模型都不使用 h 之後的資訊（模組 ①，對應 R02、R04）。

## ADDED Requirements

### Requirement: Fixed replay boundary per task
系統 SHALL 在任務開始時凍結回放時點 h（原始時鐘的小時邊界）、資料版本、模型版本與知識版本；同一任務中所有工具 MUST 使用相同情境。

#### Scenario: Context frozen at task start
- **WHEN** 使用者在回放時點 2008-03-15 14:00 提問
- **THEN** 該任務所有工具呼叫皆使用 h = 2008-03-15 14:00 與相同的資料／模型／知識版本

### Requirement: Relative time resolved against replay date
系統 SHALL 以回放日期解讀「今天」「昨天」「上週」等相對時間，MUST NOT 以系統當下日期代替。

#### Scenario: Yesterday means replay yesterday
- **WHEN** 回放時點為 2008-03-15 14:00 且使用者問「昨天用了多少電」
- **THEN** 系統查詢 2008-03-14 00:00 至 2008-03-15 00:00 的紀錄

#### Scenario: Ambiguous date triggers clarification
- **WHEN** 使用者的日期描述無法唯一解讀（例如「上次聚會那天」）
- **THEN** 系統回傳澄清問題並結束本次處理，不自行猜測日期

### Requirement: No future observation visible
系統 MUST 只讓工具讀取 timestamp < h 的觀測值；預測目標區間為 [h, h+1)。

#### Scenario: Query beyond boundary is limited
- **WHEN** 使用者查詢的區間結束時間晚於 h
- **THEN** 系統只回報 h 之前的已觀測部分，並標示區間被截斷

#### Scenario: Today means observed part only
- **WHEN** 回放時點為 14:00 且使用者問「今天用了多少電」
- **THEN** 系統回報 00:00–14:00 的已觀測電量，並說明不是全日總量
