# DIC5：AI Success Path 與 Advanced Core Techniques

> 作業：DIC5 — Proposed scheme with advanced core techniques
> ① 判定 Energy Detective 走哪一條 AI 技術成功路徑（success path）；② 找出可用的進階核心技術，整理 Article Summary Table；③ 產出可直接併入期末報告 Introduction／Related Work／Proposed Scheme 的段落與資訊圖表。
> 引用編號延續 [02_literature_review.md](02_literature_review.md)：[1]–[22] 沿用，本文件新增 [23]–[40]。新增文獻**放入正式 PDF 前仍需組員依原文核對**年份、出處與引述內容。所有成效仍為 **Expected**。

---

## 1. AI 技術的六條成功路徑（Success Paths）

近年 AI 系統能在實際應用中「做對事」，大致沿著六條路徑取得成功。每條路徑解決的瓶頸不同，需要的資源也不同：

| 路徑 | 核心想法 | 代表技術 | 解決的瓶頸 | 需要的資源 |
|---|---|---|---|---|
| **S1 Scale** 規模化 | 更大模型、更多資料、更多算力 | Scaling laws [23] | 通用能力 | 巨量資料與算力（學生專題不可行） |
| **S2 Adapt** 調適 | 以領域資料微調模型 | LoRA [24]、SFT／RLHF | 領域語氣、格式、專業詞 | 大量高品質標註資料 |
| **S3 Ground** 知識接地 | 回答前先檢索可信知識 | RAG [25] | 知識過時、無出處 | 可信知識庫與檢索 |
| **S4 Act** 工具與行動 | LLM 協調，計算／查詢交給工具或程式 | ReAct [17]、Toolformer [18]、PAL [26]、Function Calling [36] | LLM 心算錯誤、無法存取資料 | 定義清楚的工具契約 |
| **S5 Verify** 外部驗證 | 輸出前以外部訊號檢查並修正 | CRITIC [27]、CoVe [20]、引用評估 [28][29] | 幻覺、流暢但錯誤 | 可對照的證據與檢查規則 |
| **S6 Specialize** 專用模型 | 數值子問題交給成熟的專用 ML | 樹模型 [32]、時序基礎模型 [33][34] | 表格／時序預測精度 | 歷史資料與基準比較 |

> 另有一條橫跨所有路徑的原則：**Evaluate**（以評估驅動開發）。沒有可重現的評估，任何路徑都無法證明成功 [30][31]。

### 1.1 Energy Detective 走哪一條路？

**主路徑：S4 Act + S5 Verify —「可驗證的工具增強 Agent」（Verified Tool-Augmented Agent）**
**輔助路徑：S6 Specialize（預測與異常）＋ 輕量 S3 Ground（約 10 條能源知識）**
**不採用：S1 Scale、S2 Adapt**

| 路徑 | 本專案判定 | 理由（證據） |
|---|---|---|
| S1 Scale | ✗ 不採用 | 直接使用雲端 LLM API 即可取得通用能力；自行擴大模型不在專題資源範圍內。 |
| S2 Adapt | ✗ 不採用 | UCI 資料沒有「問題—正確回答」標註，也沒有故障標籤 [7]；微調無法保證數字正確，且每次換模型都要重訓 [24]。 |
| S3 Ground | △ 輕量採用 | 只需約 10 條有來源的能源知識（kW／kWh、設備群界線、費率不可推論等），以概念／關鍵詞檢索即可，不需要 Vector DB [25]。 |
| **S4 Act** | **✓ 核心** | 能源 Agent 讓 LLM 生成分析程式時，正確率僅約 77%（分析）、49%（成本），且有重現性問題 [4]；把計算交給固定工具可消除心算與程式生成的不穩定 [18][26]。 |
| **S5 Verify** | **✓ 核心** | 缺乏外部回饋時 LLM 自我修正常無效 [19]；以工具或外部訊號進行檢查才能有效修正 [27]。本專案以「證據紀錄」作為外部訊號，逐項核對回答。 |
| S6 Specialize | ✓ 輔助 | 表格型資料上樹模型仍常優於深度學習 [32]，因此以 RF 對照 Persistence／Daily Seasonal Naive；時序基礎模型 [33][34] 列為零樣本比較候選。 |

