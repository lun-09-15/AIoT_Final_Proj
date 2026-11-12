# Energy Detective：Related Work（Refactored, 2026-11-12）

> 重構目標：從「逐篇介紹」改為「**四條研究線 → 各自缺口 → 本專案定位**」。
> 原 [1]–[9] 的核對紀錄完整保留於 §9；新增 AI 可靠性文獻編號為 [17]–[22]（[10]–[16] 已被 Proposal PDF 的工具文件引用使用）。
> 新增文獻為廣泛引用的會議／期刊論文，**放入正式 PDF 前仍需組員依原文核對**，與既有核對流程一致。

## 1. 範圍與篩選

- **主題範圍**：家庭用電資訊回饋、住宅負載預測、能源領域 LLM Agent、LLM 工具使用與可靠性。
- **比例**：能源領域 5 筆（[1][2][3][8][22]）、AI 技術 9 筆（[4][5][6][9][17]–[21]），資料集 [7] 另計；近期動機以 2025–2026 為主，方法基礎允許較早經典文獻。
- **定位聲明**：這是範圍化比較，不是系統性文獻回顧；不宣稱「首次」或「沒有任何既有系統檢查可靠性」。

## 2. 研究線一：能源資訊回饋能改變行為，但「回答正確」不是它的研究問題

IEA 指出住宅約占全球建築能源需求 70%，且家庭能源結構因氣候與地區而異 [1]；需求彈性報告則說明「改變用電時點」與「減少用電量」是不同目標，系統效益不等於單戶省電 [8]。行為面，Boomsma 等人以荷蘭 802 戶 RCT 證實即時回饋使電力減少 2.2%、天然氣減少 6.9% [2]；Paunov 等人比較社會比較（nudge）與能力提升（boost），兩者皆改善用電趨勢但彼此差異不顯著 [3]。

**對本專案的意義**：這條研究線提供「為什麼值得做」的證據，但它研究的是顯示器或訊息介入，**不處理對話式分析是否正確、是否有依據**。本專案因此把「回答品質」與「節電成效」分成兩個驗證階段，只承諾前者（Core M5、Detail Q09）。

## 3. 研究線二：負載預測追求誤差最小，但預測準 ≠ 回答對

Muqtadir 等人以 LightGBM／XGBoost／CatBoost 集成做下一小時住宅負載預測，指出表現隨站點而異 [6]；Béraud 等人在約 42,000 戶的年用電估計中比較多種模型，RF 表現佳，但最終因透明度與商業一致性選用自訂決策樹 [9]。家庭設備粒度方面，非侵入式負載監測（NILM）自 Hart [22] 起即嘗試從總表拆解個別電器，顯示「設備群 → 單一電器」本身就是一個需要專門方法與資料的困難問題。

**對本專案的意義**：預測研究提供方法與基準比較的習慣（Trade-off C2），但其評估單位是預測誤差，**無法回答對話中的數字與建議是否被證據支持**。本專案因此先建 Persistence／Daily Seasonal Naive 基準再比較 RF，並在無設備級資料時禁止單一電器歸因（Detail Q04）。

## 4. 研究線三：能源 LLM Agent 已能對話與操作，但可靠性仍是開放問題

He 與 Jazizadeh 的情境感知建築能源 Agent 整合資料分析、設備控制與知識檢索；在 Pecan Street 四戶、120 個查詢的評估中，作者報告能源分析回答正確率約 77%、成本管理約 49%，並指出生成程式分析的穩定性與重現性問題 [4]。Jonah 等人以 ReAct 與原生工具調用做家庭設備排程，與 MILP 比較後發現原生工具介面較自由文字解析可靠，但在限制衝突情境下，文字解釋與實際動作可能不一致 [5]。

**對本專案的意義**：這兩篇是最接近的前作，它們證明「LLM + 能源工具」可行，也同時**量化了它的錯誤率**。本專案不追求更多功能（不做控制與排程），而是在分析任務上把可靠性做成架構層級的保證（Trade-off C3）。

## 5. 研究線四：LLM 工具使用與可靠性——方法存在，但未落到能源資料語意

