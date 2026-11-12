# Energy Detective — DESIGN

> **OpenSpec（2026-11-12）**：本文件已轉換為 spec-driven 工作流程 `openspec/changes/build-energy-detective-agent/`——
> `proposal.md`（Why／What）、`specs/*/spec.md`（11 項能力的 SHALL 需求與 WHEN/THEN 情境）、`design.md`（決策 D1–D9 與取捨）、`tasks.md`（實作清單）。
> 本檔保留為人類閱讀用總覽；需求或設計有變動時，先改 OpenSpec change，再同步本檔。研究骨架見 `docs/11_core_framework.md`。

**階段：Proposal設計文件初版。**使用者已確認架構、方法、流程、虛擬碼及知識初稿；目前有研究與技術設計文件，尚無可執行應用、模型訓練或實驗結果。技術方向為雲端LLM API與Streamlit，供應商及固定模型版本尚未選定。

本文件將持續維護，期末再補實際程式對應、執行方式與結果，不將設計名稱誤寫成已存在模組。

## 1. Problem → Requirements

服務一般家庭，協助查詢、比較、分析異常候選、預測下一小時用電，並取得有依據的檢查與調整建議。主要特色為回答可靠性與證據可追溯性：計算正確、依據可查、資料不足不過度推論。

| ID | 需求 | 可驗證條件 |
|---|---|---|
| R01 | 五類用電任務 | 題集分別涵蓋查詢、比較、異常、預測及建議。 |
| R02 | 正確時間與單位 | 使用固定回放時點；kW／Wh轉kWh及區間正確。 |
| R03 | 資料不足透明 | 缺值不當零、不補成實測總量，輸出涵蓋率與限制。 |
| R04 | 不看未來 | 資料視圖、特徵與模型訓練截止均符合回放時點。 |
| R05 | 回答可追溯 | 數字、圖表與建議能對應分析證據及知識來源。 |
| R06 | 有界工具與修正 | 每任務8次Agent工具呼叫，最多1次回答修正。 |
| R07 | 適當推論 | 不將設備群的用電變化直接認定為單一電器造成、不將候選當故障。 |
| R08 | 可重現評估 | 固定資料、模型與題目版本；保留失敗，不只報最佳次。 |

## 2. Architecture / Components

採單一規劃Agent、固定分析工具、小型能源知識庫、證據紀錄及回答檢查，共八模組。

| 編號 | 元件 | 詳細責任 |
|---|---|---|
| ① | 查詢與歷史回放設定 | 接收問題並固定資料可見時點。 |
| ② | 規劃與工具協調Agent | 理解、選工具、澄清並整合草稿。 |
| ③ | 資料存取與品質檢查 | 維持唯讀視圖及完整性、時間與單位契約。 |
| ④ | 用電分析與預測工具 | 查詢、比較、MAD候選及RF／基準預測。 |
| ⑤ | 能源領域知識庫 | 約10條有來源、有界線的知識。 |
| ⑥ | 證據紀錄 | 保存來源、參數、版本、狀態及結果ID。 |
| ⑦ | 回答與證據檢查 | 核對可客觀驗證項目，觸發一次修正。 |
| ⑧ | 結果呈現與互動 | 顯示結果、圖表、依據、限制與追問。 |

完整架構圖與逐模組輸入輸出見[架構文件](docs/05_architecture_proposal.md)及[Mermaid圖源](docs/diagrams/system_architecture.mmd)。Mermaid 圖源供後續維護；Word 與 PowerPoint 已整合可編輯的架構與流程圖。

## 3. Data / Data Flow

來源：UCI Individual Household Electric Power Consumption，法國單戶2006–2010歷史紀錄。已保存資料集說明，原始數據尚未下載。實驗前仍須核對檔案、版本、欄位及缺值情況。

回放時間h為原始時鐘的小時邊界，真實資料限timestamps<h；預測目標為[h,h+1)。總功率分鐘均值P_i（kW）以Σ(P_i/60)換算kWh；設備群每分鐘電量（Wh）以Σ(e_i)/1000換算為kWh。完整小時需60個不同且有效的分鐘紀錄；缺值、衝突與部分日期明確標示，不自動補值。

資料流：使用者與時間設定→Agent選工具→受控資料／分析／知識→證據紀錄→回答草稿→檢查／至多一次修正→呈現或限制說明。處理流程圖見[Proposed Scheme](docs/07_proposed_scheme.md)及[流程圖源](docs/diagrams/agent_flowchart.mmd)。

## 4. AI Model / Analytics

| 項目 | 已確認的初版設計 |
|---|---|
| LLM | 單一、支援工具調用的雲端API規劃模型；供應商、固定模型ID與生成參數待選定。使用者目前沒有API服務，本階段不啟用。 |
| RF | RandomForestRegressor；200棵、max_depth=12、min_samples_leaf=5、random_state=42為初值。 |
| 特徵 | 過去1／2／24／168小時電量，過去3／24小時均值與標準差，已知日曆特徵。 |
| 基準 | 上一小時Persistence、前一天同時段Daily Seasonal Naive。 |
| 時間切分 | 格網上先定70%訓練、15%驗證、15%測試；凍結後可合併前85%重訓，測試不調參。 |
| 異常 | 之前56天相同時刻與平日／週末類型、至少14筆；修正MAD分數絕對值>3.5為候選。 |
| 異常不足 | 目標不完整、樣本不足或MAD=0時說明限制，不強算診斷。 |

這些是設計參數，不是已調參結論。完整前提、特徵缺失處理與官方技術來源見[方法與評估文件](docs/06_methods_and_evaluation.md)。

## 5. Domain Knowledge Integration