**一句話**：Energy Detective 不追求「更大的模型」或「更懂能源的模型」，而是讓**現成的 LLM 只負責理解與協調、確定性工具負責計算、外部驗證器負責把關**——成功來自架構，不來自模型本身。

### 1.2 為什麼這條路適合本專案（四個條件）

1. **答案可被確定性計算**：電量、差值、異常分數都有唯一正確值 → 適合 S4（工具算）而非 S2（模型學）。
2. **錯誤代價在「數字與時間」**：kW／kWh 混淆、日期錯置、方向寫反，這類錯誤可由規則檢出 → 適合 S5。
3. **缺少監督標註**：無 QA 標註、無故障標籤 → S2 不可行；S5 的規則檢查不需要標註。
4. **需要可追溯**：每個數字要能回到結果 ID → S4 的工具輸出天然可記錄，S5 再檢查引用。

---

## 2. Advanced Core Techniques（候選技術與採用決策）

依「必須採用 Core／增強 Enhancement／延伸 Stretch／暫不採用 Deferred」分級，並對應架構模組 ①–⑧ 與 OpenSpec capability。

| # | 技術 | 路徑 | 在本專案的用法 | 模組／capability | 文獻 | 分級 |
|---|---|---|---|---|---|---|
| T1 | **原生 Function Calling + JSON Schema 結構化輸出** | S4 | 工具參數、Agent 動作（CLARIFY／TOOL／DRAFT）與回答草稿全部用 JSON Schema 限制，避免自由文字解析錯誤 | ②③④⑤ `agent-orchestration` | [5][36] | Core |
| T2 | **有上限的 ReAct 迴圈** | S4 | 推理—工具—觀察交錯，最多 8 次工具呼叫；採「workflow 骨架 + agent 自主選工具」的混合設計 | ② `agent-orchestration` | [17][37] | Core |
| T3 | **計算外包給確定性工具（PAL 思想、預寫工具）** | S4 | 借用 PAL「讓程式算」的想法，但工具是**預先撰寫並測試**的函式，不讓 LLM 臨場生成程式，以解決 [4] 的重現性問題 | ③④ `energy-analytics` | [4][18][26] | Core |
| T4 | **工具互動式外部驗證（CRITIC 型）** | S5 | ⑦ 驗證器以證據紀錄為外部訊號，核對數字、單位、時間、方向、引用；不通過則把問題清單回饋 Agent 修正 1 次 | ⑦ `answer-validation` | [19][20][27] | Core |
| T5 | **Claim 拆解 + 引用綁定（Atomic claims & citations）** | S5 | 草稿中的每個數值主張拆成 atomic claim 並綁定 evidence ID；評估 citation precision／recall | ⑥⑦ `evidence-registry` | [28][29] | Core |
| T6 | **Robust 異常分數（Modified z-score／MAD）** | S6 | 同時刻、同日型 56 天歷史的中位數與 MAD，\|M\|>3.5 標為候選；Isolation Forest 作為消融比較 | ④ `anomaly-candidate` | [39][40] | Core |
| T7 | **樹模型預測 + 強基準** | S6 | RF 使用 lag／移動統計／日曆特徵；必須與 Persistence、Daily Seasonal Naive 比較 | ④ `load-forecast` | [6][9][32] | Core |
| T8 | **輕量知識接地（Concept/Keyword RAG）** | S3 | 約 10 條附來源與「不可推論事項」的能源知識；回答引用知識 ID | ⑤ `energy-knowledge` | [25] | Enhancement |
| T9 | **可靠性評估：pass^k + Rubric 評審** | Evaluate | 每題 3 次執行，報告 pass^3（三次皆正確）衡量穩定性；建議品質用 rubric，LLM 評審僅作輔助並由人工抽查 | `evaluation-protocol` | [30][31] | Enhancement |
| T10 | **時序基礎模型零樣本預測** | S6 | Chronos／TimesFM 不訓練直接預測，作為 RF 以外的額外對照 | ④ `load-forecast` | [33][34] | Stretch |
| T11 | **Conformal 預測區間** | S6 | 以 EnbPI 為下一小時預測加上有覆蓋保證的區間，取代「只給點估計」 | ④ `load-forecast` | [35] | Stretch |
| — | Self-consistency 多次投票 | S5 | 成本約 ×k，且對「可確定計算」的任務增益有限 → 暫不採用 | — | [38] | Deferred |
| — | 領域微調（LoRA／SFT） | S2 | 無 QA 標註；理由見 §1.1 | — | [24] | Deferred |
| — | Multi-agent | S4 | 任務單純、成本與除錯難度上升；單一規劃 Agent 已足夠 [37] | — | [37] | Deferred |