- **工具使用範式**：ReAct 讓 LLM 交錯產生推理與行動、以外部觀察修正後續步驟 [17]；Toolformer 顯示模型能學會在適當時機呼叫計算器、搜尋等 API，以補足自身計算與事實弱點 [18]。→ 支持本專案「LLM 協調、工具計算」的分工（Design D1）。
- **自我修正的侷限**：Huang 等人指出，在缺乏外部回饋時，LLM 的內在自我修正常無法提升推理正確性，甚至可能降低表現 [19]。→ 支持採用**外部**規則檢查而非讓同一模型自評（Design D2）。
- **驗證再回答**：Chain-of-Verification 讓模型先起草、再規劃並獨立回答驗證問題，最後產生修正後回答，以降低幻覺 [20]；Self-Refine 以同一模型反覆「回饋—修正」提升多種任務品質 [21]。→ 本專案借用「先驗證、有限次修正」的流程，但**驗證依據是工具證據紀錄**，並把修正上限固定為 1 次以控制成本（Design D2、D3）。

**對本專案的意義**：通用可靠性方法多以問答事實或推理正確性為對象，**沒有處理能源資料特有的語意錯誤**——kW／kWh 混淆、回放時間邊界、缺值與部分觀測、設備群粒度、百分比零分母。這正是本專案驗證規則的切入點。

## 6. Article Summary Table

### 6.1 能源領域與預測（原表，內容不變）

| Ref. | Year | Problem | AI Method | Domain Knowledge | Dataset | Findings | Limitation |
|---|---|---|---|---|---|---|---|
| [1] IEA | 2025 | 住宅能源效率的需求與改善方向 | 不適用；官方能源統計與政策分析 | 住宅能源用途、設備效率、氣候與地區差異 | IEA 能源統計與跨國部門分析 | 住宅約占建築能源需求 70%；家庭能源結構因地區而異 | 本專案適用範圍：宏觀能源背景，不能證明家庭 Agent 效果，不能當作家庭用電占比 |
| [2] Boomsma et al. | 2025 | 即時能源資訊是否改變住宅能源使用？ | 不適用；RCT 與統計分析 | 智慧電表、能源資訊呈現、成本顯著性與行為改變 | 荷蘭七地區 802 戶分析樣本，電力／天然氣紀錄與問卷 | 研究報告電力減少 2.2%、天然氣減少 6.9% | 作者提及問卷自我選擇；本案判斷：自願申請、使用顯示器的研究情境，不等同對話 Agent |
| [3] Paunov et al. | 2026 | 社會比較資訊與能力提升提示的成效是否不同？ | 不適用；24 週隨機實地實驗 | 社會規範、節能能力、動機與參與程度 | 瑞典學生住宅，140 戶納入分析；電表與問卷；OSF 提供資料 | 兩種介入均改善相對控制趨勢；彼此差異未達顯著 | 作者指出學生樣本與自願參與、可能資訊分享、參與度衰退；不能推論兩策略完全等效 |
| [4] He & Jazizadeh | 2025 | 如何以自然語言支援具情境感知能力的能源管理？ | LLM Agent、工具調用、程式分析與知識檢索 | 建築設定、用電、費率、設備狀態與使用偏好 | Pecan Street 四戶案例，15 分鐘資料；120 個查詢 | 作者報告能源分析回答正確率 77%、成本管理 49% | 作者指出生成程式分析的穩定性／重複性問題；設備控制使用模擬 API。本案不以此百分比直接評分自有系統 |
| [5] Jonah et al., v2 | 2026 | 如何把自然語言需求轉為符合限制的家庭設備時程？ | ReAct、原生工具調用、知識庫；與 MILP 比較 | 動態電價、光電、設備時限、功率上限與可行性 | 英國 Octopus Agile、氣象／光電估計、家庭需求；歷史資料與模擬請求 | 原生工具介面較自由文字解析可靠；一般低成本表現不能保證衝突情境下遵守限制 | 作者指出單一家庭配置與市場、有限設備類型、歷史週期及模擬請求；未驗證長期真實家庭節省 |
| [6] Muqtadir et al. | 2025 | 如何改善下一小時住宅負載預測？ | LightGBM、XGBoost、CatBoost 集成 | 負載時間變化、氣象、站點差異、缺值與異常處理 | Building Data Genome Project 2 的住宅用途資料與氣象／metadata；13 站點評估 | 在原文比較中呈現集成預測效果，且站點表現有差異 | 本案比較判斷：資料不是 UCI 單戶；工作重點為負載預測，不是自然語言回答與證據鏈評估 |
| [8] IEA | 2025 | 需求彈性如何改善電力系統運作？ | 不適用；官方政策與系統分析 | 負載轉移、削峰、系統效率、成本與使用需求 | IEA 系統與案例分析 | 調整用電時點／數量可帶來系統效益；須與能源效率整合 | 本案適用範圍：系統效益不是單戶已量測成效，不能保證移時會降低該戶總電量或費用 |
| [9] Béraud et al. | 2024 | 家庭能源估計如何兼顧誤差、透明度及商業一致性？ | Gradient Boost、Random Forest、線性迴歸、自訂決策樹等比較 | 年用電估計、住房特徵、帳單預估及異常客群 | papernest 約 42,000 客戶；以至少 70 天讀值推估年用電 | 作者選用可解釋自訂樹，並指出異常客群的韌性問題；RF 在原文比較中表現較佳 | 年用電／新客戶估計，不是本案下一小時預測；資料來自 papernest 客戶紀錄，不能直接比較分數；arXiv v1 |

