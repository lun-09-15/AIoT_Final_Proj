# Spec Delta

## Purpose

定義可重現的分層評估：預測誤差、任務正確性與證據一致性，並以有／無外部回答檢查的對照條件量化效益與成本（對應 R08、RQ1–RQ3）。

## ADDED Requirements

### Requirement: Temporal split without leakage
預測評估 SHALL 依時間順序切分 70% 訓練、15% 驗證、15% 測試；測試期 MUST NOT 調參。

#### Scenario: Frozen before test
- **WHEN** 模型參數在驗證期確定
- **THEN** 參數與特徵設定於測試前凍結並記錄，測試結果不回頭修改設定

### Requirement: Forecast metrics on common points
RF 與兩個基準 SHALL 在共同可比較時點計算 MAE 與 RMSE（kWh），並報告各方法可用率與樣本數。

#### Scenario: Unequal availability
- **WHEN** RF 因特徵不完整而在部分時點不可用
- **THEN** 指標只在三方法皆可用的時點比較，另報各自可用率

### Requirement: Frozen task set and two conditions
Agent 評估 SHALL 使用 10 題獨立試測（不計分）與 50 題正式題（五類各 6 一般＋4 邊界），在「無外部檢查」與「有外部檢查」兩條件下各執行 3 次。

#### Scenario: Same settings across conditions
- **WHEN** 執行條件 A 與 B
- **THEN** 兩條件使用相同 LLM 版本、工具、知識、資料、題目與工具上限，只差在是否啟用回答檢查與修正

### Requirement: Report all runs and costs
評估 MUST 報告每次執行結果（不只最佳次）、時間、工具呼叫數、修正次數與模型用量。

#### Scenario: Condition B is slower
- **WHEN** 條件 B 正確率未提升但延遲增加
- **THEN** 結果如實報告，不刪除或重跑以取得較佳數字

### Requirement: No energy-saving claim
評估結論 MUST NOT 宣稱實際節電、省費或減碳成效。

#### Scenario: Writing conclusions
- **WHEN** 撰寫期末報告結論
- **THEN** 結論只陳述分析與回答品質，並說明節電成效需介入前後量測或 RCT 驗證
