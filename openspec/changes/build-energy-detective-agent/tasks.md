# Tasks: build-energy-detective-agent

> 狀態：Proposal 階段，所有實作任務尚未開始。完成一項就勾選，並更新 DESIGN.md §7。

## 1. 環境與資料

- [ ] 1.1 建立 Python 環境與 `requirements.txt`（pandas、scikit-learn、streamlit、LLM SDK），憑證放 `.env` 並加入 `.gitignore`
- [ ] 1.2 下載 UCI 資料集，記錄檔案雜湊、版本與欄位；產出 `data/README.md`
- [ ] 1.3 撰寫資料剖析報告：缺值比例、重複／衝突紀錄、完整小時比例（`reports/data_profile.md`）

## 2. 回放情境與資料品質（replay-context、data-quality）

- [ ] 2.1 實作 `FreezeContext`：回放時點、資料／模型／知識版本
- [ ] 2.2 實作相對時間解讀（今天／昨天／上週）與模糊日期澄清
- [ ] 2.3 實作唯讀資料視圖（timestamps < h）、去重與衝突標記
- [ ] 2.4 實作單位換算與完整小時判定（Algorithm 2），回傳涵蓋率與 COMPLETE／PARTIAL 標記
- [ ] 2.5 單元測試：2 kW×60 分鐘 = 2 kWh、半小時缺值、NO_VALID_OBSERVATIONS、Voltage 不支援

## 3. 分析、預測與異常工具（energy-analytics、load-forecast、anomaly-candidate）

- [ ] 3.1 實作區間電量、尖峰小時、跨時段比較（零分母只報絕對差）
- [ ] 3.2 建立時間格網與 70/15/15 切分邊界；實作 Persistence、Daily Seasonal Naive
- [ ] 3.3 實作過去特徵（lag 1/2/24/168、3/24 小時均值與標準差、日曆特徵）與 RF 訓練腳本 `scripts/train_forecast.py`
- [ ] 3.4 實作 Algorithm 3：training_cutoff 檢查、FEATURES_INCOMPLETE 退回基準
- [ ] 3.5 實作 Algorithm 4：56 天／同時刻／同日型參考集合、修正 MAD 分數、ZERO_MAD 與 INSUFFICIENT_REFERENCE
- [ ] 3.6 單元測試：零分母、未來資料洩漏、MAD=0、參考不足

## 4. 知識與證據（energy-knowledge、evidence-registry）

- [ ] 4.1 將 `docs/08_domain_knowledge.md` 轉為 `knowledge/energy_rules.json`（K01–K10，含不可推論事項與來源）
- [ ] 4.2 實作關鍵詞／概念檢索，無相符時回傳 NO_MATCH
- [ ] 4.3 實作證據紀錄（結果 ID 與全部中繼欄位），失敗呼叫以 FAILURE 記錄

## 5. Agent 與回答檢查（agent-orchestration、answer-validation）

- [ ] 5.1 選定 LLM 供應商與固定模型 ID，記錄生成參數；撰寫工具 schema（白名單）
- [ ] 5.2 實作 Algorithm 1 主迴圈：CLARIFY／TOOL／DRAFT、8 次工具上限、SERVICE_ERROR 處理
- [ ] 5.3 實作 `BindDraftToEvidence` 與 `ValidateResponse`：數字（容許 0.005）、日期、單位、方向、引用、設備群歸因
- [ ] 5.4 實作 1 次修正與 `SafeTerminal` 固定結構回覆
- [ ] 5.5 以 Q01–Q10 情境撰寫整合測試

## 6. 介面（result-presentation）

- [ ] 6.1 Streamlit：回放時間選擇、聊天、用電圖表
- [ ] 6.2 可展開「依據」區塊（結果 ID、區間、方法、涵蓋率、來源）；觀測／預測／假設標籤
- [ ] 6.3 確認圖表與文字使用同一結果 ID

## 7. 評估（evaluation-protocol）

- [ ] 7.1 撰寫 10 題試測與 50 題正式題（五類 × 6 一般 + 4 邊界），組員交叉複核後凍結
- [ ] 7.2 RQ1：在共同可比時點計算 RF 與兩基準的 MAE、RMSE、可用率
- [ ] 7.3 RQ2／RQ3：執行條件 A（無檢查）與 B（有檢查）各 3 次，共 300 次任務執行，保存全部紀錄
- [ ] 7.4 兩位組員人工評分建議品質（0–2 × 3 面向），報告一致性
- [ ] 7.5 MAD 門檻 2.5／3.5／4.5 敏感度分析
- [ ] 7.6 撰寫結果、成本與限制；更新 README 執行方式；`openspec validate --strict` 後 archive