### 2.1 技術組合後的「三道防線」

```text
使用者問題 ─► ② Planner (T1 結構化動作, T2 ≤8 ReAct)
                 │
                 ├─► ③④ 確定性工具 (T3 預寫工具, T6 MAD, T7 RF/T10/T11)
                 ├─► ⑤ 能源知識 (T8)
                 ▼
              ⑥ 證據紀錄 ── 每筆結果有 evidence ID
                 ▼
              ⑦ 外部驗證 (T4 CRITIC 型 + T5 claim/citation) ──不通過且未修正過──► 回到 ②（1 次）
                 ▼ 通過 / 降級
              ⑧ 呈現：回答 + 圖表 + 證據 + 限制
評估：T9 pass^k、citation precision/recall、MAE/RMSE、成本
```

---

## 3. Article Summary Table（新增技術文獻）

> 欄位依作業規範：Ref.／Year／Problem／AI Method／Domain Knowledge／Dataset／Findings／Limitation。Limitation 欄寫「對本案的限制或我們的調整」。

### 3.1 Success Path 與 Agent 技術

| Ref. | Year | Problem | AI Method | Domain Knowledge | Dataset | Findings | Limitation（對本案） |
|---|---|---|---|---|---|---|---|
| [23] Kaplan et al. | 2020 | 模型規模、資料量、算力與表現的關係？ | Transformer 語言模型 scaling 實驗 | 不適用（通用） | WebText2 等大規模語料 | Loss 隨規模呈冪次律下降 | 說明 S1 需要巨量資源；本案不走此路徑 |
| [24] Hu et al. (LoRA) | 2022 | 如何低成本微調大模型？ | 低秩矩陣調適（LoRA） | 不適用（通用） | GLUE、E2E、WikiSQL 等 | 少量可訓練參數即接近全量微調 | 仍需標註資料；UCI 無 QA 標註 → S2 暫不採用 |
| [25] Lewis et al. (RAG) | 2020 | 如何讓生成模型使用外部知識？ | 檢索器 + 生成器聯合 | 不適用（通用） | Natural Questions、TriviaQA 等 | 知識密集任務表現提升，且可更新知識 | 本案知識僅約 10 條，採概念／關鍵詞檢索，不需 dense retriever |
| [26] Gao et al. (PAL) | 2023 | LLM 算術與符號推理常出錯 | LLM 寫程式、交給直譯器執行 | 不適用（通用） | GSM8K、BIG-Bench Hard 等 | 計算外包給程式明顯優於純文字推理 | 生成程式有重現性風險 [4]；本案改用預寫、可測試的工具 |
| [36] Willard & Louf | 2023 | 如何保證 LLM 輸出符合格式？ | 以有限狀態機進行受限解碼（regex／JSON Schema） | 不適用（通用） | 格式化生成任務 | 可高效保證輸出符合語法結構 | 只保證格式不保證內容正確 → 仍需 T4 驗證 |
| [37] Anthropic | 2024 | 何時該用 workflow、何時該用自主 agent？ | 業界設計指引：prompt chaining、routing、evaluator-optimizer、agents | 不適用（通用） | 實務案例（非實驗） | 建議從最簡單可行的設計開始，只在必要時增加自主性 | 非同儕審查；作為「單一 Agent + 有上限迴圈 + evaluator」的設計依據 |

### 3.2 驗證、引用與評估