知識條目K01–K10涵蓋單位、設備粒度、缺值、比較、零分母、異常、預測、目標差異、行為成效與泛化。完整規則與來源見[能源知識條目](docs/08_domain_knowledge.md)。

先以概念／關鍵詞檢索，Agent需將知識與實際分析結果結合。未取回相應來源時不假造引用；引用到一般規則也不能證明特定設備成因。原文暫存本機references/，知識條目需保留可獨立查核的原始出處。

## 6. Algorithm / Evidence / Error Handling

核心演算法含有行號的Agent協調、電量統計、下一小時預測及MAD候選標記，見[Proposed Scheme](docs/07_proposed_scheme.md)。

證據紀錄至少含資料版本、回放時點、時間區間、欄位、品質狀態、工具／模型版本、參數、結果、單位與來源ID。模型內部思考過程不作為必要證據。

回答檢查數字、單位、日期、方向與引用。比對時允許四捨五入及電腦浮點運算造成的微小誤差；例如保留兩位小數時，四捨五入的容許差距為0.005，另保留浮點運算所需的極小容差。較難以固定規則判斷的文字推論與建議，仍須由人工評估是否有足夠依據。失敗不直接輸出未通過草稿；固定結構的終止回覆只使用已確認證據，或說明資料／方法／服務／預算限制。

工具上限8次，失敗嘗試計入；修正最多1次，兩者在同一任務中不重設。模糊需求可追問並結束本次處理，使用者補充後是另一任務。

## 7. Implementation Mapping（預計，尚未建立程式）

以下檔名為後續實作規劃，不是已存在或已測試程式。確認技術環境後可調整，屆時更新實際路徑與對應。

| 元件 | 預計程式／資料位置 | 目前狀態 |
|---|---|---|
| ①⑧ | app.py（Streamlit入口） | 未建立；已確認採Streamlit。 |
| ② | src/agent.py | 未建立；LLM服務與介面待選定。 |
| ③ | src/data_access.py | 未建立；契約見Algorithm 2。 |
| ④ | src/analytics.py、src/forecast.py | 未建立；方法與虛擬碼已整理。 |
| ⑤ | knowledge/energy_rules.json | 未建立；docs/08_domain_knowledge.md提供內容初稿。 |
| ⑥ | src/evidence.py | 未建立；證據欄位已規劃。 |
| ⑦ | src/validation.py | 未建立；規則及邊界已規劃。 |
| 離線訓練 | scripts/train_forecast.py、models/ | 未建立、未訓練。 |
| 評估 | evaluation/、results/ | 未建立、未執行。 |

## 8. How to Review / How to Run

Proposal階段可直接閱讀Markdown文件；架構與流程的Mermaid圖源可用支援Mermaid的檢視器顯示。目前沒有應用執行指令或安裝流程，不能以不存在的app.py宣稱可執行。

實作階段需補：環境與實際版本、資料自動取得與快取、模型訓練、LLM設定、應用啟動及評估指令。若需要憑證，使用環境設定且不納入版本控制。這些是待辦，不是本輪已安裝或運行的功能。

## 9. Evaluation / Results

| 層次 | 設計 |
|---|---|
| 預測 | 三方法共同比較時點；MAE／RMSE、各自可用率與樣本數。 |
| Agent | 獨立試測10題，不列入正式評估；50題正式，每類6一般＋4邊界；兩條件各3次，共300次預計任務。 |
| 對照 | 同LLM、工具、知識及資料，有／無外部檢查與修正；保留相同工具上限。 |
| 回答品質 | 任務完成、數字／時間／單位、證據一致性、適當限制與不必要拒答。 |
| 人工評估 | 兩位組員檢查建議與邊界題；證據支持、推論界線、可採取性各0–2分。 |
| 成本與穩定性 | 時間、工具、修正、用量及多次結果；不只報最佳次，不把同題重複視為獨立問題。 |

**Results：尚未執行，無結果。**預期產出為可追溯的分析Agent設計、題集與評估紀錄；不預填分數或改善幅度。300次任務不等於300次API呼叫。

## 10. Limitations / Future Work

- 單一舊家庭資料不代表台灣或所有家庭；沒有獨立設備、活動、天氣或適用費率資料。
- 資料缺值可能降低可分析範圍，無真實浪費／故障標籤，異常只提供候選。
- 固定規則不能完整理解所有文字；有引用不等於推論必然合理，須人工複核。
- RF、MAD門檻與工具上限未經本資料驗證；變更須在正式測試前記錄。
- LLM服務及版本可能影響可重現性；需記錄實際設定，供應商與模型ID尚待選定。
- 沒有實際建議採納與前後對照，不能宣稱節電、省費或減碳。
- 後續可研究更多家庭資料、補值敏感度與真實使用者測試；不擴張本次Proposal交付承諾。

## 11. 維護與交付狀態

| 已有內容 | 本機位置 |
|---|---|
| 決策記錄 | docs/00_decisions.md |
| 文獻及緒論 | docs/02_literature_review.md、docs/03_introduction_draft.md |
| Deep Research | docs/04_deep_research.md |
| 架構與方法 | docs/05_architecture_proposal.md、docs/06_methods_and_evaluation.md |
| 流程與演算法 | docs/07_proposed_scheme.md、docs/diagrams/ |
| 知識條目初稿 | docs/08_domain_knowledge.md |
| 文獻原文與書目 | references/；目前僅本機保存。 |

已整合 Proposal Word 與 PowerPoint，位於 `deliverables/`；文字、表格及技術圖形保留可編輯狀態。教師要求對照見 `docs/10_requirements_checklist.md`。介面已選 Streamlit；技術方案見 `docs/09_technology_and_interface.md`。LLM 供應商與固定模型版本待實作前選定，目前沒有實驗結果。封面資料由組員補上；Git 提交與推送由使用者執行。