### 6.2 LLM 工具使用與可靠性（新增，待組員核對原文）

| Ref. | Year | Problem | AI Method | Domain Knowledge | Dataset | Findings | Limitation（對本案） |
|---|---|---|---|---|---|---|---|
| [17] Yao et al. (ReAct) | 2023 | LLM 如何結合推理與外部行動？ | 交錯 reasoning trace 與 action 的提示框架 | 不適用（通用） | HotpotQA、FEVER、ALFWorld、WebShop 等 | 推理與行動交錯可利用外部觀察減少幻覺、提升互動任務表現 | 未定義行動結果與最終回答的一致性檢查；本案補上證據綁定與驗證 |
| [18] Schick et al. (Toolformer) | 2023 | 模型能否自學何時呼叫外部工具？ | 自監督產生 API 呼叫標註後微調 | 不適用（通用） | 多種下游任務（含數學、QA） | 呼叫計算器等工具可補足模型計算弱點 | 需微調；本案採雲端 API 的 Tool Calling，不做訓練 |
| [19] Huang et al. | 2024 | LLM 能否在無外部回饋下自我修正推理？ | 內在自我修正（intrinsic self-correction）實驗 | 不適用（通用） | 數學與常識推理基準 | 無外部回饋時自我修正常無助益，可能降低表現 | 支持本案採外部規則檢查；未涉及能源資料語意 |
| [20] Dhuliawala et al. (CoVe) | 2024 | 如何降低 LLM 生成中的幻覺？ | 起草 → 規劃驗證問題 → 獨立回答 → 修正 | 不適用（通用） | 清單型問題、閉卷 QA、長文生成 | 驗證步驟降低幻覺 | 驗證仍由模型自身回答；本案改以工具證據為驗證依據 |
| [21] Madaan et al. (Self-Refine) | 2023 | 同一 LLM 能否反覆回饋並改善輸出？ | 迭代 feedback–refine | 不適用（通用） | 7 類生成任務 | 多數任務品質提升 | 多輪修正增加成本；本案上限 1 次以控制延遲 |
| [22] Hart | 1992 | 能否從總表拆解個別電器用電？ | 非侵入式負載監測（NILM）訊號特徵 | 電器負載特徵、狀態轉換 | 住宅總表量測 | 奠定 NILM 研究方向 | 需高頻或專門資料；本案 UCI 設備群資料不足以做單一電器歸因 |

## 7. 功能比較矩陣（本專案定位）