| Ref. | Year | Problem | AI Method | Domain Knowledge | Dataset | Findings | Limitation（對本案） |
|---|---|---|---|---|---|---|---|
| [27] Gou et al. (CRITIC) | 2024 | LLM 能否藉由工具回饋自我修正？ | 生成 → 以搜尋／程式等工具檢查 → 修正 | 不適用（通用） | QA、數學程式合成、毒性降低任務 | 有外部工具回饋的修正有效，純內在修正效果有限 | 檢查訊號來自通用工具；本案改用能源證據紀錄與單位／時間規則 |
| [28] Gao et al. (ALCE) | 2023 | 如何讓 LLM 產生帶引用的回答並評估？ | 帶引用生成 + citation recall／precision 自動評估 | 不適用（通用） | ASQA、QAMPARI、ELI5 | 現有模型引用支持度仍不足 | 以文件為證據；本案證據是工具結果 ID，評估指標可直接沿用 |
| [29] Min et al. (FActScore) | 2023 | 長文生成的事實性如何細粒度評估？ | 拆成 atomic facts，逐一比對知識來源 | 不適用（通用） | 人物傳記生成 | 整段評分會掩蓋部分錯誤，atomic 評分更精確 | 原以 Wikipedia 驗證；本案以 atomic claim 對照數值證據 |
| [30] Yao et al. (τ-bench) | 2024 | 工具型 Agent 在多次執行下是否穩定可靠？ | 模擬使用者 + 工具 + 規則；pass^k 指標 | 零售、航空客服規則 | τ-retail、τ-airline | 單次成功率高的 Agent，pass^k 隨 k 明顯下降 | 客服領域；本案沿用 pass^k 概念評估 3 次重複執行的一致性 |
| [31] Zheng et al. | 2023 | LLM 能否當作評審？ | LLM-as-a-Judge、成對比較 | 不適用（通用） | MT-Bench、Chatbot Arena | 強模型評審與人類偏好一致度高，但有位置與冗長偏誤 | 只作建議品質輔助評分；數字正確性以規則判定，並人工抽查 |
| [38] Wang et al. | 2023 | 如何提升 LLM 推理穩定度？ | Self-consistency：多條推理取多數 | 不適用（通用） | GSM8K、SVAMP 等 | 多數投票顯著提升推理正確率 | 成本 ×k；本案數值由工具計算，增益有限 → Deferred |

### 3.3 能源時序：預測、不確定性與異常

| Ref. | Year | Problem | AI Method | Domain Knowledge | Dataset | Findings | Limitation（對本案） |
|---|---|---|---|---|---|---|---|
| [32] Grinsztajn et al. | 2022 | 為何表格資料上樹模型仍常勝過深度學習？ | Benchmark：RF、XGBoost vs MLP、Transformer 類 | 不適用（表格資料特性） | 45 個中型表格資料集 | 中型表格資料上樹模型仍具優勢 | 非能源時序；作為本案以 RF 為主模型的理由之一 |
| [33] Ansari et al. (Chronos) | 2024 | 時序能否有通用預訓練模型？ | 時序數值量化後以 T5 語言模型訓練 | 時序資料（含能源類） | 多來源公開時序資料（含合成資料） | 多數未見資料集上零樣本表現具競爭力 | 推論成本高於 RF；列為 Stretch 對照，須在相同回放切分下比較 |
| [34] Das et al. (TimesFM) | 2024 | 單一模型能否零樣本預測多種時序？ | Decoder-only patched Transformer | 時序資料（含電力負載類） | Google Trends、Wiki 瀏覽量與合成資料預訓練 | 零樣本表現接近各資料集監督式模型 | 同上；需確認授權與模型版本後再比較 |
| [35] Xu & Xie (EnbPI) | 2021 | 時序資料不滿足可交換性，如何給預測區間？ | Ensemble + conformal prediction | 能源（含太陽能、風電）等時序 | 再生能源與其他時序資料 | 在近似條件下提供覆蓋近似保證的區間 | 本案初版只給點估計；EnbPI 列為 Stretch |
| [39] Iglewicz & Hoaglin | 1993 | 如何以穩健方法偵測離群值？ | Modified z-score：0.6745(x−median)/MAD，\|M\|>3.5 | 統計品質管制 | 書籍（方法論） | 中位數／MAD 不受極端值拉動 | 只標統計偏離，不代表故障；本案標為「異常候選」 |
| [40] Liu et al. (Isolation Forest) | 2008 | 如何不建模正常分佈而直接隔離異常？ | 隨機切分樹，路徑越短越異常 | 不適用（通用） | 多個 UCI 等基準資料集 | 線性時間、高維資料效果佳 | 無真實異常標籤時難以評估；只作 MAD 的消融對照 |

