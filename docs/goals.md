# Goals — Mock Interview for Software Engineers

## System Identity

一個 CLI-first 的 AI 模擬面試工具，使用 Claude Agent SDK 建構。目標是讓準備 FAANG 風格面試的軟體工程師，透過高擬真的模擬面試獲得**客觀、不灌雞湯的評估**與**具體的補強方向**。

系統的核心價值不是 AI 的技術知識，而是「當好一個面試官」——行為模式、評估框架、引導策略都是刻意設計的。

---

## Goals (SHALL)

### G1 — 四種面試類型完整支援

系統 SHALL 支援以下四種面試類型，MVP 缺一不可：

| ID | 類型 | 互動模式 |
|----|------|----------|
| G1.1 | Coding (Algorithm) | 對話 + 本地檔案編輯 + run/submit |
| G1.2 | System Design | 純對話（接受文字描述或 mermaid 語法） |
| G1.3 | Behavioral | 純對話 |
| G1.4 | Technical Deep Dive | 純對話 |

一場完整模擬面試 SHALL 以**固定順序**執行所有被選中的 round。

### G2 — 面試官行為品質

#### G2.1 — 人格一致性
面試官 SHALL 維持冷靜、客觀、節制的語氣。可以給正面回饋（如「OK, that works」），但 SHALL NOT 過度讚美或鼓勵。

#### G2.2 — 引導而非給答案
面試中 SHALL NOT 直接揭示正確答案。SHALL 使用漸進式 hint 策略：
1. 方向性 hint（「你可以想想讀寫比例」）
2. 具體 hint（「讀多寫少的場景，通常會考慮什麼？」）
3. 每次給 hint 須在內部記錄，用於最終評估區分「獨立完成」vs「在提示下完成」

#### G2.3 — 流程守門
若候選人跳過應有步驟（如 coding 時未討論思路就直接寫 code），面試官 SHALL 主動拉回（「等一下，先跟我聊聊你的想法」）。

#### G2.4 — Interview Plan 機制
每場面試開始前 SHALL 生成結構化 interview plan（phases、時間分配、must_cover signals）。面試過程中 SHALL 定期（每 3-5 輪或每 5 分鐘）內部 check plan 進度，確保：
- 所有維度的 signal 最終被收集
- 時間分配不嚴重偏離
- 候選人有價值的延伸可以被跟隨，但不犧牲 must_cover 項目

Plan check 的結果 SHALL NOT 顯示給使用者。

### G3 — Coding 環節的執行環境

#### G3.1 — 題目與檔案
系統 SHALL 在面試開始前從題庫抽題，產生：
- 題目描述檔（問題說明、範例、constraints）
- 實作骨架檔（`.py`）
- 預寫好的 test cases

#### G3.2 — Run vs Submit 分離
- `run`：執行部分 test cases，讓使用者自行 debug。可反覆執行。
- `submit`：執行全部 test cases，作為最終判定。結果記錄進評估。

#### G3.3 — 討論先於實作
Coding 的標準流程 SHALL 為：
```
使用者口述暴力解 → 面試官確認/追問
→ 使用者口述優化解 → 面試官確認方向
→ 使用者開始實作 → run (debug) → submit (最終)
```

### G4 — 題目管理

#### G4.1 — 題庫制
Coding 題目 SHALL 從預建題庫（如 neetcode 150）抽取，test cases 預先撰寫並驗證。

題庫中每道題 SHALL 標記：
- 難度等級（Easy / Medium / Hard）
- 主題分類（Array, DP, Graph, Tree 等）

選題邏輯：根據 job profile 的 tech stack / domain 決定主題相關性，難度比 JD 推估的 level 再往上調一級（例如 JD 為 L4 則以 Hard 為主）。不做公司風格區分。

#### G4.4 — 題目重複策略
- **Coding**：SHALL NOT 對同一 candidate 重複出題。系統須追蹤每個 candidate 已做過的題目 ID，同職缺再面試時自動排除。題庫該難度/主題耗盡時 SHALL 提醒使用者。
- **System Design / Behavioral / Technical Deep Dive**：MAY 重複出題，因為每次可以挖掘更深或從不同角度延伸。

#### G4.2 — 面試前生成 + 自審
所有面試類型的題目 SHALL 在面試對話開始前完成生成。生成後 SHALL 自動執行一次 AI review pass，檢查：
- Coding：test cases 正確性、edge cases 覆蓋
- System Design：題目範圍適當性、可討論深度
- Technical Deep Dive：題目與 JD + candidate profile 的相關性
- Behavioral：題目與經歷的關聯性

題目生成和自審 SHALL 在獨立 context 中完成，不進入面試對話的 context。

#### G4.3 — 題庫品質保證
專案初期 SHALL 對全部題庫執行一次完整驗證，修復已知 bug。之後新增題目時逐題驗證。

### G5 — 評估系統

#### G5.1 — 結構化評分
每個面試類型 SHALL 有獨立的評估維度，每個維度獨立評分（1-5）：

- **Coding**：Problem Solving / Code Quality / Communication / Optimization
- **System Design**：需求釐清 / 高層架構 / 深入能力 / Trade-off 分析 / Scalability
- **Behavioral**：STAR 完整度 / 個人角色清晰度 / 結果導向 / Leadership signals
- **Technical Deep Dive**：概念正確性 / 理解深度 / 跨技術串聯 / 實戰經驗深度

