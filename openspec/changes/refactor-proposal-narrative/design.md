# Design: refactor-proposal-narrative

## Context

課程流程為：NBLM 解析提案 → 資訊圖表 → 以最新研究補強 A–F → 300 字摘要 → IEEE Transactions 風格摘要 → OpenSpec 重構。範例 repo（huanchen1107/2026-11-11-DIC3-ProjectRefactor）以 `myplan/` 保存對話決策，並把「核心創新」寫成可驗證的研究假設。本專案已有完整的 Deep Research（M1–M5、C1–C3、Q01–Q10），缺的是把它們串成一條敘事主線，並與系統規格對齊。

## Goals / Non-Goals

**Goals:**
- 一句話定位 + A–F 六句主張，所有文件與簡報共用。
- 5 Cores → 設計原則、3 Trade-offs → 設計決策、10 Details → 可測試 Scenario，三者可追溯到 OpenSpec specs。
- Introduction 與 Related Work 由「描述」轉為「論證」。

**Non-Goals:**
- 新增未核對的實證數據或改變研究範圍。
- 直接修改 PDF／DOCX／PPTX 二進位檔。

## Decisions

### N1. A–F 作為唯一敘事骨架
Abstract、Introduction、PPT 都用 A（重要）→ B（挑戰）→ C（解法）→ D（方法）→ E（評估）→ F（預期）。Introduction 的 B/C/D/E/F 子標題對應 Background／Problem／Limitations／Innovation／Contributions，與 Abstract 一一對照。

### N2. 「三道防線」作為解法的記憶點
工具計算、證據紀錄、回答檢查——對應 design D1／D2／D3 與模組 ④⑥⑦，取代原本較抽象的「回答可靠性與證據可追溯性」敘述（後者保留為關鍵詞）。

### N3. Related Work 改為四條研究線
每條研究線固定三段：已做到 → 尚缺 → 對本專案的意義；最後以功能比較矩陣與 Gap 表收斂。新增「LLM 工具使用與可靠性」研究線，補足 AI 端方法依據（ReAct、Toolformer、自我修正侷限、CoVe、Self-Refine），並以 NILM 經典文獻說明設備粒度限制。

### N4. 新文獻編號接續 [17] 起
Proposal PDF 已用 [10]–[16] 引用工具文件；新文獻從 [17] 起編號避免衝突。新增文獻標記「待核對」，沿用團隊既有的原文核對流程。

### N5. RQ3 改寫為對照實驗可回答的形式
「建議是否有證據支持」→「外部回答檢查能否提升證據一致性與限制處理？代價為何？」，直接對應評估的兩條件設計。

## Risks / Trade-offs

- **強化說服力 vs 不誇大**：新增願景句與「三道防線」較有力，但仍保留「不主張首次」「不宣稱節電」等界線。
- **新增文獻 vs 核對成本**：AI 可靠性文獻讓論證更完整，但需組員額外核對 6 篇原文。
- **Markdown 與正式 PDF 可能不同步**：以 Markdown 為來源，PDF 更新列為 tasks。