### 3.4 Article Summary Table (English Version)

> Same content as §3.1–3.3 for the English report. The Limitation column states the limitation for this project or how we adapt the method.

| Ref. | Year | Problem | AI Method | Domain Knowledge | Dataset | Findings | Limitation (for this project) |
|---|---|---|---|---|---|---|---|
| [23] Kaplan et al. | 2020 | How do model size, data and compute relate to performance? | Scaling experiments on Transformer language models | N/A (general) | Large-scale corpora such as WebText2 | Loss decreases as a power law of scale | Shows that S1 needs massive resources; not pursued |
| [24] Hu et al. (LoRA) | 2022 | How to fine-tune large models at low cost? | Low-rank adaptation (LoRA) | N/A (general) | GLUE, E2E, WikiSQL, etc. | Few trainable parameters approach full fine-tuning | Still needs labeled data; UCI has no QA labels, so S2 is deferred |
| [25] Lewis et al. (RAG) | 2020 | How can generative models use external knowledge? | Joint retriever + generator | N/A (general) | Natural Questions, TriviaQA, etc. | Better knowledge-intensive performance; knowledge is updatable | Only ~10 knowledge entries here; concept/keyword retrieval instead of a dense retriever |
| [26] Gao et al. (PAL) | 2023 | LLMs make arithmetic and symbolic reasoning errors | LLM writes programs executed by an interpreter | N/A (general) | GSM8K, BIG-Bench Hard, etc. | Offloading computation to code clearly beats text-only reasoning | Generated code risks irreproducibility [4]; we use pre-written, tested tools |
| [36] Willard & Louf | 2023 | How to guarantee LLM output follows a format? | Finite-state-machine constrained decoding (regex / JSON Schema) | N/A (general) | Structured generation tasks | Efficiently guarantees syntactically valid output | Guarantees format, not correctness; T4 validation still required |
| [37] Anthropic | 2024 | When to use workflows versus autonomous agents? | Industry guidance: prompt chaining, routing, evaluator-optimizer, agents | N/A (general) | Practical cases (no experiments) | Start with the simplest workable design; add autonomy only when needed | Not peer-reviewed; basis for single agent + bounded loop + evaluator |
| [27] Gou et al. (CRITIC) | 2024 | Can LLMs self-correct using tool feedback? | Generate → critique with tools (search, code) → revise | N/A (general) | QA, mathematical program synthesis, toxicity reduction | Tool-based correction is effective; intrinsic correction is limited | Uses general tools; we use the energy evidence registry and unit/time rules |
| [28] Gao et al. (ALCE) | 2023 | How to make LLMs cite sources and evaluate citations? | Citation generation + automatic citation recall/precision | N/A (general) | ASQA, QAMPARI, ELI5 | Current models often lack full citation support | Evidence is documents; ours is tool result IDs, but the metrics transfer directly |
| [29] Min et al. (FActScore) | 2023 | How to evaluate factuality of long-form text at fine granularity? | Split into atomic facts and check each against a knowledge source | N/A (general) | Biography generation | Whole-text scoring hides partial errors; atomic scoring is more precise | Verified against Wikipedia; we check atomic claims against numeric evidence |
| [30] Yao et al. (τ-bench) | 2024 | Are tool agents reliable across repeated runs? | Simulated user + tools + policies; pass^k metric | Retail and airline customer-service policies | τ-retail, τ-airline | Agents with high single-run success drop sharply in pass^k | Customer-service domain; we adopt pass^k for our 3 repeated runs |
| [31] Zheng et al. | 2023 | Can LLMs serve as judges? | LLM-as-a-Judge, pairwise comparison | N/A (general) | MT-Bench, Chatbot Arena | Strong judges agree well with humans but show position and verbosity bias | Used only to assist recommendation scoring; numbers are rule-checked with human audits |
| [38] Wang et al. | 2023 | How to make LLM reasoning more stable? | Self-consistency: majority vote over reasoning paths | N/A (general) | GSM8K, SVAMP, etc. | Majority voting markedly improves reasoning accuracy | Costs ×k; numbers here are tool-computed, so gains are limited → deferred |
| [32] Grinsztajn et al. | 2022 | Why do tree models still beat deep learning on tabular data? | Benchmark: RF, XGBoost vs MLP, Transformer-style models | N/A (tabular data properties) | 45 medium-sized tabular datasets | Tree models remain advantageous on medium-sized tabular data | Not energy time series; one reason for choosing RF |
| [33] Ansari et al. (Chronos) | 2024 | Can time series have a general pretrained model? | Quantize values and train T5 language models | Time series (including energy) | Multiple public time series (incl. synthetic data) | Competitive zero-shot performance on most unseen datasets | Higher inference cost than RF; stretch comparator under the same replay split |
| [34] Das et al. (TimesFM) | 2024 | Can one model forecast diverse series zero-shot? | Decoder-only patched Transformer | Time series (including electricity load) | Pretrained on Google Trends, Wiki pageviews and synthetic data | Zero-shot accuracy close to supervised per-dataset models | Same as above; license and model version must be confirmed |
| [35] Xu & Xie (EnbPI) | 2021 | How to build prediction intervals when time series are not exchangeable? | Ensemble + conformal prediction | Time series including energy (solar, wind) | Renewable energy and other time series | Intervals with approximate coverage guarantees under mild conditions | Initial version gives point forecasts only; EnbPI is a stretch goal |
| [39] Iglewicz & Hoaglin | 1993 | How to detect outliers robustly? | Modified z-score: 0.6745(x−median)/MAD, \|M\|>3.5 | Statistical quality control | Book (methodology) | Median and MAD are not pulled by extreme values | Flags statistical deviation only, not faults; labeled "anomaly candidate" |
| [40] Liu et al. (Isolation Forest) | 2008 | How to isolate anomalies without modeling the normal distribution? | Random partition trees; shorter paths mean more anomalous | N/A (general) | Several benchmark datasets including UCI | Linear time; effective on high-dimensional data | Hard to evaluate without true anomaly labels; ablation against MAD only |