| 能力 | [2][3] 行為回饋 | [6][9] 負載預測 | [4] 能源 Agent | [5] 排程 Agent | [20][21] 通用驗證 | **Energy Detective** |
|---|---|---|---|---|---|---|
| 自然語言互動 | — | — | ✓ | ✓ | ✓ | ✓ |
| 數值由工具計算 | — | ✓ | 部分（生成程式） | ✓ | — | ✓ |
| 結果 ID／證據紀錄 | — | — | — | — | — | ✓ |
| 外部回答檢查 | — | — | — | 部分（限制檢查） | 模型自驗 | ✓（規則對證據） |
| 能源語意規則（單位、時間邊界、缺值、設備粒度） | — | 部分（缺值處理） | — | 部分（功率上限） | — | ✓ |
| 預測對照簡單基準 | — | ✓ | — | MILP 對照 | — | ✓ |
| 工具／修正上限 | — | — | — | — | — | ✓（8／1） |
| 設備控制／排程 | — | — | ✓ | ✓ | — | ✗（Out of scope） |
| 實測節電 | ✓ | — | — | — | — | ✗（不宣稱） |

> 「—」表示該研究不以此為目標，不代表其缺陷；「部分」依原文所述。矩陣用於說明定位，不是優劣排名。

## 8. Research Gap → Our Project

| 階段 | 歸納 |
|---|---|
| **Existing Research** | 資訊回饋能改變用電 [2][3]；負載預測有成熟基準 [6][9]；能源 LLM Agent 已能對話與操作 [4][5]；通用 LLM 已有工具使用 [17][18] 與驗證方法 [20][21]。 |
| **Limitations** | 行為研究不驗證對話分析；預測誤差不等於回答正確；能源 Agent 報告明顯錯誤率與重現性問題 [4][5]；自我修正缺外部回饋時效果有限 [19]；通用驗證未處理能源資料語意。 |
| **Gap** | 缺少一個**把能源語意規則、工具證據與外部回答檢查整合**、並以對照實驗量化其效益與成本的家庭用電 Agent。 |
| **Our Project** | Energy Detective：工具計算 + 證據紀錄 + 外部回答檢查（≤8 工具、≤1 修正）；以 RQ1–RQ3 分層評估預測、任務正確性與證據一致性。 |

設計啟發（對應 `openspec/changes/build-energy-detective-agent/design.md`）：

1. 電量、差值、比例由工具計算，LLM 不心算（[4][17][18] → D1）。
2. 外部規則檢查優於同模型自評（[19][20] → D2）。
3. 修正有上限，成本可預測（[21] → D3）。
4. 直接觀察、預測與原因假設分開呈現（[4][5] → result-presentation）。
5. 無設備級資料不做單一電器歸因（[7][22] → answer-validation）。

## 9. 核對紀錄與適用界線（原 [1]–[9]，保留）

- [1] 已核對報告住宅相關正文及 PDF 第 25 頁圖表；全文抽取已存 references/D1/fulltext_pdf.txt。
- [2] 已核對作者、摘要、樣本與研究設計、結論，以及問卷自我選擇說明；不是本專案的行為成效承諾。
- [3] 已核對原始 XML 的樣本、介入設計與 Discussion；140 戶為分析樣本，不是最初招募數。
- [4] 引用 arXiv v1，2025-12-31；核對方法、資料與評估／討論段落。不是已確認正式期刊出版的引用。
- [5] 引用 arXiv v2，2026-07-28；已核對新版五位作者、五個模型後端、結論與第 6.3 節限制。
- [6] 已核對 XML 的 Dataset、Results and evaluation、Table 2 與 Conclusion；摘要中的 R² = 0.9745 對應表中 BE06，本提案不將其泛化。
- [8] 核對摘要與需求彈性／效率相關段落。
- [9] 核對 Methodology、Results 與 Conclusion；正式期刊出版未確認。
- [17]–[22] **待核對**：請依下列書目取得原文，確認年份、會議名稱與本文引述內容後，再放入正式 PDF。

## 10. References

