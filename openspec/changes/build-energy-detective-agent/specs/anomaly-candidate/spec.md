# Spec Delta

## Purpose

以歷史相似時段的中位數與 MAD 標記值得檢查的用電偏離，只提供「候選」與參考證據，不判定浪費或故障（模組 ④，對應 R07）。

## ADDED Requirements

### Requirement: Reference set construction
系統 SHALL 以目標小時 s 之前 56 天內、相同時刻、相同平日／週末類型的完整小時作為參考集合，至少需 14 筆。

#### Scenario: Insufficient reference
- **WHEN** 符合條件的參考小時少於 14 筆
- **THEN** 系統回傳 INSUFFICIENT_REFERENCE，不標記候選

### Requirement: Modified MAD score
系統 SHALL 計算 M = 0.6745 × (x − median) / MAD，|M| > 3.5 標記為異常候選，並回傳中位數、MAD、樣本數與分數。

#### Scenario: High usage flagged
- **WHEN** 目標小時的修正 MAD 分數為 4.2
- **THEN** 系統標記 ANOMALY_CANDIDATE 並附 no_confirmed_cause = true

#### Scenario: Zero MAD
- **WHEN** 參考集合的 MAD 為 0
- **THEN** 系統只回報與中位數的差異與 ZERO_MAD，不以任意小數強行計算分數

### Requirement: Candidate is not a cause
回答 MUST NOT 把異常候選描述為浪費、故障或特定行為；原始高值 MUST 保留。

#### Scenario: Party night
- **WHEN** 使用者表示高用電當晚家中有聚會
- **THEN** 系統保留該紀錄、標記情境，並說明這是可解釋的活動而非故障