---

## 4. 可直接併入期末報告的段落

### 4.1 Introduction（補充 E. Innovation 與 F. Contributions）

**E. Innovation.** 現有能源 LLM Agent 多讓模型生成分析程式或直接以文字推理 [4][5]，其錯誤率與重現性問題已被作者揭露；而通用可靠性方法（自我修正、Chain-of-Verification）多以模型自身作為驗證者 [19][20][21]。Energy Detective 選擇「可驗證的工具增強 Agent」路線：不微調、不擴大模型，而是以結構化 Function Calling 限制 Agent 動作 [36]，以預先撰寫並測試的工具取代臨場生成程式 [26]，再以證據紀錄作為外部訊號，進行 CRITIC 型的回答檢查 [27]，並將每個數值主張拆成可引用的 atomic claim [28][29]。

**F. Contributions.**
1. 一套以 S4 Act + S5 Verify 為主路徑的家庭用電 Agent 設計：LLM 協調、工具計算、外部驗證，工具呼叫 ≤8、修正 ≤1。
2. 一組能源語意驗證規則（kW／kWh、回放時間邊界、缺值與部分觀測、設備群粒度、零分母），把通用驗證方法落到能源資料。
3. 一套以 claim 為單位的證據紀錄格式，可計算 citation precision／recall。
4. 一個分層評估方案：預測層（MAE／RMSE 對照兩基準）、任務層（任務完成率、pass^3）、證據層（引用正確性、適當限制），並同時報告延遲與 token 成本。

### 4.2 Related Work（新增「研究線五：AI 技術成功路徑」）

