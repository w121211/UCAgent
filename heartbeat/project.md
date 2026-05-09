# UCAgent

## Goal

Agent 自主對 NVIDIA 的 CVDP Benchmark 測試集做 debug。

<TBD：補完整版 — 測試集涵蓋範圍、debug 成功定義、與 ucagent 主程式的關係>

## Scope

| In scope | Out of scope（無 user 明確批准） |
|---|---|
| <TBD> | <TBD> |

## Terminology

### Task

<TBD：一個 task = ?（例：「一個 testbench failure 找出 root cause」「一個 design 跑過 coverage 門檻」）>

### Checkpoints

工作不能自主跨越的位置：

- <TBD>

### Risk Gates

未經 user 明確批准不執行的動作：

- `git push`、force push、`--no-verify`
- <TBD：例 大規模重跑、消耗外部 LLM quota>

## Phases

1. **<TBD>** — <描述>

當前 phase 與最近 milestone 寫在最新的 `heartbeat/log/` entry。

## Backlog

（暫無）
