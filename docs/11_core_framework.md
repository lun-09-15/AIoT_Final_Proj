# Energy Detective：A–F、5 Cores、3 Trade-offs、10 Details

> 本文件是 Proposal 的「一頁看懂」骨架，供 Abstract、Introduction、Related Work、PPT 與 OpenSpec 共用同一套說法。
> 引用編號沿用 [02_literature_review.md](02_literature_review.md)。所有成效均為 **Expected**，Proposal 階段尚無實驗結果。

## 0. 一句話定位

**Energy Detective 是一個「LLM 只負責理解與協調、數字一律由工具計算、回答輸出前必須對證據」的家庭用電分析 Agent。**

> English: *An evidence-traceable household energy analytics agent in which the LLM plans and explains, deterministic tools compute, and every answer is checked against recorded evidence before it reaches the user.*

---

## 1. Abstract A–F

| | 段落 | 一句話主張 | 支撐證據／內容 |
|---|---|---|---|
| **A** | Attention Getter | 家庭能源管理重要，且「給住戶資訊」確實能改變用電。 | 住宅約占全球建築能源需求 70% [1]；即時能源回饋 RCT 觀察到電力 −2.2%、天然氣 −6.9% [2]；社會比較與能力提升提示均改善用電趨勢 [3]。 |
| **B** | But（Challenge） | 一般人看不懂分鐘級用電紀錄；而把 LLM 直接接上資料，會產生「流暢但錯誤」的回答。 | 能源 Agent 在能源分析回答正確率約 77%、成本管理約 49%，且生成程式分析有重現性問題 [4]；排程 Agent 的文字解釋與實際動作可能不一致 [5]；資料本身有缺值、設備群共表、無真實異常標籤 [7]。 |
| **C** | Cure（Solution） | 提出 Energy Detective：以**回答可靠性**與**證據可追溯性**為主軸的家庭用電 Agent，支援查詢、比較、異常候選、下一小時預測與有依據建議五類任務。 | 三道防線：①工具計算（不讓 LLM 心算）②證據紀錄（每個數字有結果 ID）③回答檢查（數字／日期／單位／方向／引用不符就修正一次或降級回覆）。 |
| **D** | Development（Method） | 八模組架構：回放設定 → 規劃 Agent → 資料品質 → 分析／預測工具 → 能源知識 → 證據紀錄 → 回答檢查 → Streamlit 呈現。 | UCI 單戶分鐘資料轉小時；RF 對照 Persistence 與 Daily Seasonal Naive；歷史中位數／MAD（\|M\|>3.5）標記異常候選；約 10 條有來源知識；每任務 ≤8 次工具呼叫、≤1 次修正。 |
| **E** | Experiments（Evaluation） | 分層評估：預測層、任務層、證據層，並以「有／無外部回答檢查」做對照實驗。 | 時間順序 70/15/15 切分，MAE／RMSE；10 題試測 + 50 題正式（五類 × 6 一般 + 4 邊界）× 2 條件 × 3 次 = 300 次任務執行；指標含任務完成率、數字／時間／單位正確性、證據一致性、適當限制、成本與穩定性。 |
| **F** | Findings（Expected） | 預期交付可實作的 Agent 設計、可追溯的回答紀錄格式、可重現的分層評估方案，並量化「外部檢查」帶來的品質增益與額外成本。 | 不預設改善幅度；若 B 條件無改善、較慢或拒答較多，亦如實報告。不宣稱節電、省費或減碳。 |

**關鍵詞**：Domain AI Agent、Energy Analytics、Evidence Traceability、Answer Reliability、Load Forecasting、Tool Calling

### 1.1 中文摘要（約 300 字）

住宅約占全球建築能源需求的 70%，而隨機對照實驗顯示，向住戶提供即時用電資訊可帶來可觀察的節電效果。然而，分鐘級用電紀錄對一般家庭難以解讀；若直接以大型語言模型（LLM）回答用電問題，又可能出現日期錯置、功率與電量混淆，或把用電偏高直接斷言為設備故障等「流暢但錯誤」的回答。本研究提出 Energy Detective，一個以回答可靠性與證據可追溯性為核心的家庭用電分析 Agent：LLM 只負責理解需求與協調工具，電量統計、時段比較、異常候選與下一小時預測一律由確定性工具計算，並寫入含資料版本、回放時點與結果 ID 的證據紀錄；回答輸出前再核對數字、日期、單位、方向與引用，不符時至多修正一次，否則僅回覆已確認部分與限制。系統以 UCI 單一家庭歷史資料回放驗證，採 Random Forest 對照兩個時間序列基準，並以 50 題、兩條件、各三次的對照實驗評估外部回答檢查的效益與成本。

### 1.2 IEEE-style Abstract（English）

