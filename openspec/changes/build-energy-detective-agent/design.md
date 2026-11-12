# Design: build-energy-detective-agent

> 由專案根目錄 `DESIGN.md` 轉換而來。DESIGN.md 保留為人類閱讀用總覽；本檔是 OpenSpec 工作流程中「怎麼做」的單一來源。
> 需求 R01–R08 與模組 ①–⑧ 編號沿用 DESIGN.md；Core（M1–M5）、Trade-off（C1–C3）、Detail（Q01–Q10）編號沿用 `docs/11_core_framework.md`。

## Context

- **階段**：Proposal 設計完成，尚無程式、模型或實驗結果。
- **資料**：UCI Individual Household Electric Power Consumption，法國單戶 2006–2010 分鐘級紀錄；含總功率（kW）、電壓、電流與三個設備群電量（Wh）。有缺值、設備群共表、無故障／浪費標籤。
- **技術方向**：單一支援 Tool Calling 的雲端 LLM（供應商、固定模型 ID 待選定，使用者目前無 API 服務）、scikit-learn、Streamlit。
- **需求對照**：

| ID | 需求 | 主要 spec |
|---|---|---|
| R01 | 五類用電任務 | agent-orchestration、energy-analytics、load-forecast、anomaly-candidate |
| R02 | 正確時間與單位 | replay-context、data-quality、energy-analytics |
| R03 | 資料不足透明 | data-quality |
| R04 | 不看未來 | replay-context、load-forecast、evaluation-protocol |
| R05 | 回答可追溯 | evidence-registry、answer-validation、energy-knowledge |
| R06 | 有界工具與修正 | agent-orchestration、answer-validation |
| R07 | 適當推論 | anomaly-candidate、answer-validation、energy-knowledge |
| R08 | 可重現評估 | evaluation-protocol |

## Goals / Non-Goals

**Goals:**
- 每個回答中的數字都能由結果 ID 重現（Evidence Traceability）。
- 回答在數字、日期、單位、方向上正確；資料不足時說明限制而非猜測（Answer Reliability）。
- 以對照實驗量化「外部回答檢查」的品質增益與延遲／成本代價。

**Non-Goals:**
- 實體感測器、即時監測、家電控制或排程最佳化。
- 單一電器辨識（NILM）、台灣電價計算、碳排計算。
- 宣稱實際節電、省費或減碳成效。
- 多 Agent 架構、向量資料庫（知識僅約 10 條，先用關鍵詞檢索）。

## Architecture

```text
 ① 查詢與回放設定 ──► ② 規劃 Agent（LLM）──┬──► ③ 資料存取與品質 ──► ④ 分析／預測／異常工具 ─┐
        ▲                     ▲   │         └──► ⑤ 能源知識庫 ──────────────────────────────┤
        │                     │   │                                                        ▼
        │          需修正(≤1) │   └──── 草稿 ───► ⑦ 回答與證據檢查 ◄──── ⑥ 證據紀錄（結果 ID）
        │                     └──────────────────────┘        │
        └──────────── 澄清問題 ◄──────────────────────────────┤
                                                              ▼
                                                    ⑧ 結果呈現（Streamlit）
```

主迴圈（Algorithm 1）：`FreezeContext → PlanNextAction → {CLARIFY | TOOL(≤8) | DRAFT} → BindDraftToEvidence → ValidateResponse → Render | Repair(≤1) | SafeTerminal`。

## Decisions

### D1. LLM 協調、工具計算（對應 C3、M1）
- **決定**：LLM 只做意圖理解、澄清、工具選擇與文字整理；所有電量、差值、比例、預測由確定性工具產生。
- **理由**：能源 Agent 研究顯示生成程式分析有穩定性問題 [4]，排程 Agent 文字與動作不一致 [5]。
- **Alternatives considered**：(a) LLM 產生 pandas 程式即時執行 — 彈性高但重現性差、難稽核；(b) 純規則 chatbot — 可靠但無法處理自然語言多樣需求。

### D2. 外部回答檢查而非自我反思（對應 C3）
- **決定**：用規則式 validator 比對草稿與證據紀錄，最多修正 1 次。
- **理由**：數字／日期／單位／方向／引用可以客觀比對；讓同一個 LLM 自我檢查無外部依據。
- **Alternatives considered**：(a) 無檢查 — 作為對照條件 A；(b) LLM-as-judge — 成本高且與受測模型相關；(c) 多次修正 — 延遲與成本不可控。

