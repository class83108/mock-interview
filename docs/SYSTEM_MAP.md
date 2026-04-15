# SYSTEM_MAP — Mock Interview for Software Engineers

> 綜合 [goals.md](goals.md) 與 [dominant-ops.md](dominant-ops.md)，定義元件邊界、資料流與變更協議。
> 開發時的單一導航來源。

---

## Component Map

```
┌─────────────────────────────────────────────────────────────────┐
│                            CLI Shell                            │
│  指令路由、使用者 I/O、pause/resume 控制                          │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                          Orchestrator                           │
│  Session 生命週期、round 排序、timer、context bridge              │
│  ┌─────────┐                                                    │
│  │  Timer   │ 計時、暫停、時間注入 (G7)                           │
│  └─────────┘                                                    │
└───┬──────────┬──────────┬──────────┬──────────┬────────────────┘
    │          │          │          │          │
    ▼          ▼          ▼          ▼          ▼
┌────────┐┌────────┐┌──────────┐┌────────┐┌──────────────────┐
│Profile ││Problem ││Interview ││  Code  ││    Evaluator     │
│Service ││Service ││  Agent   ││ Runner ││ (獨立 AI calls)  │
│        ││        ││ (DOM-1)  ││        ││ (DOM-2)          │
└────────┘└────────┘└──────────┘└────────┘└──────────────────┘
    │          │          │          │          │
    ▼          ▼          ▼          ▼          ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Data Layer                              │
│  ┌──────────┐ ┌──────────┐ ┌───────────┐ ┌──────────────────┐  │
│  │ Profiles │ │ Problems │ │Transcript │ │  Session Store   │  │
│  │ (YAML)   │ │ (2 層)   │ │ Recorder  │ │  (YAML)          │  │
│  └──────────┘ └──────────┘ └───────────┘ └──────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Skills & Config                            │
│  ┌──────────────┐ ┌──────────────┐ ┌─────────────────────────┐ │
│  │ Interviewer  │ │  Evaluator   │ │  Company Style Profiles │ │
│  │ Skills (.md) │ │ Rubrics (.md)│ │  (YAML)                 │ │
│  └──────────────┘ └──────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 各元件職責

| Component | 職責 | 擁有的資料 | 關聯 Goal | 關聯 DOM |
|-----------|------|-----------|-----------|----------|
| **CLI Shell** | 指令解析、使用者 I/O 顯示、pause/resume 觸發 | 無持久資料 | G9 | — |
| **Orchestrator** | Session 生命週期管理：round 排序、round 間 context bridge、timer 控制、觸發 evaluator | Session 狀態（in-memory） | G1, G7, C2 | 協調全部 |
| **Timer** | 計時、暫停/恢復、產出時間注入 payload | 各 round 累計時間 | G7.1, G7.2 | 服務 DOM-1 |
| **Profile Service** | 原始資料 → 標準化 YAML、profile CRUD | candidate / job profile 檔案 | G6.1, G6.2 | — |
| **Problem Service** | Coding 選題（含去重）、非 Coding 題目查詢/生成/自審/持久化 | 題庫索引、generated problems、candidate 已用題目記錄 | G4.1-G4.4 | — |
| **Interview Agent** | 面試對話的 Claude Agent。載入對應 skill + base behavior + plan。管理 hint 追蹤和 plan check | 當前 round 的 conversation context、plan state、hint log、memory（compaction 用） | G2, G3.3, G8 | **DOM-1, DOM-3** |
| **Code Runner** | 產出題目檔案骨架、執行 run（部分 tests）/ submit（全部 tests） | 題目檔案、test cases、執行結果 | G3.1, G3.2 | — |
| **Transcript Recorder** | 即時記錄對話、序列化時過濾內部 tool calls（防 AP-3） | 原始 transcript、filtered transcript | G6.3 | 服務 DOM-2 |
| **Evaluator** | 獨立 AI calls：per-round 評估 + 綜合評估 + 報告生成（含正解） | 評估結果 JSON | G5.1-G5.4 | **DOM-2** |
| **Session Store** | Session YAML 持久化、candidate 題目歷史追蹤 | session 檔案 | G6.3, G4.4 | — |
| **Skills & Config** | 靜態 prompt 檔案：interviewer skills、evaluator rubrics、leveling rubric、company style profiles | .md / .yaml 檔案 | G2, G5, G8, NFR3 | 被 DOM-1, DOM-2 消費 |

---

## Boundary Map

### 資料流：一場面試的完整路徑

```
使用者啟動面試
    │
    ▼
