# UCAgent Lab — Autonomous Agent Protocol

本 Lab 給「自主嘗試挑戰」的 Agent 使用。
**一次挑一題、獨立完成、留下紀錄、結束休息**。
不需要 Scheduler / Heartbeat — 每題彼此獨立。

---

## 1. 任務來源 (Sources)

只有兩個合法來源，紀錄與 Notes 必須分開存放：

| 類型     | 路徑                                        | 識別            | 用途                |
| -------- | ------------------------------------------- | --------------- | ------------------- |
| CVDP     | `benchmarks/cvdp-benchmark-dataset/*.jsonl` | jsonl 中的 `id` | 主目標：NVIDIA 挑戰 |
| Examples | `examples/<Name>/`                          | 目錄名          | 暖機 / 框架熟悉     |

對應 Notes 路徑：
- CVDP → `lab/notes/cvdp/<cvdp_id>.md`
- Examples → `lab/notes/examples/<Name>.md`

---

## 2. 標準作業程序 (SOP)

### 階段 0：選題與歷史檢索
1. **第一次來的 Agent 先讀 `lab/references/quickstart.md`**（環境、容器、CVDP 跑法）。
2. 從 CVDP jsonl 隨機挑一筆，或由人類指定 `id`；Examples 則指定目錄名。
3. **先讀對應的 Notes 檔**（若已存在），閱讀全部歷史 Attempt 以避免重複踩坑。
4. 進階：閱讀 `lab/references/setup_guide.md`（僅 Examples 路線的框架陷阱）。

### 階段 1：環境初始化
1. `docker exec ucagent_dev make init_[DUT] VERBOSE=ON`
2. 套用 setup_guide 中的避坑修補（1-bit 端口、`step_clock`、`XData` 位寬）。

### 階段 2：實作與驗證
1. 靜態分析 RTL，必要時直接修源碼。
2. 在 `unity_test/tests/[DUT]_api.py` 封裝手動時鐘驅動。
3. 跑 `pytest`；若框架報錯不明確，切換 `iverilog` 直連模式排錯。

### 階段 3：紀錄（強制 / Recording）
**沒有 Note 就等於沒做。** 每一次嘗試結束都必須寫紀錄。

- 模板：`lab/notes/TEMPLATE.md`
- 路徑規則：見上表 §1
- 重複嘗試：**追加** 新的 `## Attempt <date>` 區段到原檔末尾，**不可覆寫** 先前記錄
- 一份 Attempt 至少要寫到「動作 / 結果 / 坑與解法 / 下一步」四欄

撰寫紀錄是任務結束的標誌，未寫不算完成。

---

## 3. 參考資料

- `lab/references/quickstart.md` — **第一份要讀**：容器、檔案位置、預裝工具、CVDP 最小執行流程
- `lab/references/setup_guide.md` — UCAgent 框架避坑指南（1-bit 位寬、時鐘靜止、make init 清理）— 僅 Examples 路線需要

---

## 4. 一句話啟動

對 Agent 下達：
> 「使用 Antigravity 自動模式驗證 `cvdp/<id>`」 或
> 「使用 Antigravity 自動模式驗證 `examples/<Name>`」

Agent 應自動執行 §2 全流程，並以撰寫對應 Notes 為任務結束標誌。
