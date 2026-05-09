# UCAgent 實戰避坑與環境配置指南 (Setup Guide)

本指南總結了在 `IntegerDivider` 等複雜序向電路驗證中發現的關鍵問題與解決方案。

## 1. 關鍵環境陷阱 (Critical Traps)

### A. 1位信號位寬 Bug (The Width-0 Bug)
*   **問題**：`picker` 在解析 `output wire signal` (未指定位寬) 時，常將其識別為 0 位。導致 Python 讀值始終為 0。
*   **避坑方案**：在 RTL 源碼中，將所有 1 位端口明確定義為 `[0:0]`。
    *   *Correct*: `output wire [0:0] io_ready`
    *   *Incorrect*: `output wire io_ready`

### B. 時鐘靜止陷阱 (Frozen Clock)
*   **問題**：`dut.Step(1)` 僅推進仿真時間，不會自動翻轉 `clk` 引腳。
*   **解決方案**：在 Python API 中實施手動時鐘驅動。
    ```python
    def step_clock(self):
        self.dut.clk.value = 1
        self.dut.Step(1)
        self.dut.clk.value = 0
        self.dut.Step(1)
    ```

### C. Makefile 自動清理
*   **問題**：默認的 `make init` 會在編譯後刪除 `python/` 等目錄。
*   **解決方案**：必須使用 `make init_XXX VERBOSE=ON` 進行構建以保留接口文件。

## 2. CVDP Benchmark (NVIDIA) 測試集配置
*   **路徑**：`benchmarks/cvdp_benchmark/`
*   **特點**：包含真實的硬體握手時序要求。
*   **驗證要點**：
    1.  確保 `io_flush` 引腳已明確清零。
    2.  復位信號必須維持至少 10 個有效時鐘週期。
    3.  對於 Radix-4 算法，檢查輸出的商是否需要右移 2 位 (`>>> 2`) 進行對齊。

## 3. 混合驗證工作流
當 UCAgent 框架報錯不明確時，請切換至 **直接驗證模式**：
1.  在 `IntegerDivider_RTL` 下編寫 `tb.sv`。
2.  使用 `iverilog -g2012 tb.sv IntegerDivider.v` 進行快速原型驗證。
3.  確認 RTL 正確後，再回頭修補 Python 封裝。
