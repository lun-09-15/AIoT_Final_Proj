# Tasks: refactor-proposal-narrative

## 1. OpenSpec 設定

- [x] 1.1 安裝 OpenSpec CLI（@fission-ai/openspec 2.0.0）並 `openspec init --tools claude --language zh-TW`
- [x] 1.2 在 `openspec/config.yaml` 寫入專案 context 與各 artifact rules
- [x] 1.3 將 DESIGN.md 轉為 change `build-energy-detective-agent`（proposal／11 specs／design／tasks），`openspec validate --strict` 通過

## 2. 研究骨架

- [x] 2.1 撰寫 `docs/11_core_framework.md`：一句話定位、A–F、300 字摘要、IEEE 摘要
- [x] 2.2 整理 5 Cores（M1–M5）→ 模組與 spec 對應
- [x] 2.3 整理 3 Trade-offs（C1–C3）→ 選擇、代價、驗證方式
- [x] 2.4 整理 10 Details（Q01–Q10）→ 對應 Scenario
- [x] 2.5 建立 A–F × Core × Trade-off × RQ 追溯表

## 3. Introduction 重構

- [x] 3.1 A–F 段落改寫為論證式，加入「三類錯誤」與「三道防線」
- [x] 3.2 Existing Limitations 改為研究線缺口表，資料限制轉為設計規則
- [x] 3.3 RQ3 改寫為對照實驗形式並對應 Core／Trade-off

## 4. Related Work 重構

- [x] 4.1 改為四條研究線結構，每條含「對本專案的意義」
- [x] 4.2 新增 [17]–[22] 與 Summary Table 6.2
- [x] 4.3 新增功能比較矩陣與 Gap → Our Project 表，保留原核對紀錄

## 5. 同步與交付（組員執行）

- [x] 5.1 DESIGN.md 加註 OpenSpec 來源；README 新增 OpenSpec 工作流程；`myplan/` 新增重構紀錄
- [ ] 5.2 組員核對 [17]–[22] 原文（年份、會議、引述內容）
- [ ] 5.3 依新版文字更新 Proposal DOCX／PDF 的第 1–3 章與 PPT 對應頁
- [ ] 5.4 git commit／push 至 lun-09-15/AIoT_Final_Proj
- [ ] 5.5 完成後 `openspec archive refactor-proposal-narrative`