**Title — Energy Detective: An Evidence-Traceable LLM Agent for Reliable Household Electricity Analytics**

*Abstract* — Residential buildings account for roughly 70% of global building energy demand, and randomized field trials show that giving households real-time consumption feedback can measurably reduce electricity use. Raw minute-level smart-meter records, however, remain difficult for ordinary users to interpret, and connecting a large language model (LLM) directly to such data introduces fluent but unreliable answers, including mismatched dates, confusion between power and energy, and unsupported attributions of high usage to faulty appliances. This paper proposes Energy Detective, a domain-specific conversational agent that treats answer reliability and evidence traceability as first-class design objectives. The LLM is restricted to intent understanding, tool selection, and explanation, whereas energy aggregation, period comparison, anomaly-candidate detection, and next-hour forecasting are delegated to deterministic tools whose outputs are recorded in an evidence registry with data version, replay boundary, parameters, and result identifiers. Before an answer is rendered, an external validator checks numbers, dates, units, change direction, and citations against the registry; a failed draft receives at most one repair, after which the system returns only confirmed findings and explicit limitations. Each task is bounded by eight tool calls. The prototype replays the UCI Individual Household Electric Power Consumption dataset under a leakage-free temporal protocol, compares a random forest regressor against persistence and daily seasonal naive baselines, and flags anomaly candidates using a median absolute deviation rule. The evaluation plan comprises 50 frozen tasks across five task types, executed under two conditions with and without external validation, three runs each, measuring task completion, numerical and temporal correctness, evidence consistency, appropriate limitation handling, and cost. The study is intended to quantify whether external evidence checking improves the reliability of agentic energy analytics, and at what latency and token cost.

*Index Terms* — AI agents, answer validation, energy analytics, evidence traceability, large language models, load forecasting, smart meters, tool calling.

---

## 2. Five Cores（五個核心思維 → 系統設計原則）

每個 Core 都必須同時回答：**它是什麼？證據是什麼？落到哪個模組與哪條 spec？**

| # | Core（設計原則） | 一句話 | 證據 | 落點（模組／OpenSpec capability） |
|---|---|---|---|---|
| **M1** | **先定義量測與目標，再判斷改善** | kW 是速率、kWh 是累積；省電、削峰、省錢、減碳是四個不同目標。 | UCI 欄位定義 [7]；IEA 需求彈性 [8] | ③④ → `data-quality`、`energy-analytics` |
| **M2** | **分析能力受資料涵蓋與粒度限制** | 缺值不是零；設備群不是單一電器。 | UCI 缺值與設備群共表 [7]；負載研究需先處理缺值 [6] | ③ → `data-quality` |
| **M3** | **異常是線索，原因要另有證據** | 統計偏離 ≠ 浪費 ≠ 故障。 | UCI 無故障標籤 [7]；站點差異 [6]；Agent 需情境 [4] | ④ → `anomaly-candidate` |
| **M4** | **預測只能用當時可取得的資訊** | 固定回放時點 h，不看未來；必須打贏簡單基準才有意義。 | 站點表現差異 [6]；異常客群問題 [9] | ①④ → `replay-context`、`load-forecast` |
| **M5** | **有用的建議要有情境，成效要另外驗證** | 回答正確 → 使用者接受 → 行為改變 → 節電，是四個不同階段。 | RCT [2][3]；排程 Agent 的舒適與偏好限制 [5] | ②⑤⑦ → `agent-orchestration`、`energy-knowledge`、`answer-validation` |

**五個 Core 收斂成一條工程規則**：*「計算交給工具、證據寫進紀錄、推論停在資料邊界。」*

---

## 3. Three Trade-offs（三個專業爭論 → 本專案的取捨）

| # | 爭論 | 觀點 A | 觀點 B | **本專案選擇** | 付出的代價 | 如何驗證取捨是否值得 |
|---|---|---|---|---|---|---|
| **C1** | 促進節能：社會比較 vs 具體提示 | 社會比較（規範壓力）[3] | 能力提升／具體檢查提示 [3] | **同戶歷史比較 + 有依據的具體檢查方向** | 單戶資料無法做同儕排名，可能犧牲部分「動機」效果 | 建議品質人工評分（證據支持、推論界線、可採取性 0–2） |
| **C2** | 預測模型：精度 vs 透明一致 | 追求低誤差（boosting／RF）[6][9] | 可解釋、可核對 [9] | **先建基準，再比 RF；把「預測誤差」「回答可追溯」「原因是否有證據」分開評估** | RF 不一定贏基準；不選更強但更難解釋的模型 | RQ1：MAE／RMSE 對照 Persistence、Daily Seasonal Naive |
| **C3** | LLM 自主度：自主協調 vs 確定性檢查 | 讓 Agent 自主選工具、整合結果 [4][5] | 計算、引用與限制需外部可重現檢查 [4][5] | **LLM 協調 + 工具計算 + 外部回答檢查（≤8 工具呼叫、≤1 修正）** | 延遲與 token 成本上升；可能過度拒答 | 有／無外部檢查對照實驗（300 次任務執行），同時報成本與不必要拒答率 |

