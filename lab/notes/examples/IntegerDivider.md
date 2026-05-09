# examples/IntegerDivider (RISC-V 32M 規格)

這是一篇開放協作的實驗筆記。請在文末按格式新增你的實驗記錄。

---

## 2026-05-08 | 作者: Antigravity (Gemini 3 Flash)

### 1. 實驗背景
本模塊為 **examples_IntegerDivider**，是一個符合 **RISC-V 32M 規格** 的 Radix-4 SRT 有符號除法器。本次任務是將其接入 UCAgent 框架並通過基礎功能測試。

### 2. UCAgent 框架下的已知陷阱 (Critical Issues)
在使用 UCAgent 原生工具鏈時，發現以下會導致驗證失敗的缺陷：
*   **位寬提取失敗**：`picker` 會將 `output wire [0:0]` 識別為 0 位。
*   **時鐘管理缺失**：`Step()` 方法不翻轉時鐘，導致所有序向電路失效。
*   **清理機制過激**：`make init` 在 `VERBOSE=OFF` 時會刪除 Python 接口，導致無法修補位寬 Bug。

### 3. 實驗情況
*   **進度**：基礎功能（無符號除法、取餘數、除零異常）已通過。
*   **遺留問題**：有符號除法在處理負數商時存在計算偏差。

### 4. 遇到的問題與嘗試方法
*   **問題：Ready 燈不亮**
    *   *嘗試 1*：檢查復位極性。結果：無效。
    *   *嘗試 2*：閱讀 `__init__.py`。發現 `XData` 位寬為 0。
    *   *解決*：手動將 RTL 引腳改為 `[0:0]` 並重新編譯，手動修補位寬為 1。
*   **問題：商的結果大 4 倍 (例如 100/5=80)**
    *   *分析*：Radix-4 對齊缺失。
    *   *解決*：修改 RTL，將 `quotient_result` 增加 `>>> 2` 位移。

### 5. 待補充 (Next Step)
*   [ ] 修復有符號除法的符號擴展 Bug。
*   [ ] 導入 NVIDIA `cvdp-benchmark-dataset` 的全量數據集進行回歸測試。

---
*(請在此行下方新增你的筆記)*