[CLI Shell] ──"start_interview(candidate_id, job_id)"──▶ [Orchestrator]
    │
    │  1. 載入 profiles
    ▼
[Orchestrator] ──"load(candidate_id)"──▶ [Profile Service] ──▶ CandidateProfile (YAML)
[Orchestrator] ──"load(job_id)"────────▶ [Profile Service] ──▶ JobProfile (YAML)
    │
    │  2. 生成題目（獨立 context，不進面試 conversation）
    ▼
[Orchestrator] ──"prepare(job_profile, candidate_profile)"──▶ [Problem Service]
    │                                                              │
    │            Coding: 從 problem-bank/ 選題（去重 candidate 已用 ID）
    │            SD/BQ/DD: 查 generated-problems/ 有無匹配題目
    │              ├─ 有匹配 → 複用（或選擇重新生成以獲得不同角度）
    │              └─ 無匹配 → AI 生成 + 自審 + 持久化到 generated-problems/
    │                                                              │
    │                                                              ▼
    │                                                    RoundProblems[]
    │
    │  3. 逐 round 執行（固定順序）
    ▼
┌─── Round Loop ──────────────────────────────────────────────────────┐
│                                                                     │
│  [Orchestrator]                                                     │
│      │                                                              │
│      ├── 載入對應 skill + base behavior + company style             │
│      ├── 生成 interview plan                                        │
│      ├── 建立新 conversation（獨立 context）                         │
│      │                                                              │
│      ▼                                                              │
│  [Interview Agent] ◄──────── 時間注入 ◄──── [Timer]                 │
│      │                                                              │
│      ├── 對話 loop（DOM-1）                                         │
│      │     ├── 使用者輸入                                            │
│      │     ├── Agent 回應（interviewer persona）                     │
│      │     ├── [Transcript Recorder] 即時記錄每輪                    │
│      │     ├── 每 3-5 輪：plan check tool call（DOM-3）             │
│      │     └── compaction 觸發時：關鍵資訊 → memory                  │
│      │                                                              │
│      ├── (Coding only) 使用者觸發 run/submit                        │
│      │     └── [Code Runner] 執行 → 結果回傳 Agent                  │
│      │                                                              │
│      └── Round 結束                                                  │
│           │                                                         │
│           ▼                                                         │
│  [Transcript Recorder] ──"get_filtered()"──▶ FilteredTranscript     │
│           │                                                         │
│           ▼                                                         │
│  [Evaluator] ──"evaluate_round(transcript, rubric)"──▶              │
│           │                                  RoundEvaluation (JSON)  │
│           │                                                         │
│           ▼                                                         │
│  [Orchestrator] 收到 RoundEvaluation，作為下一 round 的 context      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
    │
    │  4. 綜合評估
    ▼
[Evaluator] ──"synthesize(round_evaluations[], job_profile)"──▶ FinalReport (JSON)
    │
    │  5. 持久化
    ▼
[Session Store] ──"save(session)"──▶ session_{id}.yaml
    │
    │  6. 顯示報告
    ▼
[CLI Shell] 渲染 FinalReport 給使用者
```

### 題目的兩層儲存

```
problem-bank/                    # 第一層：Coding 題庫（靜態，預建）
├── index.yaml                   #   題目索引（ID、難度、主題分類）
└── problems/
    ├── two-sum/
    │   ├── problem.md           #   題目描述
    │   ├── skeleton.py          #   實作骨架
    │   ├── solution.py          #   參考解（評估報告用）
    │   └── tests.py             #   預寫 test cases
    └── ...

