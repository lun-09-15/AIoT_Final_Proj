# Proposal: build-energy-detective-agent

> 本 change 由 `DESIGN.md`（Proposal 設計文件初版）轉換而來，作為 Energy Detective 的 spec-driven 開發起點。
> 研究動機與 A–F 骨架見 `docs/11_core_framework.md`。

## Why

一般家庭看不懂分鐘級用電紀錄；而把 LLM 直接接上用電資料，容易產生「流暢但錯誤」的回答：用錯日期、把功率（kW）當電量（kWh）、把設備群用電增加說成某台電器故障。既有能源 Agent 研究已顯示回答正確率與重現性仍有落差 [4][5]，因此需要一個把**計算、證據與回答檢查**明確分工的 Agent，讓每個數字都能追溯、資料不足時誠實說明限制。

## What Changes

- 新增**歷史回放情境**：固定回放時點 h，所有相對時間（今天、昨天）依回放日解讀，資料與模型都不得看見 h 之後的資訊。（R02、R04）
- 新增**規劃與工具協調 Agent**：LLM 只負責理解、澄清、選工具與整理回答；每任務最多 8 次工具呼叫（失敗也計入）。（R01、R06）
- 新增**資料存取與品質檢查**：唯讀資料視圖、單位換算、完整小時判定（60 個有效分鐘）、缺值不當零、不自動補值。（R02、R03）
- 新增**用電分析工具**：區間電量、尖峰小時、跨時段比較；百分比基準為零時只報絕對差。（R01、R02）
- 新增**下一小時預測**：Random Forest 候選模型，對照 Persistence 與 Daily Seasonal Naive 兩個基準。（R01、R04）
- 新增**異常候選標記**：歷史 56 天、同時刻、同日型、至少 14 筆參考；修正 MAD 分數 |M|>3.5 標記為候選，不判定故障。（R07）
- 新增**能源領域知識庫**：約 10 條有來源、有適用條件與不可推論事項的知識條目。（R05、R07）
- 新增**證據紀錄**：每個分析結果有結果 ID，記錄資料版本、回放時點、區間、欄位、品質、工具／模型版本、參數與單位。（R05）
- 新增**回答與證據檢查**：核對數字、日期、單位、方向與引用；最多修正 1 次，否則降級為「已確認部分＋限制」回覆。（R05、R06、R07）
- 新增**結果呈現與互動**：Streamlit 介面顯示回答、圖表、可展開的證據與限制。
- 新增**評估協定**：時間順序切分、10 題試測 + 50 題正式題、有／無外部檢查兩條件各 3 次。（R08）

**Out of scope**：實體感測器串接、家電控制、排程最佳化、即時監測、台灣電價計算、單一電器辨識（NILM），以及任何「已節電／省費／減碳」的成效宣稱。

## Capabilities

### New Capabilities

- `replay-context`：固定回放時點與時間解讀，保證不看未來（模組 ①）。
- `agent-orchestration`：LLM 規劃、澄清、工具選擇與工具呼叫上限（模組 ②）。
- `data-quality`：唯讀資料、單位換算、完整性與缺值處理（模組 ③）。
- `energy-analytics`：區間電量、尖峰與跨時段比較（模組 ④）。
- `load-forecast`：下一小時預測與基準比較（模組 ④）。
- `anomaly-candidate`：歷史中位數／MAD 異常候選標記（模組 ④）。
- `energy-knowledge`：有來源與推論界線的能源知識條目（模組 ⑤）。
- `evidence-registry`：分析證據與結果 ID 紀錄（模組 ⑥）。
- `answer-validation`：回答與證據一致性檢查、修正與降級（模組 ⑦）。
- `result-presentation`：回答、圖表、證據與限制的呈現（模組 ⑧）。
- `evaluation-protocol`：預測、任務與證據一致性的分層評估。

### Modified Capabilities

（無；本專案目前沒有既有 spec。）

## Impact

- **程式（預計新增）**：`app.py`、`src/agent.py`、`src/data_access.py`、`src/analytics.py`、`src/forecast.py`、`src/evidence.py`、`src/validation.py`、`knowledge/energy_rules.json`、`scripts/train_forecast.py`、`evaluation/`。
- **外部依賴**：支援 Tool Calling 的雲端 LLM API（供應商與固定模型 ID 待選定）、scikit-learn、pandas、Streamlit。
- **資料**：UCI Individual Household Electric Power Consumption（DOI 10.24432/C58K54），需下載並核對欄位、缺值與重複紀錄。
- **文件**：`DESIGN.md` 改為指向本 change；完成實作後同步更新 README 的執行方式與實測結果。
