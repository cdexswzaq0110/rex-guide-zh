# Rex 非官方中文指南

> **非官方文件。** 本 repo 是個人整理的學習筆記，與 Superlogical 無任何關係，也未經其審閱。
> Rex 仍在公開測試階段，指令與行為可能隨版本改變，**一切以[官方文件](https://www.superlogical.com/rex/docs/)為準**。
> 內容整理日期：2026-12-09。

Rex 是 Mitchell Hashimoto（Ghostty 作者）在 Superlogical 開發的 **terminal multiplexer**。和 tmux 一樣，它把「執行中的程式」和「看著它的視窗」分開：程式跑在 Rex server 上，關掉視窗、斷線、換到手機，程式都不會停。和 tmux 不同的是，Rex 本身就是終端機，並且為「同時管理多個 AI coding agent」設計（agent 狀態指示、Claude Code 會話還原、給 agent 用的 CLI skill）。

## 文件

| 文件 | 內容 |
|---|---|
| [架構文件](docs/architecture.md) | Server / client 拓撲、session-window-block-client 物件模型、傳輸與身分、狀態還原、Program Status Protocol（OSC 7501）、自動化介面、平台支援矩陣 |
| [使用說明](docs/usage.md) | 安裝（Windows / Linux / macOS）、CLI 日常操作、搭配 Claude Code / Codex、遠端與手機存取、設定檔、疑難排解 |
| [串接 Agora 評估](docs/agora-integration.md) | 評估 Rex 是否適合整合進 [Agora](https://github.com/cdexswzaq0110/Agora)（Claude Code / Codex 編排工具），結論與建議做法 |

## 一分鐘看懂

```text
   macOS app ─┐                         ┌─ session "api"   ─ window ─ block (claude)
   iOS app  ──┼── 連線 ──▶ Rex server ──┼─ session "build" ─ window ─ block (make test)
   rex CLI  ──┘   (socket / ssh /       └─ session "logs"  ─ window ─ block (tail -f)
                   Tailscale)             server 擁有所有 PTY，client 斷線程式照跑
```

## 現況速查（2026-12）

| 項目 | 狀態（依官方文件） |
|---|---|
| 價格 | 免費，官方表示永遠免費；不需帳號；可自架 server |
| macOS / iOS | 開放使用 |
| Linux / FreeBSD / Windows **server** | 開放使用 |
| Windows **client** | Alpha，需在 Discord 報名測試 |
| Linux client | 開發中，尚未提供 |
| 正式版 | 尚未發布；官方表示正式版前會公布商業化計畫 |

## 來源

- 官方文件：<https://www.superlogical.com/rex/docs/>
- 公開測試公告：<https://www.superlogical.com/updates/public-testing-beginning>
- 第三方介紹（Bitdoze）：<https://www.bitdoze.com/superlogical-rex/>

文件中標示「第三方說明」的段落來自非官方來源，尚未在官方文件中核實。

## 授權

文件內容以 [CC BY 4.0](LICENSE) 釋出。Rex 與 Superlogical 為其各自所有者之名稱。