### D3. 固定上限：8 次工具呼叫、1 次修正（對應 C3、R06）
- **決定**：失敗也計入，修正不重設計數；超限時回覆已確認部分。
- **理由**：五類任務的典型路徑約 2–4 次呼叫，8 次保留澄清與重試空間；上限讓成本可預測、評估可比較。
- **Alternatives considered**：無上限（可能無限迴圈）、依任務類型不同上限（增加評估變因）。

### D4. 歷史回放 + 不看未來（對應 M4、Q07）
- **決定**：每任務凍結回放時點 h，只可見 timestamps < h；模型 training_cutoff 晚於 h 時不可用。
- **Alternatives considered**：隨機切分（洩漏未來）、即時資料（無公開來源且無法重現）。

### D5. 完整小時才稱完整、不自動補值（對應 M2、Q03）
- **決定**：60 個不同且有效分鐘才是 COMPLETE_OBSERVED；其餘回報已觀測量與涵蓋率。
- **Alternatives considered**：線性插補（會把估計值當觀測）、剩餘平均外推（缺值不一定隨機）。代價：可分析資料減少，需報告排除比例。

### D6. 先基準、再 RF（對應 C2、M4、Q06）
- **決定**：Persistence 與 Daily Seasonal Naive 為必報基準；RF（n_estimators=200、max_depth=12、min_samples_leaf=5、random_state=42 為初值）為候選。
- **Alternatives considered**：LightGBM／XGBoost [6]（可能更準，但本案重點不是預測 SOTA）；深度學習時序模型（資料單戶、解釋成本高）。

### D7. MAD 異常候選，不稱故障（對應 M3、Q05）
- **決定**：56 天、同時刻、同日型、≥14 筆參考；|M|>3.5 為候選；MAD=0 只報差異。
- **Alternatives considered**：z-score（對離群值敏感）、Isolation Forest（無標籤時難解釋門檻）。代價：門檻未經本資料校準，需做 2.5／3.5／4.5 敏感度分析。

### D8. 小型有界知識庫（對應 M5、C1）
- **決定**：約 10 條 K01–K10，每條含定義、適用條件、不可推論事項、來源；以概念／關鍵詞檢索。
- **Alternatives considered**：向量 RAG — 條目少時檢索收益有限，且增加「檢索到但不適用」的風險；留待評估後再決定。

### D9. 同戶歷史比較，不做同儕排名（對應 C1）
- **決定**：比較基準為同戶前一天／同星期／相似時段，搭配有依據的具體檢查方向。
- **理由**：單戶資料無法建立真實同儕分布，不偽造社會比較。

## Risks / Trade-offs

| 風險 | 影響 | 緩解 |
|---|---|---|
| 外部檢查增加延遲與 token 成本 | 使用體驗下降 | 數值規則檢查不呼叫 LLM；評估同時報成本 |
| 保守規則導致過度拒答 | 任務完成率下降 | 一般題另報「不必要拒答率」 |
| RF 不一定贏基準 | RQ1 可能為負面結果 | 如實報告；回答仍以基準為退路 |
| MAD 門檻未校準 | 候選過多或過少 | 驗證期做門檻敏感度；不稱故障偵測準確率 |
| LLM 供應商與版本變動 | 可重現性 | 固定模型 ID、記錄生成參數與日期 |
| 單戶舊資料 | 不能代表台灣家庭 | 明確寫入限制；Q10 情境以澄清處理 |
| 規則無法判斷自由文字推論 | 建議品質無法自動驗證 | 兩位組員人工評分，報一致性 |

## Migration Plan

1. 本 change 通過 `openspec validate --strict` 後即為實作依據。
2. 依 tasks.md 實作；每完成一組任務，更新 DESIGN.md §7 Implementation Mapping 的狀態欄。
3. 評估完成、README 補上執行方式與結果後，執行 `openspec archive build-energy-detective-agent`，specs 併入 `openspec/specs/`。

## Open Questions

- LLM 供應商、固定模型 ID、費用與額度？（實作前必須決定）
- 知識庫是否需要向量檢索？（依試測 10 題的檢索失誤決定）
- 修正 MAD 門檻最終值？（依驗證期敏感度分析，測試前凍結）
