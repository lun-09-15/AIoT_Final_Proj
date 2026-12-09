# DIC5 AI 使用過程整理（Energy Detective）

> 本文件是**對話過程的整理**，不是逐字稿；完整原始對話紀錄另附。
> 使用工具：Claude Code（Claude Opus 5.5），日期：2026-12-09。
> 第 1 節「是否採納」欄與第 5 節由組員填寫。

## 1. 對話紀錄

> 第 0 列為初始指令，第 1–8 列為追問；「我問的問題」與「AI 回答重點」依實際對話整理；「是否採納」由組員填寫。

| # | 我問的問題 | AI 回答重點 | 我是否採納／修改了什麼 |
|---|---|---|---|
| 0 | （初始指令）DIC5 — proposed scheme with advanced core techniques：1. Identify which success path for AI techniques；2. Find potential techniques for you to use and article summary table；繳交：對話、Intro／Related Work／Proposed Scheme 段落、article summary table 與資訊圖表 | AI 先讀課程規範、A2Z outline、DietSense 範例與既有專案文件；整理 S1–S6 六條 success path，判定主路徑為 S4 Act + S5 Verify；列出 T1–T11 技術與分級、新增 18 篇 Article Summary Table、Intro／Related Work／Proposed Scheme 段落、Algorithm 5 與資訊圖表（詳見第 2–4 節）。 | |
| 1 | 為什麼不用 Vector DB 做 RAG？10 條知識用關鍵詞檢索夠嗎？ | 規模小，人工標概念即可；關鍵詞檢索確定、可測試、可追溯。同義詞問題改由 LLM 透過 Function Calling 從 10 個概念 ID（enum）中選擇。升級條件：知識超過約 100 條，或試測命中率低於門檻時，改用 BM25 + embedding 混合檢索。 | |
| 2 | CRITIC 和 Chain-of-Verification 差在哪？為什麼採用 CRITIC？ | CoVe 以模型自身知識驗證；CRITIC 以外部工具回饋驗證。本專案的正確值在工具結果（證據紀錄）裡，且無外部回饋的自我修正常無效 [19]，故採 CRITIC 思路；進一步由規則（而非 LLM）產生問題清單，避免評語本身出錯。 | |
| 3 | Algorithm 5 第 9 行的 tolerance 要設多少？四捨五入怎麼處理？ | tolerance 只涵蓋四捨五入：取顯示精度最後一位的一半（kWh 小數 2 位 → 0.005；百分比小數 1 位 → 0.05 個百分點），另加 1e-9；不用相對誤差 5%。更好的做法：LLM 以 {證據ID.value} 佔位，數字由程式格式化填入。 | |
| 4 | pass^3 怎麼計算？跟一般正確率有什麼不同？ | 每題 n 次中 c 次成功，pass^k = C(c,k)/C(n,k) 再取平均；n=k=3 時須 3 次全對。範例：40 題全對、10 題 2/3 → 一般正確率 93.3%、pass@3 100%、pass^3 80%。建議 A／B 兩條件都畫 pass^1–pass^3 曲線。 | |
| 5 | 老師問「外部驗證會不會讓系統太常拒答」，怎麼回答？ | 承認會，這是會量測的取捨（C3）。30 題一般題與 20 題邊界題分開統計不必要拒答率與適當限制率；失敗時先修正 1 次，再降級為 PARTIAL；以規則名稱找出造成拒答的原因，但只在 10 題試測階段調整。 | |
| 6 | 把 Chronos 從 Stretch 改成 Core 會有什麼影響？ | 影響運算部署、回放邊界、預訓練資料污染風險（需確認是否含 UCI 資料）、可解釋性、評估工作量與時程風險；Chronos 的分位數輸出可部分取代 EnbPI。建議折衷「離線 Core、線上 Stretch」：RQ1 加入比較，Agent 線上仍用 RF。 | |
| 7 | 為什麼不讓 LLM 自己寫程式分析？ | 結果不可重現（[4] 的正確率約 77%／49%）；能源語意錯誤（kW 未換算 kWh、缺值當 0、讀到 h 之後的資料）不會報錯；輸出格式不固定，無法寫進證據紀錄；需沙箱且增加成本。改用 PAL 思想的預寫、經測試工具；超出範圍時回 LIMITED 或新增工具。 | |
| 8 | 把 Article Summary Table 改成英文版 | AI 在 docs/12 新增 §3.4 英文版表格（18 篇、八欄），保留中文版，並重新產生 Word 檔。 | |

