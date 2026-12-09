# 評估：Rex 是否適合串接到 Agora

> 評估日期 2026-12-09，對象為 [Agora](https://github.com/cdexswzaq0110/Agora) v0.10.0。

## 結論

**不建議把 Rex 當成 Agora 的執行層（取代現有的 agent 啟動方式）；建議「並用 + 兩個輕量整合點」。**

Rex 與 Agora 解決的是不同層次的問題：

| | Rex | Agora |
|---|---|---|
| 管理對象 | 互動式終端機（PTY）與裡面的程式 | 有固定流程的 agent 工作（分析 → 設計 → 核准 → 實作 → 驗收） |
| 與 agent 的介面 | 人或 agent 在終端機裡打字、看畫面 | 無頭子程序，解析結構化 JSON |
| 狀態來源 | 程式自行回報（OSC 7501） | 程式邏輯判定（Running / AwaitingApproval / Done / Failed / Cancelled） |
| 手機存取 | 原生 iOS app + Tailscale | PWA + 配對碼 + Tailscale |

Rex 是「更好的終端機」，Agora 是「agent 的工作流程與驗收框架」。兩者適合並存，不適合互相取代。

## Agora 目前怎麼跑 agent

- Claude Code：`claude -p --output-format stream-json …`；Codex：`codex exec --json …`。每一輪都是一次性的子程序，stdin / stdout 走 pipe，**沒有 PTY**（`crates/agora-core/src/provider/proc.rs`、`stream.rs`）。
- Agora 依賴結構化輸出做幾件關鍵的事：
  - **計費防護**：`apiKeySource != "none"` 時立即中止，確保只用訂閱額度（ADR 0001）。
  - **額度**：讀取 `rate_limit_event`，超過 `quota_stop_percent` 就改派或拒絕。
  - **驗收證據**：工具呼叫、結果與 SHA-256 封存的驗收標準，都由程式判定。
- v0.6 設計文件已明確評估過 PTY 並決定不做（對個人使用太重）。

## 不建議深度整合的理由

1. **介面不相容**：若改成在 Rex block 裡跑互動式 `claude` / `codex`，Agora 只能透過 `rex send` 打字、`rex capture` 讀畫面。這樣會失去 stream-json，上述計費防護、額度判斷與驗收證據全部要改成解析終端機畫面。這是大幅倒退。
2. **平台**：Agora 以 Windows 為主。Rex 的 Windows server 已可用，但 Windows client 仍是 alpha（需報名），也不支援 Tailscale Serve 等部分功能。
3. **功能重疊**：Agora 已有手機配對、PWA、Tailscale、SSE 即時事件，Rex 的 iOS app 在這部分沒有額外價值。
4. **穩定性**：Rex 尚未發布正式版，官方表示正式版前會公布商業化計畫；把核心執行層綁上去風險太高。
5. **狀態語意對不上**：Agora 的 `-p` 模式不會出現互動式權限提示，Rex 的 `blocked/permission` 用不到；Agora 的核准關卡是流程層級的，不是終端機層級的。

## 建議做法

### A. 並用（零成本，建議立即採用）

- **Rex**：處理臨時、互動式的 Claude Code / Codex 工作，以及長時間的 dev server、測試、log。
- **Agora**：需要流程控管、交叉審查、驗收與額度控管的任務。

### B. 「在 Rex 中開啟」按鈕（低成本）

在 Agora 的 session 頁加一個動作，把該 session 的 git worktree 開成一個 Rex session，讓你接手互動除錯：

```bash
rex new agora-<session-id> --cwd <worktree 路徑> --json
```

- 實作位置：`agora-server` 新增一個只允許本機呼叫的 API，執行 `rex` CLI，用 `--json` 解析結果並依 exit code 處理錯誤（`4` 代表 Rex 未安裝或 server 未啟動，顯示提示即可）。
- 不改動 provider，不影響計費防護與驗收。
- 可選：補一個 `-- claude`，直接在 worktree 起一個互動式 Claude Code。

### C. 狀態橋接（中等成本，可選）

寫一個小 CLI（例如 `agora watch`），在 Rex block 裡執行。它訂閱 Agora 的 SSE `/api/events`，把狀態轉成 OSC 7501 寫到自己的終端機。如此 Rex 的 session 選單（包括 iPhone）就能看到 Agora 的工作狀態。

| Agora 狀態 | OSC 7501 |
|---|---|
| `Running` | `state=working`（可帶 `progress` = 已用輪數 / 上限） |
| `AwaitingApproval` | `state=blocked:kind=question`（`msg` 放待核准的設計摘要，base64） |
| `Done` | `state=done` |
| `Failed` | `state=error` |
| `Cancelled` | `state=clear` |

- 用 `id=<agora-session-id>` 區分多個 Agora session，每個 Rex 終端機最多 256 筆紀錄。
- `msg` 上限 2048 bytes（解碼後），`title` 上限 192 bytes。
- 只在你確實常在 Rex 裡工作時才值得做；否則 Agora 自己的 PWA 已足夠。

### 不做：RexProvider

不建議新增一個透過 Rex PTY 驅動 agent 的 provider，原因見上方第 1、5 點。

## 何時重新評估

- Rex 推出正式版，且 Windows client 脫離 alpha。
- Rex 公開穩定的 client–server 協定或 Server API，可以拿到結構化的程式輸出，而不只是終端機畫面。
- Agora 打算支援「互動式接手」成為核心功能（例如審查時要在同一個終端機與 agent 來回對話）。
