# Dominant Operations — Mock Interview for Software Engineers

> 基於 [goals.md](goals.md) 分析系統壓力分布，識別主導操作、反模式與理論限制。

---

## Operations Inventory

| # | Operation | 觸發者 | 頻率 | 關聯 Goal |
|---|-----------|--------|------|-----------|
| O1 | Candidate profile 生成（原始資料 → YAML） | 使用者 | 極低（一次性） | G6.1 |
| O2 | Job profile 生成（JD → YAML） | 使用者 | 低（每個目標職缺一次） | G6.2 |
| O3 | 面試 round 組合決定 | 系統 | 低（每場面試一次） | G1 |
| O4 | 題目抽取 + 生成（從題庫/動態生成） | 系統 | 中（每場面試 × 每個 round） | G4.1, G4.2 |
| O5 | 題目自審（AI review pass） | 系統 | 中（每次生成後一次） | G4.2 |
| O6 | Interview plan 生成 | 系統 | 中（每個 round 一次） | G2.4 |
| O7 | **面試對話（interviewer ↔ candidate 多輪）** | 雙方 | **極高** | G2, G3.3 |
| O8 | Plan check（內部進度檢查） | 系統 | 高（每 3-5 輪） | G2.4 |
| O9 | 時間注入 | Orchestrator | 高（每輪或定期） | G7.2 |
| O10 | Code run（部分 test cases） | 使用者 | 中-高（coding round 反覆） | G3.2 |
| O11 | Code submit（全部 test cases） | 使用者 | 低（coding round 結束時） | G3.2 |
| O12 | 對話記錄序列化（即時寫入 transcript） | 系統 | 高（每輪對話後） | G6.3 |
| O13 | **Per-round evaluator 評估** | 系統 | 中（每個 round 結束） | G5.1-5.3 |
| O14 | **綜合評估（彙整所有 round）** | 系統 | 低（面試結束時一次） | G5.2 |
| O15 | 中間評估傳遞（round 間 context bridge） | Orchestrator | 低-中（round 切換時） | C2 |
| O16 | Session YAML 持久化 | 系統 | 低（面試結束時） | G6.3 |

---

## Top 3 Dominant Operations

### DOM-1：面試對話（O7）— 系統的心臟

| 維度 | 分析 |
|------|------|
| **頻率** | 極高。一場面試 4 個 round，估計 100+ 輪對話 |
| **成本** | 最高，但可透過 cache control 緩解（見下方） |
| **失敗衝擊** | 致命。面試官人格滑回 helpful assistant = 整場面試報廢 |

**成本緩解策略：**

1. **Prompt caching**：System prompt + interviewer skill + interview plan 在整個 round 內是靜態的，可打 `cache_control` breakpoint。每輪對話只有新增的 user/assistant turn 是 uncached tokens，成本從線性成長降為增量成本 + cache 讀取費用。

2. **Compaction**：當單一 round 的 context 接近上限時，透過 Claude Agent SDK 的 compaction 機制壓縮較早的對話。但 compaction 前須將關鍵資訊提取到 memory（如：已給過的 hint、候選人提過的關鍵思路、plan check 的 signal 狀態），避免壓縮後資訊遺失。

3. **每 round 獨立 conversation**（C2）：round 之間不累積 context，從根本上限制單次 conversation 的長度。

**所有架構決策都應該優先保護這個操作的品質。**

### DOM-2：Per-Round Evaluator 評估（O13 + O14）— 系統的產出

| 維度 | 分析 |
|------|------|
| **頻率** | 中。4 次 round 評估 + 1 次綜合評估 = 每場面試 5 次 |
| **成本** | 高。每次輸入該 round 的完整 transcript + rubric |
| **失敗衝擊** | 高。評估是使用者唯一帶走的產物 |

**分層設計降低風險：**
- Round 評估：每次只處理單一 round 的 transcript，context 可控
- 綜合評估：輸入是 4 份結構化 round 評估（JSON），不需要重讀原始 transcript
- 兩層分離讓每次 AI call 的任務更聚焦，降低品質 variance

### DOM-3：Interview Plan Check（O8）— 系統的節拍器

| 維度 | 分析 |
|------|------|
| **頻率** | 高。每 3-5 輪觸發，一個 round 約 check 6-10 次 |
| **成本** | 可控。以 tool call 實作，只傳 plan status + 近期對話摘要，不傳完整 transcript |
| **失敗衝擊** | 中-高。Plan check 壞了 = 面試官失去結構感 → 跑題、超時、漏掉 must_cover 維度 |