[1] International Energy Agency. (2025). *Energy Efficiency 2025*. Published 20 November 2025. [官方報告](https://www.iea.org/reports/energy-efficiency-2025)；[住宅／建築章節](https://www.iea.org/reports/energy-efficiency-2025/buildings)。本機：references/D1/report.pdf。

[2] Boomsma, M., Vringer, K., & van Soest, D. (2025). The impact of real-time energy consumption feedback on residential gas and electricity usage. *Journal of Environmental Economics and Management, 132*, 103163. [DOI](https://doi.org/10.1016/j.jeem.2025.103163)。

[3] Paunov, Y., Grüne-Yanoff, T., Marchionni, C., & Schwirplies, C. (2026). A randomized field experiment comparing nudges and boosts for household electricity conservation in student housing. *Scientific Reports, 16*, 27689. [DOI](https://doi.org/10.1038/s41598-026-69386-6)。

[4] He, T., & Jazizadeh, F. (2025). Context-aware LLM-based AI Agents for Human-centered Energy Management Systems in Smart Buildings. *arXiv:2512.25055v1*. [固定版本](https://arxiv.org/abs/2512.25055v1)。

[5] Jonah, S., Moses, Q., Babatunde, A., Ajao-Olarinoye, M., & Bammeke, D. (2026). LLMs for Agentic Home Energy Management. *arXiv:2607.04569v2*. [固定版本](https://arxiv.org/abs/2607.04569v2)。

[6] Muqtadir, A., Li, B., Ying, Z., Songsong, C., & Kazmi, S. N. (2025). Nowcasting the next hour of residential load using boosting ensemble machines. *Scientific Reports, 15*, 7157. [DOI](https://doi.org/10.1038/s41598-025-91767-6)。

[7] Hebrail, G., & Berard, A. (2006). *Individual Household Electric Power Consumption* [Dataset]. UCI Machine Learning Repository. [DOI](https://doi.org/10.24432/C58K54)。

[8] International Energy Agency. (2025). *The Value of Demand Flexibility: Benefits beyond balancing*. Published 23 December 2025. [官方來源](https://www.iea.org/reports/the-value-of-demand-flexibility)。

[9] Béraud, P., Rioux, M., Babany, M., de La Chevasnerie, P., Theis, D., Teodori, G., Pinguet, C., Rigaud, R., & Leclerc, F. (2024). An explainable machine learning approach for energy forecasting at the household level. *arXiv:2410.14416v1*. [固定版本](https://arxiv.org/abs/2410.14416v1)。

[10]–[16] 為 Proposal PDF 中的工具／官方文件（scikit-learn、NIST、OpenAI、Streamlit），見 PDF 第 9 章。

[17] Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2023). ReAct: Synergizing reasoning and acting in language models. *ICLR 2023*. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)。

[18] Schick, T., Dwivedi-Yu, J., Dessì, R., Raileanu, R., Lomeli, M., Zettlemoyer, L., Cancedda, N., & Scialom, T. (2023). Toolformer: Language models can teach themselves to use tools. *NeurIPS 2023*. [arXiv:2302.04761](https://arxiv.org/abs/2302.04761)。

[19] Huang, J., Chen, X., Mishra, S., Zheng, H. S., Yu, A. W., Song, X., & Zhou, D. (2024). Large language models cannot self-correct reasoning yet. *ICLR 2024*. [arXiv:2310.01798](https://arxiv.org/abs/2310.01798)。

[20] Dhuliawala, S., Komeili, M., Xu, J., Raileanu, R., Li, X., Celikyilmaz, A., & Weston, J. (2024). Chain-of-verification reduces hallucination in large language models. *Findings of ACL 2024*. [arXiv:2309.11495](https://arxiv.org/abs/2309.11495)。

[21] Madaan, A., Tandon, N., Gupta, P., et al. (2023). Self-Refine: Iterative refinement with self-feedback. *NeurIPS 2023*. [arXiv:2303.17651](https://arxiv.org/abs/2303.17651)。

[22] Hart, G. W. (1992). Nonintrusive appliance load monitoring. *Proceedings of the IEEE, 80*(12), 1870–1891. [DOI](https://doi.org/10.1109/5.192069)。