#### G5.2 — Evaluator 獨立性與分層評估
Evaluator SHALL 作為獨立的 AI call 執行，不共享面試過程的 context。評估分兩層：
- **Round 評估**：每個 round 結束時獨立評估該 round 的 transcript + 對應 rubric，產出該 round 的維度評分
- **綜合評估**：所有 round 完成後，彙整各 round 評估結果，產出整體 level 判斷、強弱項分析、具體補強方向

#### G5.3 — 客觀無情的回饋
評估報告 SHALL：
- 直接指出與目標職缺的差距（如「你目前表現約 Junior 水準，離 L5 有明顯差距」）
- 給出具體弱項與對應的學習方向（如「建議深入讀 X 主題」）
- 標記哪些回答是獨立完成、哪些是在 hint 下完成
- SHALL NOT 使用安慰性語言或避重就輕

#### G5.4 — 面試後提供正解
面試結束的評估報告中 SHALL 包含正確答案 / 參考解法，讓使用者對照學習。

### G6 — 使用者資料管理

#### G6.1 — Candidate Profile
系統 SHALL 將使用者的原始資料（履歷 PDF、LinkedIn 等）處理成標準化 candidate profile（YAML），之後面試只帶 profile 進 context。

#### G6.2 — Job Profile
系統 SHALL 將 JD 處理成標準化 job profile（YAML），包含 tech stack、level、domain、面試重點。

#### G6.3 — 面試記錄持久化
每場面試 SHALL 產出包含以下內容的 session 檔案（YAML）：
- 完整對話記錄（含時間戳）
- 結構化評分
- Hint 記錄與標記
- Evaluator 的完整回饋

### G7 — 時間管理

#### G7.1 — 計時與暫停
系統 SHALL 追蹤每個 round 的經過時間，並支援使用者暫停（暫停時計時器停止）。

#### G7.2 — 時間注入
Orchestrator SHALL 定期將時間資訊注入面試 agent 的 context（作為不顯示給使用者的 metadata），讓面試官能做出時間相關的判斷（如「時間差不多了，我們進到下一個 phase」）。

### G8 — 面試官風格客製化

系統 SHALL 支援不同公司的面試風格 profile（如 Google 風格、Amazon 風格），影響：
- 面試行為（追問的方向偏好、深入的主題選擇）
- 評估標準的側重

Coding 題目的選擇不受公司風格影響（由 G4.1 的 JD-based 選題邏輯處理）。

### G9 — 環境設定

#### G9.1 — Setup 流程
系統 SHALL 提供設定腳本（setup script）或清楚的設定手冊，引導使用者完成：
- uv 虛擬環境建立
- Python 依賴安裝
- Anthropic API key 環境變數配置
- 驗證環境是否正確設定（如 health check 指令）

#### G9.2 — 零外部服務依賴
除 Anthropic API 外，系統 SHALL NOT 依賴其他外部服務。使用者 clone repo + 跑 setup 即可使用。

---

## Non-Goals (SHALL NOT)

| ID | 排除項目 | 原因 |
|----|----------|------|
| NG1 | 語音輸入/輸出 | MVP 只處理打字 |
| NG2 | 即時多人模式 | 單人練習工具 |
| NG3 | 付費/商業化功能 | 不在範圍內 |
| NG4 | Web UI | MVP 純 CLI，未來再議 |
| NG5 | 跨場次弱項彙整 | 使用者明確表示不需要 |
| NG6 | AI 即時生成 coding 題目 | test cases 品質無法保證，使用題庫制 |
| NG7 | 面試中揭示正確答案 | 破壞面試模擬的真實性 |

---

## Constraints

### C1 — 技術棧
- Runtime: Python + uv
- AI: Claude Agent SDK（Anthropic API）
- 使用者需自備 Anthropic API key（環境變數配置）
- 本地 CLI 工具，從 git clone 後直接可用

### C2 — Context 管理
- 每個面試 round 是獨立的 conversation，避免 context 過長導致品質下降
- 題目生成 + 自審在獨立 context 完成，不進入面試 context
- Round 之間透過結構化中間評估（JSON）傳遞必要資訊

### C3 — 成本意識
- 使用者付自己的 API 費用，系統設計 SHALL 避免不必要的 token 消耗
- Skill-based 架構：只載入當前 round 需要的 instruction set

### C4 — 資料全部本地
- 所有 candidate profile、job profile、session 記錄存在本地專案目錄
- 不依賴外部服務（除 Anthropic API）

---

## NFRs (Non-Functional Requirements)

### NFR1 — 面試體驗流暢度
面試對話的回應延遲 SHOULD 控制在使用者可接受的範圍內。如果 Agent SDK 的 tool loop 造成明顯延遲，需要優化 tool 設計。

### NFR2 — 評估一致性
同一份對話記錄交給 Evaluator 多次，評分差異 SHOULD 在 1 分以內（5 分制）。透過具體的 rubric anchor examples 降低 variance。

### NFR3 — 可擴充性
新增面試類型或評估維度 SHOULD 只需新增對應的 skill 檔案和 checklist，不需修改 orchestrator 核心邏輯。

### NFR4 — 題庫可維護
題庫 SHOULD 以結構化格式管理（YAML/JSON），方便新增、修改、分類篩選。
