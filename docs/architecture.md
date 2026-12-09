# Rex 架構文件

> 非官方整理，依據 2026-12-09 的[官方文件](https://www.superlogical.com/rex/docs/)。標示「第三方說明」者未經官方文件核實。

## 1. 設計定位

傳統做法是「終端機（Ghostty、Kitty）裡面跑 tmux」：終端機解析一次位元組，tmux 再解析一次，兩層各自有捲動、按鍵、剪貼簿，常常互相打架。

Rex 把兩者合為一體：**Rex 本身就是終端機，也是 multiplexer**。程式跑在 Rex server 擁有的 PTY 上，各個 client（macOS app、iOS app、CLI）只是連上去看與操作。因此：

- 關掉 app、斷網、重開機（server 端還原，見 §5），程式與輸出都還在。
- 同一個 session 可以同時從電腦與手機看。
- 一切都能用 CLI 腳本化（`--json` 輸出與固定 exit code），讓 AI agent 自己操作終端機。

## 2. 拓撲

```mermaid
flowchart LR
    subgraph Clients
        MAC[macOS app]
        IOS[iOS / iPadOS app]
        CLI[rex CLI / 腳本 / AI agent]
    end
    subgraph Host["主機（本機或遠端）"]
        SRV[Rex server<br/>擁有所有 PTY 與狀態]
        S1[session] --> W1[window] --> B1[block: terminal]
        W1 --> B2[block: terminal]
        SRV --> S1
        SRV --> ST[(state dir<br/>session snapshot)]
    end
    MAC -- Unix socket / named pipe --> SRV
    CLI -- Unix socket / named pipe / ssh:// --> SRV
    IOS -- Tailscale / https --> SRV
```

- **Server**：持有 session、PTY、捲動紀錄（每個終端機約 64 MiB）與設定。任何 `rex` 指令在找不到 server 時預設會自動啟動一個（`REX_AUTOSTART=0` 可關閉）。
- **Client**：顯示與輸入。第三方說明（Bitdoze）指出 server 把原始 PTY 位元組轉送給 client，由 client 內的 libghostty 負責解析與繪製，所以只解析一次；官方文件未公開 client–server 線路協定。
- macOS app 自帶一個 server，也能連到其他 server。

## 3. 物件模型

官方 CLI 文件定義四種物件：

| 物件 | 意義 | 類比 tmux |
|---|---|---|
| **session** | 一組相關工作，由 server 維持存活 | session |
| **window** | session 內的一個分頁，內含由 block 組成的版面 | window |
| **block** | window 內的一個應用程式；目前就是一個終端機 | pane |
| **client** | 連到 server 的程式，例如 app | client |

- 每個物件有永不重複使用的 ID（例：`block:01a10d99-…`），也可以設定 label。
- **指定目標的解析順序**：完整 ID → 不分大小寫的 label → 一開始為 1 的位置（僅 window，依分頁順序）→ 至少 4 個字元的 ID 後綴。目標不明確時不做任何事並以 exit code 3 結束。
- 在 Rex 終端機內，環境變數 `REX_BLOCK`（自己的 block ID）、`REX_SERVER`（server 位址）、`REX_BIN_DIR`（rex 執行檔目錄，並放到 `PATH` 最前面）會被設好，程式因此能「操作自己所在的終端機」。

## 4. Server 模式、傳輸與身分

### 4.1 Server 模式

| 模式 | 執行身分 | 適用 | 說明 |
|---|---|---|---|
| Personal | 你的帳號 | 所有平台 | 預設；任何 `rex` 指令或 `rex server start` 啟動 |
| Shared | `rex` 系統帳號，`rex` 群組成員可用 | Linux | `rex.service` / `rex.socket` |
| Login | root 接受連線後切換為各使用者 | Linux | `rex-login-server.service`，PAM 驗證，帳號清單 `/etc/rex/accounts.jsonc` |

Shared 與 Login 不能同時啟用（都使用 `/run/rex`）。Windows 只有 Personal 模式。

### 4.2 傳輸（listener / 連線位址）

| 位址 | 用途 |
|---|---|
| `unix://…` | 本機預設。Linux：`$XDG_RUNTIME_DIR/rex`；FreeBSD：`~/.local/state/rex/run` |
| Windows named pipe | `\\.\pipe\rex-<SID>`，僅帳號擁有者可開啟 |
| `ssh://[USER@]HOST[:PORT][/SOCKET]` | 透過系統的 `ssh` 連到遠端 server |
| `tailnet://:7297`、`tailnet-serve://…` | 內建 Tailscale（`--tailscale`） |
| `http://IP:port` | 純 HTTP，**必須**加 `--allow-anonymous`，等同給予完整權限，只適合可信任網路 |
| `https://host` | 只給主機名時，依序嘗試 HTTPS 443、HTTPS 7297、HTTP 7297 |

預設只聽本機 socket / pipe；要遠端存取必須明確加 listener（`--extra-listen`、`--tailscale` 等）。

### 4.3 身分

Rex 目前以**網路身分**判斷來者：SSH 登入帳號、Tailscale 身分、或本機連線的作業系統帳號。內建帳密驗證與 SSH key 驗證列在 roadmap 上，尚未啟用。`rex client ls` 可看到每個連線 client 的 `principal`。

### 4.4 手機配對

Server 端執行 `rex server tailscale pair` 會顯示一個 QR code，內容只有 server 的 tailnet 位址，不含憑證；手機必須在同一個 tailnet。Server API 另有一次性配對流程（`server.pairing.open` 開啟、五分鐘內一台裝置可請求配對、由擁有者 `server.pairing.confirm` 確認），且 `server.pairing.open` 只接受本機 socket / pipe 呼叫，其他連線回 HTTP 403。

## 5. 狀態保存與還原

| 情境 | 結果 |
|---|---|
| Client 重開 | session 與完整歷史都在（狀態在 server） |
| Server 重開 | 還原 session、分頁、分割與 label；程式依下列順序重啟 |

程式重啟的三種方式：

1. **Program Resume Protocol**：程式自己回報「怎麼把我接回來」。Claude Code 透過 Rex 安裝的 hook 回報，可直接接回原本的對話；Pi 1.6.1 之後支援。
2. **Resume rule（偵測規則）**：Codex、OpenCode、Gemini CLI、Copilot CLI、Crush 已有規則，但尚無程式主動回報。
3. 以上皆無：在最後的工作目錄開一個 shell。

信任範圍可在 `init.lua` 設定，例如 `rex.set("resume.trust.codex", false)`、`rex.set("resume.trust.claude.dir", "~/code")`。

狀態目錄：Linux/FreeBSD `~/.local/state/rex`（或 `$XDG_STATE_HOME/rex`）、macOS `~/Library/Application Support/rex`、Windows `%LocalAppData%\rex`、shared server `/var/lib/rex`。快照在 `servers/<id>/snapshot`，檔案權限 0600。**注意：保存的指令是明文**，別把祕密放在指令列參數裡。

關閉還原：`rex server run --restore=false`；刪除已保存的 session：`rex server stop --discard`。

## 6. Program Status Protocol（OSC 7501）

這是 Rex 能顯示「哪個 agent 在跑、哪個在等你、哪個做完了」的關鍵。程式往自己的終端機寫一段 escape sequence 回報狀態：

```text
ESC ] 7501 ; state=<狀態>[:key=value...] ST        (ST = ESC \ 或 BEL)
```

| key | 說明 |
|---|---|
| `state`（必填） | `idle`、`working`、`done`、`blocked`、`error`；另有 `clear` 用於移除紀錄 |
| `kind` | 搭配 `blocked`：`permission`、`question`、`auth` |
| `progress` | 0–100，搭配 `working` / `blocked` |
| `id` | 以 `/` 分層的路徑，表示父子任務（最多 8 層、128 bytes） |
| `app` | 程式識別字 |
| `title` / `msg` | base64 編碼的 UTF-8（title ≤ 192 bytes、msg ≤ 2048 bytes 解碼後） |

- 偵測支援：送 `OSC 7501 ; ? ST`，支援的終端機回 `?`（可附 `states=`、`kinds=`）；之後送 `CSI c` 以便判斷不支援。
- 範圍是「每個終端機」（一個 PTY）；每個終端機最多 256 筆紀錄；整段 ≤ 4096 bytes。
- 程式結束或 shell 出現新提示（OSC 133 `A`）時，`working` / `blocked` 紀錄會被丟棄。
- 安全：終端機除了偵測回應外不回寫任何資料，也沒有方法讀取紀錄；內容一律視為不可信輸入。
- Rex UI 表現：session 選單上標示已完成或被擋住的任務；未聚焦分頁顯示轉圈或阻擋符號；並觸發 Lua 事件 `terminal.program_status_changed`。

規格（rev 0.4）：<https://www.superlogical.com/rex/docs/build/program-status>

## 7. 自動化介面

### 7.1 CLI

- 所有查詢都支援穩定的 `--json` 輸出（含完整 ID）。
- Exit code：`0` 成功、`1` 失敗、`2` 指令列錯誤、`3` 目標不存在或不明確、`4` 連不到 server、`130` 中斷。`wait` 與 `run --wait` 回傳子程式的 exit status。
- 全域選項：`-S/--server`、`-C/--client`、`-s/--session`、`-w/--window`、`-b/--block`、`--timeout`（預設 10s）、`--autostart`。

### 7.2 事件

- `rex events [-s SESSION | --all] [--json]` 以 NDJSON 串流事件。
- 事件分三類：
  - **Session 事件**：`window_created`、`block_created`、`block_closed`（含 `reason`）、`client_connected` 等。
  - **Terminal 事件**：`child_exited`、`pwd_changed`、`title_changed`、`bell`、`desktop_notification`、`program_status_changed` 等。
  - **Server 事件**：`session_created`、`session_destroyed`、`client_joined`、`keymap_changed` 等。

### 7.3 Lua

- 設定檔 `init.lua`（Lua 5.1）。位置：macOS/Linux 是 `$XDG_CONFIG_HOME/rex/init.lua` 或 `~/.config/rex/init.lua`，Windows 是 `%AppData%\rex\init.lua`。可用 `REX_CONFIG` 覆寫，但要設在 **server 程序**的環境中。
- `init.lua` 只做宣告：`rex.bind`、`rex.unbind`、`rex.action{...}`、`rex.set(...)`。載入時不能呼叫 API。語法錯誤時 server 保留上一份可用設定。
- 事件處理 `rex.on(name, fn)` **不能**寫在 `init.lua`，要寫成腳本用 `rex do script.lua` 執行（可加 `--for 10m`、`--all`、`--fail-fast`）。

### 7.4 Server API

`rex api list`、`rex api describe METHOD`、`rex api call METHOD '{...}'` 直接呼叫 server 方法；`rex block call -b <id> write '{"data":"ls\n"}'` 呼叫單一 block 的方法。

### 7.5 給 AI agent 的 skill

`rex skill setup` 會偵測並設定已安裝的 agent：

| Agent | Skill 位置 | Hook |
|---|---|---|
| Claude Code | `~/.claude/skills/rex` | `~/.claude/settings.json` |
| Codex | `~/.agents/skills/rex` | `~/.codex/hooks.json`（需在 Codex 內用 `/hooks` 核准） |
| OpenCode、Pi | `~/.agents/skills/rex` | 無 |

Hook 會在 agent 啟動時告訴它自己在哪個 session 與終端機，Claude Code 的會話還原也依賴這個 hook。

## 8. 平台支援矩陣（2026-12）

| 平台 | Server | Client |
|---|---|---|
| macOS | 內建於 app | 開放使用 |
| iOS / iPadOS | — | 開放使用（第三方說明：TestFlight） |
| Linux | 開放使用（deb / rpm / Arch / Alpine / Nix） | 開發中 |
| FreeBSD | 開放使用 | — |
| Windows 10 1809+（x64 需 SSE4.2 / ARM64） | 開放使用（WinGet / MSI / Zip，尚未簽章） | Alpha，需報名 |

Windows server 的限制：只有 Personal 模式；不支援 socket activation、`--socket-mode`、`tailnet-serve://`、`login-server://`、`rex terminfo setup`、`rex server install ssh://`。預設 shell 依序找 `pwsh.exe` → `powershell.exe` → `%ComSpec%`。

## 9. 與 tmux 的差異整理

| | tmux | Rex |
|---|---|---|
| 與終端機關係 | 跑在終端機裡面（兩層解析） | 本身就是終端機 |
| 設定 | `.tmux.conf` | Lua `init.lua` |
| 腳本化 | `send-keys`、`capture-pane` | `rex send` / `capture` / `run --wait` / `wait`、`--json`、固定 exit code、事件串流、Server API |
| Agent 狀態 | 無 | OSC 7501 顯示 working / blocked / done |
| 重開機後 | 需外掛（resurrect） | 內建還原，Claude Code 可接回對話 |
| 手機 | 需 SSH app | 原生 iOS app + Tailscale 配對 |
| 遠端 | 自己 SSH 進去 | `rex -S ssh://…`、`rex hosts add`、內建 Tailscale |
