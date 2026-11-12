# Spec Delta

## Purpose

提供約 10 條附來源的能源知識條目，讓 Agent 解釋分析結果時有可查核依據，並明確列出每條知識不可推論的事項（模組 ⑤，對應 R05、R07）。

## ADDED Requirements

### Requirement: Knowledge item structure
每條知識條目 SHALL 包含 ID、定義、適用條件、不可推論事項與可獨立查核的來源。

#### Scenario: Item lookup
- **WHEN** Agent 檢索「功率與電量」概念
- **THEN** 回傳條目含 ID（如 K01）、定義、適用條件、不可推論事項與來源

### Requirement: No fabricated retrieval
當檢索不到相符條目時，系統 MUST 回報無相符知識，MUST NOT 編造引用。

#### Scenario: No matching item
- **WHEN** 使用者問到知識庫未涵蓋的熱泵效率議題
- **THEN** 系統說明目前沒有相符的有來源知識，回答不附虛構引用

### Requirement: General rule does not prove specific cause
引用一般知識 MUST NOT 被用來證明特定家庭或特定設備的成因。

#### Scenario: Load shifting claim
- **WHEN** 使用者問「把洗衣移到半夜是不是一定省錢又減碳」
- **THEN** 系統說明電量不因移時而減少，省錢與減碳需費率與碳強度資料，並引用相關知識條目