**DOM-3 是 DOM-1 品質的守護機制。** 設計要輕量但可靠。

---

## Anti-Patterns

| ID | Anti-Pattern | 觸發條件 | 後果 | 緩解 |
|----|-------------|---------|------|------|
| AP-1 | Context 膨脹致品質劣化 | 對話超過 30+ 輪，即使有 caching 也影響模型注意力分配 | 面試官人格滑掉、plan 被稀釋 | Compaction + memory 機制提取關鍵資訊；prompt caching 確保 system prompt 始終在 cache 中被優先處理 |
| AP-2 | Compaction 資訊遺失 | Compaction 壓縮時丟失關鍵脈絡（hint 記錄、候選人棄用的思路、已收集的 signal） | 面試官重複追問、矛盾引導、評估遺漏 hint 標記 | Compaction 前強制將結構化資訊寫入 memory（hint log、signal status、關鍵決策點） |
| AP-3 | Evaluator 看到面試官內部推理 | Transcript 裡混入 plan check 結果或 hint 策略思考 | Evaluator 被面試官的判斷 bias，失去獨立性 | Transcript 序列化時過濾內部 tool call 結果，只保留使用者可見的對話 |
| AP-4 | System design 題目 scope 失控 | AI 生成的 SD 題目太大（「設計 YouTube」給 L3）或太小 | 面試無法展開或太快結束，signal 收集不足 | 自審機制（G4.2）重點檢查 scope 與 level 的匹配性 |
| AP-5 | Plan check 空轉 | Agent 機械式輸出「一切正常」而非真正評估進度 | 等於沒有 plan check，時間管理和 signal 追蹤失效 | Plan check tool 要求回傳結構化 JSON（每個 signal 的狀態 + 剩餘時間 + 下一步行動），不接受純文字「OK」 |
| AP-6 | 評估分數錨定效應 | Evaluator 給完第一個維度分數後，後續維度被錨定 | 所有維度趨向同一分數，失去區分度 | Rubric 中每個維度提供獨立的 anchor examples（1/3/5 分各長什麼樣） |

---

## Theory Limits

| ID | Limit | 來源 | 緩解策略 |
|----|-------|------|---------|
| TL-1 | LLM 天生傾向 helpful | RLHF 訓練讓模型傾向合作而非施壓 | System prompt + plan check 持續強化面試官角色。這是持續的對抗，不是一次解決。Prompt caching 確保角色指令始終在高優先位置 |
| TL-2 | Context window 有限 | 即使有 200k context，長 round 仍可能接近上限 | 每 round 獨立 conversation (C2) + compaction + memory 機制。三層防護 |
| TL-3 | 評分的固有 variance | LLM 對同一 transcript 的評分天然有 ±1 浮動 | Rubric anchor examples 可收斂但無法消除。NFR2 接受 ±1 為合理範圍 |
| TL-4 | 面試體驗受限於文字 | 真實面試有語氣、表情、停頓等 non-verbal signals | MVP 接受此限制 (NG1)。靠 prompt 設計處理「候選人沉默太久」等情境 |
| TL-5 | 動態題目品質不可完全保證 | AI 生成的 SD / behavioral / deep dive 題目可能有瑕疵 | 自審機制 (G4.2) 降低風險。Coding 用題庫制完全迴避 |

---

## 壓力分布總結

```
                    高失敗衝擊
                        │
         DOM-1          │
       面試對話 ─────────┤
       (頻率極高)        │          DOM-2
                        │        Evaluator ──────
         DOM-3          │        (頻率中)
       Plan Check ──────┤
       (頻率高)          │
                        │
                    低失敗衝擊
    ────────────────────┼────────────────────
        低成本                      高成本
```

**架構決策優先級：**

1. **保護 DOM-1（面試對話品質）**
   - Prompt caching 固定 system prompt + skill
   - Compaction + memory 處理長對話
   - 每 round 獨立 conversation 限制 context 長度

2. **確保 DOM-2（評估品質）**
   - Per-round 獨立評估 + 綜合評估兩層
   - Transcript 序列化時過濾內部資訊
   - Rubric anchor examples 降低 variance

3. **DOM-3（plan check）為 DOM-1 服務**
   - 輕量 tool call 實作
   - 結構化回傳，不允許空轉
   - 是面試品質的守護機制而非獨立目標