AI 系統的實際成功大致來自六條路徑：規模化 [23]、領域微調 [24]、知識接地 [25]、工具與行動 [17][18][26]、外部驗證 [20][27]，以及以專用模型處理數值子問題 [32][33][34]。對分析型 Agent 而言，前兩條路徑解決的是「模型懂不懂」，後四條解決的是「答案對不對、有沒有依據」。Huang 等人指出缺乏外部回饋時 LLM 的自我修正效果有限 [19]，而 CRITIC 證明引入工具回饋後修正才可靠 [27]；ALCE 與 FActScore 則提供以引用與 atomic fact 衡量回答依據的方法 [28][29]。在時序預測方面，表格資料上樹模型仍常具優勢 [32]，時序基礎模型則提供不需訓練的零樣本對照 [33][34]。τ-bench 進一步指出，工具型 Agent 單次成功不代表多次穩定，應以 pass^k 衡量 [30]。

**Gap.** 上述方法分散在不同研究社群：工具使用與驗證多以通用 QA 為對象，未處理能源資料語意；能源 Agent 則尚未把外部驗證與引用評估納入架構。本專案將 S4、S5、S6 三條路徑組合，並以能源語意規則作為驗證依據。

### 4.3 Proposed Scheme（新增「Advanced Core Techniques」小節）

架構模組與技術對應：

| 模組 | 採用技術 | 設計重點 |
|---|---|---|
| ① 查詢與回放設定 | — | 固定回放時點 h 與唯讀資料視圖，所有工具共用 |
| ② 規劃 Agent | T1、T2 | 動作只能是 CLARIFY／TOOL／DRAFT（JSON Schema），ReAct 迴圈 ≤8 次工具呼叫 |
| ③ 資料存取與品質 | T3 | 預寫工具強制 timestamp < h、完整性與單位換算 |
| ④ 分析與預測 | T3、T6、T7、(T10、T11) | MAD 異常候選；RF 對照兩基準；Stretch：Chronos 對照、EnbPI 區間 |
| ⑤ 能源知識 | T8 | 概念／關鍵詞檢索，回傳知識 ID 與「不可推論事項」 |
| ⑥ 證據紀錄 | T5 | 每筆結果有 evidence ID、資料版本、參數、回放時點 |
| ⑦ 回答檢查 | T4、T5 | Claim 拆解 → 逐項比對證據 → 不通過時回饋問題清單修正 1 次 |
| ⑧ 呈現 | — | 回答、圖表、證據 ID、限制；狀態 ANSWER／CLARIFY／PARTIAL／LIMITED |

#### Algorithm 5：Claim-level Evidence Validation（⑦ 的核心，T4 + T5）

Input: Draft D (structured JSON); evidence registry E; fixed context C
Output: Validation report (pass, issues)

```text
01: issues <- empty
02: if D violates response JSON schema then return Fail(SCHEMA_ERROR)
03: claims <- ExtractAtomicClaims(D)            // number, unit, period, direction, evidence_id
04: for each claim c in claims do
05:     if c.evidence_id not in E then add MISSING_CITATION(c) to issues; continue
06:     e <- E[c.evidence_id]
07:     if c.period not within e.interval or c.period.end > C.h then add TIME_MISMATCH(c)
08:     if Unit(c) != e.unit (e.g. kW vs kWh) then add UNIT_MISMATCH(c)
09:     if |c.value - e.value| > Tolerance(e.unit, rounding) then add VALUE_MISMATCH(c)
10:     if c.direction != Sign(e.delta) then add DIRECTION_MISMATCH(c)
11:     if c is percentage and e.denominator = 0 then add ZERO_DENOMINATOR(c)
12:     if e.label = PARTIAL_OBSERVED and c claims complete total then add COMPLETENESS_OVERCLAIM(c)
13:     if c attributes cause to single appliance and e.field is sub-metering group
14:         then add GRANULARITY_OVERCLAIM(c)
15: end for
16: if D contains numeric text not covered by claims then add UNBOUND_NUMBER(D)
17: if required limitations of E are not disclosed in D then add MISSING_LIMITATION(D)
18: return Report(pass = (issues is empty), issues)
```

