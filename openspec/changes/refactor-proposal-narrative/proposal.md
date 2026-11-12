# Proposal: refactor-proposal-narrative

## Why

期中 Proposal 的研究敘事分散在 PDF、PPT 與多份 docs，Abstract、Introduction、Related Work 與 Deep Research 的說法不完全一致，且 Introduction／Related Work 偏「逐篇介紹」，說服力不足。DIC3 要求以 OpenSpec（spec-driven development）重構提案，因此需要一份統一的研究骨架，讓文件、簡報與系統規格共用同一套編號與主張。

## What Changes

- 新增 `docs/11_core_framework.md`：A–F 摘要、300 字中文摘要、IEEE-style 英文摘要、5 Cores（M1–M5）、3 Trade-offs（C1–C3）、10 Details（Q01–Q10），以及 A–F × Core × Trade-off × Spec 追溯表。
- 重構 `docs/03_introduction_draft.md`：保留 A–F 段落骨架，改為「證據 → 痛點 → 三類錯誤 → 研究線缺口表 → 三道防線 → RQ 對照」。
- 重構 `docs/02_literature_review.md`：改為四條研究線（行為回饋、負載預測、能源 LLM Agent、LLM 工具與可靠性），新增 [17]–[22] 與功能比較矩陣，保留原 [1]–[9] 核對紀錄。
- `DESIGN.md` 開頭加註：設計已轉為 OpenSpec change `build-energy-detective-agent`。
- `README.md` 新增 OpenSpec 工作流程說明；`myplan/` 新增本次重構紀錄。

**Out of scope**：不修改 Proposal PDF／DOCX／PPTX 本體（由組員依新文字更新）；不改變系統行為需求（行為規格在 `build-energy-detective-agent`）。

## Capabilities

### New Capabilities

（無；本 change 只調整研究文件，不新增系統行為，`.openspec.yaml` 設定 `skip_specs: true`。）

### Modified Capabilities

（無。）

## Impact

- 文件：`docs/02_literature_review.md`、`docs/03_introduction_draft.md`、`docs/11_core_framework.md`、`DESIGN.md`、`README.md`、`myplan/`。
- 交付物：期末 PDF／PPT 的 Abstract、Introduction、Related Work 章節需依新版文字更新。
- 新增文獻 [17]–[22] 需組員核對原文後才能放入正式 PDF。