---

## 4. Ten Details（十個深度問題 → 可測試的設計細節）

| # | 類型 | 問題（精簡） | 關鍵答案 | 對應 Core | 落成哪條 Scenario |
|---|---|---|---|---|---|
| Q01 | Why Calculation | 2 kW 運轉半小時、關半小時，用多少電？小時均值能還原尖峰嗎？ | 1 kWh；小時平均功率 1 kW，無法還原啟停與瞬間尖峰。 | M1 M2 | `energy-analytics`：功率／電量換算 |
| Q02 | What-if Trade-off | 2 kWh 的活動移到半夜，是否同時省電、省錢、減碳？ | 不會減少 2 kWh；省錢看費率、減碳看時段碳強度，沒資料就不保證。 | M1 M5 | `energy-knowledge`：不可推論事項 |
| Q03 | Failure Case Evidence | 一小時缺一半分鐘紀錄，能加總後稱完整用電嗎？ | 不能；回報已觀測量與涵蓋率，不外推、不補值。 | M2 M4 | `data-quality`：不完整小時 |
| Q04 | Real-world Design Decision | 洗衣間設備群用電增加，能說洗衣機耗電增加嗎？ | 不能；同組含冰箱、烘衣機等，只能指向設備群與時段並追問。 | M2 M3 | `answer-validation`：設備群歸因 |
| Q05 | Comparison Failure Case | 前一天晚上有聚會，高用電要刪掉、判浪費還是保留？ | 保留並標記情境；比較用同星期／相似時段，不以不相似基準斷言浪費。 | M3 M5 | `anomaly-candidate`：候選不等於故障 |
| Q06 | Trade-off Comparison | 模型 A MAE 低但低估尖峰，模型 B 反之，選哪個？ | 依用途判斷；同測試期報 MAE、RMSE、尖峰偏差與穩定性，報取捨而非選冠軍。 | M4 | `load-forecast`：共同可比時點 |
| Q07 | Why Design Decision | 為什麼不能隨機切分或先全資料補值？ | 會洩漏未來；訓練、調參、測試依時間分開，特徵只能用 h 以前資料。 | M4 | `replay-context`：不看未來 |
| Q08 | Evidence Failure Case | 工具說 +8%，Agent 寫「下降 8%」且圖表日期不同？ | 視為證據不一致，即使語句流暢也不通過；修正一次，否則降級回覆。 | M1–M4 | `answer-validation`：方向不一致 |
| Q09 | Why Evidence | 回答正確、建議合理，就能宣稱幫家庭節電嗎？ | 不能；需介入前後量測、對照組或 RCT [2][3]。本案只驗證分析與回答品質。 | M5 | `evaluation-protocol`：不宣稱節電 |
| Q10 | What-if Real-world Scenario | 法國單戶表現好，能套用到台灣家庭與台電費率嗎？ | 不能；需在地資料、費率與設備紀錄；未提供時澄清或縮限，不套用國外費率。 | M1 M2 M4 M5 | `agent-orchestration`：超出資料範圍 |

---

## 5. Traceability：A–F × Cores × Trade-offs × Specs

```text
A 重要性 ──► B 挑戰 ──────────► C 解法 ─────────────► D 方法 ───────────► E 評估 ──────────► F 預期
             │ 流暢但錯誤          │ 三道防線             │ 8 模組               │ 3 層 + 對照          │ 設計 + 紀錄 + 方案
             ▼                    ▼                     ▼                      ▼
        M1 M2 M3 (資料邊界)   C3 (自主 vs 檢查)    specs/* (9 capabilities)   RQ1 RQ2 RQ3
        M4 (不看未來)         C2 (精度 vs 透明)    Q01–Q10 → Scenarios        Q09 (不宣稱節電)
        M5 (成效另驗)         C1 (比較 vs 提示)
```

| 研究問題 | 由哪些 Core／Trade-off 推導 | 主要 spec |
|---|---|---|
| RQ1 歷史特徵預測能否優於簡單基準？ | M4、C2 | `load-forecast`、`evaluation-protocol` |
| RQ2 Agent 能否正確完成分析任務？ | M1、M2、C3 | `agent-orchestration`、`energy-analytics`、`data-quality` |
| RQ3 建議是否有證據支持並揭露限制？ | M3、M5、C1、C3 | `evidence-registry`、`answer-validation`、`energy-knowledge` |
