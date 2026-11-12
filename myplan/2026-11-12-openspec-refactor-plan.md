# Energy Detective — DIC3 Project Proposal Refactor（OpenSpec）

- 日期：2026-11-12
- 參考範例：huanchen1107/2026-11-11-DIC3-ProjectRefactor
- 狀態：規劃與文件重構完成；程式、模型與實驗尚未開始

## 01. 作業要求與完成對照

| # | 要求 | 產出 | 狀態 |
|---|---|---|---|
| 1 | 安裝 OpenSpec，熟悉 spec-driven development | `@fission-ai/openspec@2.0.0`；`openspec init --tools claude --language zh-TW`；`openspec/config.yaml` | ✅ |
| 2 | 釐清 A–F、5 cores、3 trade-offs、10 details | `docs/11_core_framework.md` | ✅ |
| 3 | DESIGN.md → OpenSpec workflow | `openspec/changes/build-energy-detective-agent/`（proposal／11 specs／design／tasks） | ✅ strict 驗證通過 |
| 4 | Introduction refactor | `docs/03_introduction_draft.md` | ✅（PDF 待組員更新） |
| 5 | Related Work refactor | `docs/02_literature_review.md` | ✅（[17]–[22] 待核對） |

## 02. 一句話定位

Energy Detective 是一個「LLM 只負責理解與協調、數字一律由工具計算、回答輸出前必須對證據」的家庭用電分析 Agent。

## 03. Spec-driven 對應

```text
A–F（為什麼）──► proposal.md
5 Cores（原則）─► specs/*（SHALL 需求）
3 Trade-offs ──► design.md Decisions D1–D9
10 Details ────► specs/* Scenarios（WHEN/THEN）
Evaluation ────► specs/evaluation-protocol + tasks §7
```

| Capability | 模組 | 需求 |
|---|---|---|
| replay-context | ① | R02 R04 |
| agent-orchestration | ② | R01 R06 |
| data-quality | ③ | R02 R03 |
| energy-analytics／load-forecast／anomaly-candidate | ④ | R01 R02 R04 R07 |
| energy-knowledge | ⑤ | R05 R07 |
| evidence-registry | ⑥ | R05 |
| answer-validation | ⑦ | R05 R06 R07 |
| result-presentation | ⑧ | — |
| evaluation-protocol | — | R08 |

## 04. 重構重點決策

1. 「三道防線」（工具計算、證據紀錄、回答檢查）作為解法記憶點。
2. Related Work 改為四條研究線，新增「LLM 工具使用與可靠性」，補足 AI 方法依據。
3. 新文獻從 [17] 編號，避免與 PDF 的 [10]–[16] 工具文件衝突；標記待核對。
4. RQ3 改寫為「外部回答檢查能否提升證據一致性？代價為何？」以對應兩條件對照實驗。

## 05. 下一步

1. 組員核對 [17]–[22] 原文。
2. 依新版 Markdown 更新 Proposal DOCX／PDF 第 1–3 章與 PPT。
3. git commit／push。
4. 開始實作：`/openspec-apply-change build-energy-detective-agent`（先決定 LLM 供應商與模型 ID）。
