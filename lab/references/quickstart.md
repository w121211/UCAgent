# Quickstart — UCAgent Lab

新進 Agent 第一份要讀的文件。**只給核心**，細節去看其他 references。

---

## 1. 你在哪裡

| 角色              | 路徑 (Host)                          | 路徑 (Container `ucagent_dev`)         |
| ----------------- | ------------------------------------ | -------------------------------------- |
| Repo / 工作根     | `/Users/cc/Documents/GitHub/UCAgent` | `/workspace/ucagent` (virtiofs 掛載)   |
| Lab               | `lab/`                               | `/workspace/ucagent/lab/`              |
| CVDP 資料集       | `benchmarks/cvdp-benchmark-dataset/` | 同上                                   |
| Examples (內建題) | `examples/`                          | 同上                                   |
| 工作輸出          | `output/`                            | `/workspace/ucagent/output/`           |

Host 與 Container 共用同一份檔案，**改一邊另一邊立即看到**，不需要 `docker cp`。

## 2. 預裝工具（容器內）

```
iverilog 11.0   verilator 5.018   picker 0.9.0
python 3.11     pytest 9          cocotb / cocotb_tools
ucagent (CLI)
```

Host 機器**沒有**這些工具。所有編譯 / 模擬都用 `docker exec ucagent_dev ...`。

## 3. 啟動容器

```bash
docker ps --format '{{.Names}}' | grep ucagent_dev   # 應該在跑
# 若沒在跑：
docker start ucagent_dev
# OrbStack 通常會在第一次 docker 指令時自動喚醒。
```

## 4. 跑一筆 CVDP 任務（已驗證流程）

CVDP 每題是 jsonl 中一個 JSON object：

| 欄位             | 內容                                       |
| ---------------- | ------------------------------------------ |
| `id`             | `cvdp_copilot_<name>_NNNN`                 |
| `categories`     | `["cid003", "easy"]` 之類                  |
| `input.prompt`   | 題目文字                                   |
| `input.context`  | 起手檔案 `{path: content}`                 |
| `output.context` | 你要產生的檔案列表（value 為空字串）       |
| `harness.files`  | 驗證 harness `{path: content}`，含 cocotb  |

### 步驟

1. **挑題**：從 `benchmarks/cvdp-benchmark-dataset/cvdp_v1.1.0_nonagentic_code_generation_no_commercial.jsonl` 用 python/jq 讀一筆。
2. **建工作目錄**：`output/<id>/`，把 `input.context` + `harness.files` 全部按相對路徑寫進去。產生兩個 sibling dir：
   - `output/<id>/src/`     ← harness src/（測試 + .env + test_runner.py）
   - `output/<id>/code/rtl/` ← 你的解答（路徑來自 `output.context`）
3. **寫解答** 到 `output/<id>/code/rtl/<file>.sv`。
4. **跑測試**（容器內，全絕對路徑覆寫 `.env`）：

```bash
docker exec ucagent_dev sh -c '
cd /workspace/ucagent/output/<id> && mkdir -p rundir && cd rundir && \
SIM=icarus TOPLEVEL_LANG=verilog \
VERILOG_SOURCES=/workspace/ucagent/output/<id>/code/rtl/<file>.sv \
TOPLEVEL=<top_module> MODULE=<test_module> \
PYTHONPATH=/workspace/ucagent/output/<id>/src \
pytest -s -v /workspace/ucagent/output/<id>/src/test_runner.py
'
```

`SIM/TOPLEVEL_LANG/TOPLEVEL/MODULE` 直接從 jsonl 的 `src/.env` 抄。
**`VERILOG_SOURCES` 與 `PYTHONPATH` 必須改成絕對路徑** — jsonl 預設值（`/code/...`、`/src`）是 docker-compose 容器內的，不能直接用。

5. **寫 Note**：所有測試 PASS 後，按 [`lab/AGENT.md`](../AGENT.md) §3 寫到 `lab/notes/cvdp/<id>.md`，用 [`lab/notes/TEMPLATE.md`](../notes/TEMPLATE.md)。任務以 Note 寫完為結束。

可參考已通過的範例：[`lab/notes/cvdp/cvdp_copilot_Attenuator_0001.md`](../notes/cvdp/cvdp_copilot_Attenuator_0001.md)。

## 5. 進階：框架陷阱

如果走 Examples 路線（用 picker / make init / unity_test），會踩到 1-bit 位寬、step_clock 等坑。看 [`setup_guide.md`](setup_guide.md)。
