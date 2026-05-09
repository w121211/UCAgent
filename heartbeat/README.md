# Heartbeat

單一 repo 的自主 agent 模式。兩個 spec、一組共享 state files：

| Spec | 何時用 | 觸發 |
|---|---|---|
| `HEARTBEAT.md` | User 不在 — autonomous loop | `/loop` 或 cron |
| `PM.md` | User 在 session 裡 — sync mode（plan + execute 同個對話） | user 直接貼「讀 heartbeat/PM.md」 |

兩個 spec 都讀同一個 `project.md` + `log/`。

跟 `hello-pm/pm/` 的差別：`pm/` 是跨 repo + GitHub Issues 的中央 PM；heartbeat 是**單個 repo 內**的自主 worker，純 file-based，沒有 issue tracker。

## 用法

把整個資料夾複製到目標 repo，並把 `project.template.md` 改名為 `project.md`：

```sh
cp -r heartbeat/ <target-repo>/heartbeat/
mv <target-repo>/heartbeat/project.template.md <target-repo>/heartbeat/project.md
```

然後填 `<target-repo>/heartbeat/project.md` — 把所有 `<TBD>` 換成項目內容。

`HEARTBEAT.md` 跟 `PM.md`（兩份 spec）不要改，所有項目共用同一份。

## 文件結構

Template 資料夾（這裡）：

```
heartbeat/
├── HEARTBEAT.md          ← autonomous loop spec（通用，不改）
├── PM.md                 ← sync mode spec（通用，不改）
├── project.template.md   ← 待填模板，複製後改名為 project.md
└── log/                  ← 空資料夾占位
```

複製到目標 repo 之後：

```
heartbeat/
├── HEARTBEAT.md          ← 一字不變
├── PM.md                 ← 一字不變
├── project.md            ← 從 project.template.md 改名後填內容
└── log/                  ← 每次工作寫一個 entry，append-only
```

## project.md 內容

統一骨架（所有項目都有）：

- `Goal` — 這個 worker 為什麼存在
- `Scope` — 在 / 不在 scope 的事
- `Terminology` — 這個項目的 `Task` / `Checkpoints` / `Risk Gates` 定義
- `Phases` — 大階段
- `Backlog` — 想做但沒排期

最多再加**一節** project-specific 內容（範例：hello-video 的 `Channels`）。沒有就不加。

## 啟動

**Sync mode**（你在場 — 跟 agent 一起 plan + 推進）：

```
讀 heartbeat/PM.md 並執行
```

**Autonomous mode**（你不在 — agent 自己跑 loop）：

```
讀 heartbeat/HEARTBEAT.md 並執行
```

或掛 `/loop`：

```
/loop 1h 讀 heartbeat/HEARTBEAT.md 並執行
```