說明：第 03 行由 T1 的結構化輸出直接取得 claim 欄位（不靠自由文字解析）；第 16 行防止「沒有綁定證據的數字」混入回答；每個 issue 都是可解釋的規則名稱，可回饋 Agent 修正（Algorithm 1 第 29 行），也可直接作為評估時的錯誤分類。

#### 評估指標補充

| 層級 | 新增指標 | 來源 |
|---|---|---|
| 證據層 | Citation precision／recall（claim 引用是否存在且支持） | [28] |
| 證據層 | Atomic claim accuracy（claim 層級正確率，而非整段） | [29] |
| 任務層 | pass^3：同一題 3 次執行皆正確的比例 | [30] |
| 建議品質 | Rubric 人工評分（0–2）；LLM 評審僅輔助，人工抽查一致性 | [31] |
| 預測層（Stretch） | 預測區間覆蓋率與平均寬度 | [35] |

---

## 5. References（新增）

[23] Kaplan, J., McCandlish, S., Henighan, T., et al. (2020). Scaling laws for neural language models. *arXiv:2001.08361*.

[24] Hu, E. J., Shen, Y., Wallis, P., et al. (2022). LoRA: Low-rank adaptation of large language models. *ICLR 2022*. arXiv:2106.09685.

[25] Lewis, P., Perez, E., Piktus, A., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *NeurIPS 2020*. arXiv:2005.11401.

[26] Gao, L., Madaan, A., Zhou, S., et al. (2023). PAL: Program-aided language models. *ICML 2023*. arXiv:2211.10435.

[27] Gou, Z., Shao, Z., Gong, Y., et al. (2024). CRITIC: Large language models can self-correct with tool-interactive critiquing. *ICLR 2024*. arXiv:2305.11738.

[28] Gao, T., Yen, H., Yu, J., & Chen, D. (2023). Enabling large language models to generate text with citations. *EMNLP 2023*. arXiv:2305.14627.

[29] Min, S., Krishna, K., Lyu, X., et al. (2023). FActScore: Fine-grained atomic evaluation of factual precision in long form text generation. *EMNLP 2023*. arXiv:2305.14251.

[30] Yao, S., Shinn, N., Razavi, P., & Narasimhan, K. (2024). τ-bench: A benchmark for tool-agent-user interaction in real-world domains. *arXiv:2406.12045*.

[31] Zheng, L., Chiang, W.-L., Sheng, Y., et al. (2023). Judging LLM-as-a-judge with MT-Bench and Chatbot Arena. *NeurIPS 2023 Datasets and Benchmarks*. arXiv:2306.05685.

[32] Grinsztajn, L., Oyallon, E., & Varoquaux, G. (2022). Why do tree-based models still outperform deep learning on typical tabular data? *NeurIPS 2022 Datasets and Benchmarks*. arXiv:2207.08815.

[33] Ansari, A. F., Stella, L., Turkmen, C., et al. (2024). Chronos: Learning the language of time series. *Transactions on Machine Learning Research*. arXiv:2403.07815.

[34] Das, A., Kong, W., Sen, R., & Zhou, Y. (2024). A decoder-only foundation model for time-series forecasting. *ICML 2024*. arXiv:2310.10688.

[35] Xu, C., & Xie, Y. (2021). Conformal prediction interval for dynamic time-series. *ICML 2021*. arXiv:2010.09107.

[36] Willard, B. T., & Louf, R. (2023). Efficient guided generation for large language models. *arXiv:2307.09702*.

[37] Anthropic. (2024, December 19). *Building effective agents*. https://www.anthropic.com/research/building-effective-agents

[38] Wang, X., Wei, J., Schuurmans, D., et al. (2023). Self-consistency improves chain of thought reasoning in language models. *ICLR 2023*. arXiv:2203.11171.

[39] Iglewicz, B., & Hoaglin, D. C. (1993). *How to detect and handle outliers*. ASQC Quality Press.

[40] Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation forest. *Proc. IEEE ICDM 2008*, 413–422. https://doi.org/10.1109/ICDM.2008.17
