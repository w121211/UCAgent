# cvdp_copilot_Attenuator_0001

- 來源: CVDP
- ID/Path: `cvdp_copilot_Attenuator_0001`
- 模塊: `Attenuator` — 5-bit 串列控制字驅動的數位衰減器
- 規格: 從 `cvdp_v1.1.0_nonagentic_code_generation_no_commercial.jsonl` 補完；輸入為 partial SystemVerilog（含 reset block 已寫好），需實作 IDLE/LOAD/SHIFT/LATCH FSM，SHIFT 階段 MSB 先送出，5 bit 完成後 ATTN_LE 拉一個 pulse。

---

## Attempt 2026-05-09 | Claude Opus 4.7

### 背景
首次嘗試。也是 Lab 重構後第一筆 CVDP 紀錄、用來驗證整條鏈路（jsonl → workspace → cocotb/iverilog → pytest）是否在 `ucagent_dev` 容器內可行。

### 動作
1. 從 jsonl 解出 `harness.files`，把 `src/.env`、`src/test_attenuator.py`、`src/test_runner.py` 寫到 `output/cvdp_attn_0001/src/`。
2. 在 `output/cvdp_attn_0001/code/rtl/Attenuator.sv` 寫完整實作：
   - `clk_div2` 用 posedge clk 簡單 toggle（雖然 FSM 沒有實際以它為主時鐘，但測試用 `RisingEdge(dut.clk_div2)` 做同步閘）。
   - FSM 跑在 posedge clk。SHIFT 用 `shift_phase` bit 拆成兩個 clk：phase 0 推資料 + ATTN_CLK=0、phase 1 ATTN_CLK=1（產生 rising edge）。
   - LATCH 拉 ATTN_LE=1 一個 cycle 後回 IDLE。
3. 在容器內以絕對路徑覆寫 `.env` 變數跑 `pytest`：
   ```
   docker exec ucagent_dev sh -c 'cd .../rundir && SIM=icarus ... pytest .../test_runner.py'
   ```

### 結果
- 狀態: **pass**
- 通過項目: `test_reset_behavior`, `test_scenario_detailed`, `test_random_data`（3/3）
- 失敗項目: 無

### 坑與解法
- 問題：cocotb 測試在 SHIFT 期間呼叫 5 次 `RisingEdge(dut.ATTN_CLK)`，所以每一 bit 之間 ATTN_CLK 必須真的有「0→1 邊緣」，不能整段 SHIFT 維持 high。
  - 解法：每 bit 拆成兩個 clk cycle（low 拉資料 → high 觸發邊緣）。
- 問題：jsonl harness 內的 `.env` 路徑 (`/code/rtl/...`、`/src`) 是 docker-compose 容器內路徑，不能直接拿來在 `ucagent_dev` 用。
  - 解法：在 `docker exec` 時用環境變數覆寫成 `/workspace/ucagent/output/<id>/...` 絕對路徑。
- 問題：`output.context` 標的檔路徑是 `rtl/Attenuator.sv`，沒有指明 root；harness 預設用 `/code/rtl/...`。
  - 解法：在 workspace 下建 `code/rtl/` 與 `src/` 兩個 sibling dir，符合 harness 預期。

### 待補 (Next Step)
- [ ] 若要批量跑 CVDP，把這套手動腳本封裝為一個 `scripts/run_cvdp.py <jsonl> <id>`，自動展開 harness + 等 Agent 寫解 + 跑 pytest + 收結果。
- [ ] 嘗試一題 `cid003 medium`，驗證更大規模的 design 是否也能用同樣流程。

---
*(請在此行下方追加下一次 Attempt，禁止覆寫先前記錄)*