data/generated-problems/         # 第二層：非 Coding 題目（動態，AI 生成後持久化）
├── system-design/
│   └── sd_{topic}_{id}.yaml     #   例：sd_rate-limiter_001.yaml
├── behavioral/
│   └── bq_{topic}_{id}.yaml
└── technical-deep-dive/
    └── dd_{topic}_{id}.yaml

# 每個 generated problem 的 schema：
# ---
# id: "sd_rate-limiter_001"
# type: "system_design"
# topic: "rate limiting"
# target_level: "L5"
# relevant_tech_stack: ["distributed systems", "Redis", "API gateway"]
# relevant_domains: ["backend", "infrastructure"]
# generated_from_job_ref: "job_123"      # 最初為哪個 job 生成
# self_review_passed: true
# created_at: "2026-04-15"
# ---
# (題目內容)
```

**Problem Service 的選題邏輯：**
- Coding：從 `problem-bank/index.yaml` 篩選（難度 + 主題） → 排除 candidate 已用 ID → 選題
- 非 Coding：用 `relevant_tech_stack` + `relevant_domains` + `target_level` 在 `generated-problems/` 中搜尋匹配題目
  - 匹配分數高 → 複用（SD/BQ/DD 允許重複，G4.4）
  - 無匹配或使用者要求新題 → AI 生成 + 自審 + 存入 `generated-problems/`

### 關鍵 Contracts（跨元件的資料格式）

| Contract | 生產者 | 消費者 | 格式 | 變更風險 |
|----------|--------|--------|------|---------|
| **CandidateProfile** | Profile Service | Problem Service, Interview Agent, Evaluator | YAML | 高 — 三個消費者 |
| **JobProfile** | Profile Service | Orchestrator, Problem Service, Interview Agent, Evaluator | YAML | 最高 — 四個消費者 |
| **CodingProblem** | Problem Bank (靜態) | Interview Agent, Code Runner | md + py | 中 — 兩個消費者，格式穩定 |
| **GeneratedProblem** | Problem Service (AI 生成) | Interview Agent, Session Store (ref) | YAML | 中 — 格式需穩定以支持跨 session 複用 |
| **InterviewPlan** | Interview Agent (生成) | Interview Agent (plan check tool) | JSON (internal) | 低 — 單一元件內部 |
| **FilteredTranscript** | Transcript Recorder | Evaluator | JSON | 高 — 直接影響評估品質 (AP-3) |
| **RoundEvaluation** | Evaluator (per-round) | Evaluator (synthesis), Orchestrator (context bridge) | JSON | 高 — 兩個消費者 |
| **FinalReport** | Evaluator (synthesis) | CLI Shell (顯示), Session Store (持久化) | JSON | 中 |
| **HintLog** | Interview Agent | Transcript Recorder, Evaluator | JSON (embedded) | 中 — 影響「獨立 vs hint 下完成」標記 |
| **TimePayload** | Timer | Interview Agent (via Orchestrator) | JSON | 低 — 簡單結構 |
| **UsedProblemIds** | Session Store | Problem Service (去重查詢) | candidate YAML 內的 list | 低 — 簡單結構 |

### Context 隔離邊界

```
Context A (一次性)        Context B (每 round 一個)     Context C (每 round 結束)
┌──────────────────┐    ┌──────────────────────┐    ┌────────────────────────┐
│ Problem Service  │    │  Interview Agent     │    │  Evaluator             │
│                  │    │                      │    │                        │
│ - 題目生成       │    │ - system prompt      │    │ - filtered transcript  │
│ - 自審 pass      │    │ - skill (.md)        │    │ - evaluator rubric     │
│                  │    │ - interview plan     │    │ - job profile          │
│ 獨立 AI call     │    │ - candidate profile  │    │                        │
│ 結果持久化到     │    │ - job profile        │    │ 獨立 AI call           │
│ generated-       │    │ - problem            │    │ 不看面試 context       │
│ problems/        │    │ - company style      │    │                        │
│                  │    │ - 對話 (累積)         │    │                        │
│                  │    │ - memory (compaction) │    │                        │
│                  │    │                      │    │                        │
│                  │    │ cache_control 覆蓋：  │    │                        │
│                  │    │ system prompt ~ plan  │    │                        │
│                  │    │ 為靜態 cached 區段    │    │                        │
└──────────────────┘    └──────────────────────┘    └────────────────────────┘
```

---

## Change Protocol

### 變更一個元件時，檢查什麼

| 如果你改了... | 必須檢查... | 原因 |
|--------------|------------|------|
| **CandidateProfile schema** | Problem Service 選題邏輯、Interview Agent system prompt 中的 profile 引用、Evaluator 的 level 比較邏輯 | 3 個消費者 |
| **JobProfile schema** | Problem Service、Orchestrator round 決定、Interview Agent、Evaluator — 全部 | 消費者最多的 contract |
| **Interviewer skill 檔案** | 手動測試 persona 穩定性（DOM-1 風險）、確認 plan check tool 的觸發頻率未被影響 | TL-1: LLM 傾向 helpful 的對抗是持續的 |
| **Evaluator rubric** | 跑同一份 transcript 兩次確認 variance ≤ 1 (NFR2)、確認 anchor examples 與維度一致 | AP-6: 錨定效應 |
| **Plan check tool schema** | 確認 Agent 回傳結構化 JSON 而非純文字 | AP-5: 空轉風險 |
| **Transcript Recorder 過濾邏輯** | 確認 internal tool calls（plan check、hint strategy）不出現在 filtered transcript | AP-3: Evaluator 污染 |
| **Compaction / memory 機制** | 確認 hint log、signal status、候選人關鍵思路有被保留 | AP-2: 資訊遺失 |
| **Problem Bank 格式** | Problem Service 解析邏輯、Code Runner 檔案產生邏輯 | 兩個消費者 |
| **GeneratedProblem schema** | Problem Service 匹配邏輯、Interview Agent 題目解析、Session Store ref 解析 | 跨 session 複用需要格式穩定 |
| **RoundEvaluation JSON schema** | Evaluator synthesis 邏輯、Orchestrator context bridge 邏輯 | 2 個消費者 |
| **新增面試類型** | 需新增：skill .md + evaluator rubric .md + checklist .md + Orchestrator round config | NFR3 |
| **Company style profile** | Interview Agent 行為、Evaluator 側重，不影響 Problem Service（G8） | G8 邊界 |

### 高風險變更（需額外審查）

以下變更直接觸及 dominant operations，需跑完整面試 round 驗證：

1. **Interview Agent 的 system prompt 或 skill 變更** → DOM-1 風險，跑至少一輪 coding + 一輪 SD 驗證 persona 穩定性
2. **Transcript Recorder 過濾邏輯變更** → DOM-2 風險，驗證 evaluator 輸入的乾淨度
3. **Evaluator rubric 或 synthesis 邏輯變更** → DOM-2 風險，同一 transcript 跑兩次比較 variance
4. **Compaction 策略變更** → DOM-1 + AP-2 風險，驗證長對話（30+ 輪）後 agent 仍記得關鍵資訊

### 安全變更（影響範圍有限）

1. **新增 Problem Bank 題目** → 只需逐題驗證 test cases 正確性
2. **新增 company style profile** → 只需測試該 style 下的面試行為
3. **CLI Shell UI 調整** → 不影響面試品質
4. **Session Store 格式擴充**（加欄位） → 向後相容即可
5. **新增 generated problem** → Problem Service 自審通過即可

---

## 目錄結構

```
mock-interview/
├── src/
│   ├── cli/                    # CLI Shell
│   │   └── app.py
│   ├── orchestrator/           # Orchestrator + Timer
│   │   ├── session.py          #   session 生命週期
│   │   ├── timer.py            #   計時 + 暫停 + 時間注入
│   │   └── context_bridge.py   #   round 間 context 傳遞
│   ├── profiles/               # Profile Service
│   │   ├── candidate.py
│   │   └── job.py
│   ├── problems/               # Problem Service
│   │   ├── selector.py         #   coding 選題 + 去重
│   │   ├── generator.py        #   非 coding 題目生成 + 自審
│   │   ├── matcher.py          #   generated problems 匹配邏輯
│   │   └── store.py            #   generated problems 持久化
│   ├── interview/              # Interview Agent
│   │   ├── agent.py            #   agent 建構 + conversation loop
│   │   ├── plan.py             #   plan 生成 + check tool
│   │   └── memory.py           #   compaction 前的資訊提取
│   ├── coding/                 # Code Runner
│   │   └── runner.py           #   run / submit 執行
│   ├── transcript/             # Transcript Recorder
│   │   └── recorder.py         #   記錄 + 過濾
│   ├── evaluator/              # Evaluator
│   │   ├── round_eval.py       #   per-round 評估
│   │   ├── synthesis.py        #   綜合評估 + 報告
│   │   └── report.py           #   報告渲染
│   └── store/                  # Session Store
│       └── session.py          #   YAML 持久化 + 題目歷史
│
├── skills/                     # Skills & Config（靜態檔案）
│   ├── base/
│   │   └── interviewer-behavior.md
│   ├── interviewer/
│   │   ├── coding.md
│   │   ├── system-design.md
│   │   ├── behavioral.md
│   │   └── technical-deep-dive.md
│   ├── evaluator/
│   │   ├── coding.md
│   │   ├── system-design.md
│   │   ├── behavioral.md
│   │   └── technical-deep-dive.md
│   ├── leveling/
│   │   └── rubric.md
│   ├── checklists/
│   │   ├── coding-dimensions.md
│   │   ├── system-design-dimensions.md
│   │   └── technical-deep-dive-dimensions.md
│   └── company-styles/
│       ├── google.yaml
│       ├── amazon.yaml
│       └── meta.yaml
│
├── problem-bank/               # Coding 題庫（靜態，預建）
│   ├── index.yaml              #   題目索引（ID、難度、主題分類）
│   └── problems/
│       ├── two-sum/
│       │   ├── problem.md
│       │   ├── skeleton.py
│       │   ├── solution.py
│       │   └── tests.py
│       └── ...
│
├── data/                       # 使用者資料（本地持久化）
│   ├── candidates/
│   │   └── {candidate_id}.yaml
│   ├── jobs/
│   │   └── {job_id}.yaml
│   ├── generated-problems/     # 非 Coding 題目（動態，AI 生成後持久化）
│   │   ├── system-design/
│   │   │   └── sd_{topic}_{id}.yaml
│   │   ├── behavioral/
│   │   │   └── bq_{topic}_{id}.yaml
│   │   └── technical-deep-dive/
│   │       └── dd_{topic}_{id}.yaml
│   ├── sessions/
│   │   └── {session_id}.yaml
│   └── raw/
│       ├── resumes/
│       └── jds/
│
├── docs/
│   ├── goals.md
│   ├── dominant-ops.md
│   └── SYSTEM_MAP.md
│
├── setup.sh                    # 環境設定腳本 (G9.1)
└── pyproject.toml
```

### Generated Problem Schema

```yaml
# data/generated-problems/system-design/sd_rate-limiter_001.yaml
---
id: "sd_rate-limiter_001"
type: "system_design"
topic: "rate limiting"
target_level: "L5"
relevant_tech_stack: ["distributed systems", "Redis", "API gateway"]
relevant_domains: ["backend", "infrastructure"]
generated_from_job_ref: "job_123"
self_review_passed: true
times_used: 1
last_used_session: "session_abc"
created_at: "2026-04-15"
---

## 題目

Design a distributed rate limiter that supports...

## 預期討論方向（面試官參考，不顯示給候選人）

- Functional requirements: ...
- Non-functional requirements: ...
- Key components: ...
- Deep dive options: ...

## 參考解答要點（評估報告用）

- ...
```
