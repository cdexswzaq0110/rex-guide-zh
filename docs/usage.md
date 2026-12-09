# Rex 使用說明

> 非官方整理（2026-12-09）。Rex 仍在公開測試，指令可能變動；安裝步驟請以官方頁面為準，本文只在官方頁面有明確寫出時才列出完整指令。

## 1. 安裝

### macOS / iOS

依[官方安裝頁](https://www.superlogical.com/rex/docs/installation)取得 macOS app 與 iOS app。macOS app 內建 server，裝好就能用；iOS app 是純 client，需要連到某台 server（見 §5）。

### Windows（server + CLI）

需求：Windows 10 1809 以上，x64（需 SSE4.2）或 ARM64。安裝後會有 `rex.exe`（server 與 CLI 同一個執行檔）與 `OpenConsole.exe`。目前尚未程式碼簽章。

- **WinGet**：先以系統管理員身分加入 Rex 的 WinGet 來源（指令見[官方 Windows 安裝頁](https://www.superlogical.com/rex/docs/windows/installation)），之後以 `--source rex` 安裝。套件 ID：`Superlogical.RexServer`（stable）、`Superlogical.RexServer.Preview`、`Superlogical.RexServer.Snapshot`。
- **MSI**：安裝到 `%ProgramFiles%\Rex Server` 並加入系統 PATH（需管理員）。靜默安裝：

```powershell
msiexec /i rex-windows-amd64.msi /qn
```

- **移除**：

```powershell
winget uninstall --id Superlogical.RexServer --source rex
```

> Windows 的圖形 client 目前是 alpha，需到官方 Discord 報名。沒有 client 也能用 CLI 操作 server，並從 Mac / iPhone 連進來。

### Linux / FreeBSD（server）

官方提供 `install.sh`，會把 Rex 套件庫加入 apt / dnf / zypper / pacman / apk 並安裝。只裝執行檔、不裝 service 的版本：

```bash
curl -fsSL https://pkgs.superlogical.com/rex/install.sh | sh -s -- --tarball
```

其他選項：`--channel stable|preview|snapshot`、`--dry-run`（先預覽會做什麼）。完整說明見[官方 Linux 安裝頁](https://www.superlogical.com/rex/docs/linux/installation)。Nix 使用者可以 `nix run https://pkgs.superlogical.com/rex/nix/stable.tar.gz -- --help` 試用。

## 2. 讓 server 開機自動啟動

```bash
rex server install          # Linux：啟用 rex.socket 與 linger；Windows：建立 Windows Service（需管理員）
rex server install --user   # Windows：改用登入時啟動（HKCU Run），不需管理員
rex server status
rex server logs --follow
rex server stop
```

Windows 的 service 名稱為 `RexServer-<SID>`，以你的帳號執行（不是 LocalSystem）。要傳 server 參數，放在 `--` 之後，例如 `rex server install -- --tailscale`。

## 3. 日常 CLI

```bash
rex ls                                  # 列出 session（沒有 server 會自動啟動）
rex new work                            # 建立名為 work 的 session
rex new build --cwd ~/src/app -- make   # 在指定目錄建立 session 並執行指令

rex send --submit 'make test'           # 對目前 block 輸入並按 Enter
rex send -s build -w 2 'ls'             # 對 session build 的第 2 個 window 輸入（不按 Enter）
rex send-key -b logs ctrl+c             # 對 label 為 logs 的 block 送 Ctrl+C

rex capture -b logs --trim > screen.txt # 擷取畫面與捲動紀錄（--format text|html|vt）

rex run --wait -- go test ./...         # 新開 block 執行，等它結束並回傳 exit code
rex run --split=below --ratio 30 -- tail -f app.log
rex split --wait -- make                # 分割目前 block 執行

rex wait c2a9f3                         # 等某個 block（ID 後綴）結束
rex wait --for 10m "$B" || echo timed out

rex kill build                          # 結束 session 與其中所有程式
```

- 目標可以用完整 ID、label、window 位置或 ID 後綴（≥ 4 字元）指定。
- 加 `--json` 取得穩定的機器可讀輸出；exit code `3` 表示目標找不到或不明確、`4` 表示連不到 server。
- 官方 CLI 沒有 tmux 式的 `attach` 指令；要「接回」session，在 macOS / iOS app 的 session 選單中選它即可。
- 其他實用指令：`rex cp`（與 server 互傳檔案，server 路徑以 `:` 開頭）、`rex forward open <port>`（把 server 上的 port 轉到 client 端開啟）、`rex open URL`（在 client 機器上開啟網址）。

完整清單：<https://www.superlogical.com/rex/docs/reference/cli>

## 4. 搭配 Claude Code / Codex

### 4.1 安裝 Rex skill

```bash
rex skill setup            # 自動偵測已安裝的 agent 並設定（可重複執行）
rex skill setup --agent claude --dry-run
rex skill status           # 檢查 skill 是否最新
rex skill remove
```

- **Claude Code**：skill 裝在 `~/.claude/skills/rex`，hook 寫入 `~/.claude/settings.json`。
- **Codex**：skill 裝在 `~/.agents/skills/rex`，hook 寫入 `~/.codex/hooks.json`；第一次要在 Codex 裡用 `/hooks` 核准。

裝好後，agent 知道自己在哪個 Rex session / block，也能自己用 `rex run --wait`、`rex capture` 開背景工作、讀 log。

### 4.2 建議工作流程：一個任務一個 session

```bash
rex new auth   --cwd ~/src/app-auth   -- claude
rex new search --cwd ~/src/app-search -- claude
rex new review --cwd ~/src/app        -- codex
```

- 搭配 git worktree，每個 agent 在自己的目錄工作，互不干擾。
- Agent 若支援 OSC 7501，Rex 會在 session 選單上標示誰在工作、誰在等你核准、誰已完成。
- Server 重開後，Claude Code 會透過 hook 自動接回原對話；其他 agent 依 resume rule 或回到 shell。

### 4.3 讓自己的腳本也顯示狀態

任何在 Rex 終端機裡執行的程式，都可以用 OSC 7501 回報狀態（`title` / `msg` 需 base64）：

```bash
status() { printf '\033]7501;state=%s\033\\' "$1"; }
status working
./long-job.sh && status done || status error
```

```powershell
$e = [char]27
Write-Host -NoNewline "$e]7501;state=working$e\"
```

## 5. 遠端與手機

### 5.1 用 SSH 連遠端 server

```bash
rex -S ssh://alice@build.example.com ls
rex hosts add build ssh://alice@build.example.com
rex -S build ls
```

Linux 的 personal server 在登出時會被關掉，需要 `loginctl enable-linger`（`rex server install` 會嘗試幫你設好）。

Windows 當遠端 server 時要先啟用 OpenSSH Server（以管理員執行）：

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Set-Service sshd -StartupType Automatic
Start-Service sshd
```

管理員帳號的公鑰放在 `C:\ProgramData\ssh\administrators_authorized_keys`。

### 5.2 用內建 Tailscale（手機最方便）

```bash
rex server tailscale on      # 或 rex server install -- --tailscale
rex server tailscale pair    # 顯示 QR code（只含 tailnet 位址）
```

- Tailnet 需開啟 MagicDNS 與 HTTPS 憑證；server 預設主機名為 `rex`，位址 `https://rex.<tailnet>.ts.net`。
- iPhone / iPad 在 Rex app 設定中開啟 **Use Built-in Tailscale**，加入同一個 tailnet 後掃描 QR code。
- Windows 上的 service 若要讓別台連入，需手動加防火牆規則：

```powershell
New-NetFirewallRule -DisplayName "Rex Server" -Direction Inbound -Program "C:\Program Files\Rex Server\rex.exe" -Action Allow
```

### 5.3 安全提醒

- Rex 目前以**網路身分**（SSH 帳號、Tailscale 身分、本機帳號）授權，沒有獨立的帳密。
- `--allow-anonymous` 搭配純 HTTP listener 會讓能連到該 port 的人取得完整權限，只在完全可信的網路使用。
- 保存的 session 快照中，指令是明文；別把 token 寫在指令列參數。

## 6. 設定檔

位置：macOS/Linux `~/.config/rex/init.lua`（或 `$XDG_CONFIG_HOME/rex/init.lua`），Windows `%AppData%\rex\init.lua`。

```lua
-- init.lua：只做宣告，不能在載入時呼叫 API
rex.bind("cmd+d", "pane.split", { direction = "right" })

rex.set("resume.trust.codex", false)             -- 不自動恢復 Codex
rex.set("resume.trust.claude.dir", "~/code")     -- 只信任這個目錄下的 Claude Code 會話
```

```bash
rex config check     # 驗證語法，錯誤時 exit 1
rex config reload    # 讓 server 重讀（只能在 server 所在機器執行，不會自動監看檔案）
```

事件處理寫成獨立腳本，用 `rex do` 執行：

```lua
-- notify.lua
rex.on("terminal.child_exited", function(ctx, ev)
  print(ctx.block_id, ev.payload.exit_code)
end)
```

```bash
rex do notify.lua --all --for 8h
```

## 7. 疑難排解

| 症狀 | 檢查 |
|---|---|
| exit code 4 | server 沒在跑或位址錯：`rex server status`、`rex server logs -n 200` |
| exit code 3 | 目標名稱不唯一或不存在：改用 `rex ls --json` 取得完整 ID |
| 遠端 Linux 登出後 session 消失 | 是否有 `loginctl enable-linger` |
| Windows 連不進來 | 防火牆規則、`sshd` 是否啟動、是否用到不支援的 listener（如 `tailnet-serve://`） |
| 設定沒生效 | `rex config check`，然後 `rex config reload` |
| Server 重開後程式沒恢復 | 檢查 resume 信任設定；`rex block call -b "$REX_BLOCK" program_resume_records` |
| 不想保留任何 session 狀態 | `rex server run --restore=false`；清除：`rex server stop --discard` |