## 2. AI 先讀了哪些既有資料

AI 沒有從零開始寫，而是先讀了專案中已有的內容，確保新內容與期中 Proposal 一致：

| 資料 | 用途 |
|---|---|
| 期末專題提案作業規範.pdf | 確認 Article Summary Table 八欄格式、Proposed Scheme 需要架構圖、流程圖與有行號的虛擬碼 |
| A2Z outline example.pdf | Proposed Scheme 的 PA–PM 結構 |
| DietSense資訊圖表.png | 資訊圖表的版面參考 |
| README.md、docs/00_decisions.md | 專案範圍與已做的設計決策 |
| docs/02_literature_review.md | 既有文獻 [1]–[22]，新文獻從 [23] 接續編號 |
| docs/07_proposed_scheme.md、docs/11_core_framework.md | 八模組架構、Algorithm 1–4、5 Cores／3 Trade-offs |

## 3. AI 的判斷過程

### 3.1 「Success path」的定義
課程檔案中找不到老師對「success path」的定義，AI 因此自行整理六條路徑（S1 Scale、S2 Adapt、S3 Ground、S4 Act、S5 Verify、S6 Specialize），並在回覆中說明這是它的假設，如與上課內容不同只需替換名稱。

### 3.2 判定結果與理由
- **主路徑：S4 Act + S5 Verify**（可驗證的工具增強 Agent）。
  - 能源 Agent 讓 LLM 生成分析程式時，正確率約 77%（分析）、49%（成本）且有重現性問題 [4] → 計算交給預寫工具。
  - 缺乏外部回饋時 LLM 自我修正常無效 [19]，有工具回饋時有效 [27] → 以證據紀錄做外部驗證。
- **輔助：S6 Specialize**（RF + 兩基準、MAD 異常候選）、**輕量 S3 Ground**（約 10 條知識）。
- **不採用：S1 Scale、S2 Adapt**：資源不可行；UCI 資料沒有 QA 標註與故障標籤 [7]。

### 3.3 技術篩選
AI 列出 11 項候選技術（T1–T11），依 Core／Enhancement／Stretch／Deferred 分級，並對應到架構模組 ①–⑧。被排除的技術（Self-consistency、LoRA、Multi-agent）也寫出排除理由。

### 3.4 新增設計
在既有 Algorithm 1–4 之外，新增 **Algorithm 5：Claim-level Evidence Validation**，把模組 ⑦ 的檢查規則（單位、時間、數值、方向、零分母、完整性、設備群粒度）寫成有行號的虛擬碼。

## 4. 產出檔案

| 檔案 | 內容 |
|---|---|
| docs/12_success_path_and_core_techniques.md | 完整內容：success path、技術清單、Article Summary Table（新增 18 篇）、Intro／Related Work／Proposed Scheme 段落、Algorithm 5 |
| deliverables/DIC5_Success_Path_Core_Techniques.docx | 上述內容的 Word 版，含資訊圖表 |
| deliverables/DIC5_Infographic.png | 資訊圖表（8 區塊） |
| docs/diagrams/dic5_infographic.html | 資訊圖表原始檔，可修改後重新輸出 |

過程中 AI 檢查了資訊圖表的輸出結果，發現標題換行後修正版面；之後依我的指示 commit 並 push 到 GitHub（commit a86d1f9）。

追問階段（見第 1 節）AI 另在 docs/12 新增 §3.4 英文版 Article Summary Table，並更新 Word 檔；最後依我的指示再次 commit 與 push。

### 4.1 我沒有接受的要求
我曾請 AI 把對話紀錄「改成看起來比較正常的對話」。AI 拒絕編造紀錄，說明對話紀錄是使用 AI 的證明、偽造等同造假，改為建議：(1) 繼續真實的追問對話；(2) 撰寫本份過程整理。

## 5. 我自己的檢查與修改（組員填寫）

| 項目 | 檢查結果 | 檢查者 |
|---|---|---|
| 文獻 [23]–[40] 年份、會議、引述內容是否與原文一致 | | |
| 「success path」定義是否與上課內容一致；不一致時如何調整 | | |
| Article Summary Table 內容是否正確 | | |
| 資訊圖表是否需要調整 | | |
| 其他修改 | | |
