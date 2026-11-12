# DIC3 Project Proposal Refactor 報告：Energy Detective

組別 20｜GitHub：https://github.com/lun-09-15/AIoT_Final_Proj

本組專題 Energy Detective 是家庭用電分析與節能決策 Agent，核心定位為「LLM 只負責理解與協調、數字一律由工具計算、回答輸出前必須對證據」。本次依課程要求以 OpenSpec 進行 spec-driven 重構，共完成五項工作。

第一，安裝 OpenSpec 2.0.0 並初始化專案，在 config.yaml 寫入專案背景與撰寫規則，例如成效一律標示為 Expected，不得虛構結果。第二，整理研究骨架：A–F 摘要、5 個核心思維（量測定義、資料粒度、異常不等於原因、不看未來、成效另驗）、3 個專業取捨（社會比較或具體提示、預測精度或透明、LLM 自主或確定性檢查）及 10 個深度問題，並建立追溯表，讓每個主張都能對應到系統規格。第三，把 DESIGN.md 轉成 OpenSpec change，包含 proposal、11 項能力規格、9 個設計決策與 31 項實作任務。每條需求以 SHALL 描述，並用 WHEN/THEN 情境測試，例如工具呼叫上限 8 次、缺值不當零、設備群用電不能歸因於單一電器，並通過 strict 驗證。第四，重構 Introduction，以「三類錯誤」說明問題，以「工具計算、證據紀錄、回答檢查」三道防線說明解法，並把 RQ3 改寫為可用對照實驗回答的問題。第五，重構 Related Work，改為四條研究線，新增 LLM 工具使用與可靠性文獻及功能比較矩陣，清楚呈現研究缺口。

心得：OpenSpec 讓提案從「描述想法」變成「可驗證的契約」。過去寫在文件裡的原則，如今每一條都有可測試的情境，日後實作與評估可直接依規格檢查，也更容易向老師解釋每個設計決策的理由。
