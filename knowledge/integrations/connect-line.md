---
title: "新手教學:讓 Hermes 在 LINE 上跟你對話"
description: "台灣人最常用的 LINE 也能接 Hermes:建立 Messaging API channel、設定 webhook 與 allowlist,並搞懂 reply token 60 秒與 Push 計費的差別。"
date: 2026-12-18
subcategory: "line"
human_reviewed: false
upstream_refs:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging/line"
tags:
  - "line"
  - "integrations"
status: "published"
---

> ⚠️ **待實測**:這篇依官方文件與 adapter 原始碼整理(2026-12-18 查證),尚未在台灣 LINE 帳號上完整實跑驗證。步驟與設定值來自官方文件;群組 mention gating、Push 用量等行為仍待實測確認,遇到不一致請以官方文件為準並回報本站。

透過官方 LINE Messaging API，把 Hermes Agent 當作 LINE 機器人運行。Adapter 是內建的 platform plugin，位於 `plugins/platforms/line/`，不需要改 core 程式碼，啟用方式與其他平台相同。

LINE 是日本、台灣與泰國最主流的通訊軟體。如果你的使用者在這些地方，這就是他們聯絡你的方式。

> 執行 `hermes gateway setup` 並選擇 **LINE**，可以跟著引導一步步設定。

| 情境 | 行為 |
|---|---|
| **1 對 1 聊天**（`U` 開頭的 ID） | 回覆每一則訊息（仍受下方 allowlist 管制） |
| **群組聊天**（`C` 開頭的 ID） | 群組在 allowlist 上時才回覆 |
| **多人聊天室**（`R` 開頭的 ID） | 聊天室在 allowlist 上時才回覆 |

入站的文字、圖片、音訊、影片、檔案、貼圖與位置都會處理。出站文字優先使用**免費的 reply token**（單次使用、約 60 秒有效），token 過期時才改用計費的 Push API。

## 1. 建立 LINE channel

1. 前往 [LINE Developers Console](https://developers.line.biz/)。
2. 建立一個 Provider，並在其下建立 **Messaging API** channel。
3. 在 channel 的 **Basic settings** 分頁複製 **Channel secret**。
4. 在 **Messaging API** 分頁找到 **Channel access token (long-lived)**，點 **Issue** 發行並複製 token。
5. 同樣在 **Messaging API** 分頁，關閉 **Auto-reply messages**（自動回應訊息）與 **Greeting messages**（加入好友的歡迎訊息），避免跟機器人的回覆打架。

## 2. 準備公開 HTTPS 入口

LINE 以公開 HTTPS 傳送 webhook。預設埠是 `8646`，需要時可用 `LINE_PORT` 修改。

```bash
# Cloudflare Tunnel（正式環境建議 — 固定主機名稱）
cloudflared tunnel --url http://localhost:8646

# ngrok（適合開發測試）
ngrok http 8646

# devtunnel
devtunnel create hermes-line --allow-anonymous
devtunnel port create hermes-line -p 8646 --protocol https
devtunnel host hermes-line
```

複製產生的 `https://...` 網址，下一步會把它設為 webhook URL。**測試期間請讓 tunnel 保持運行。**正式環境請使用固定網址的 Cloudflare named tunnel，避免重啟後 webhook URL 改變。

## 3. 設定 Hermes

在 `~/.hermes/.env` 加入：

```bash
LINE_CHANNEL_ACCESS_TOKEN=<你的 long-lived channel access token>
LINE_CHANNEL_SECRET=<你的 channel secret>

# Allowlist — 至少設定其中一項（開發測試可用 LINE_ALLOW_ALL_USERS=true）
LINE_ALLOWED_USERS=U1234567890abcdef...           # 逗號分隔、U 開頭的使用者 ID
LINE_ALLOWED_GROUPS=C1234567890abcdef...          # 選填，群組 ID
LINE_ALLOWED_ROOMS=R1234567890abcdef...           # 選填，多人聊天室 ID

# 傳送圖片／音訊／影片時必填 — tunnel 對應的公開 HTTPS 基礎網址
# 未設定時 send_image／voice／video 會拒絕執行
LINE_PUBLIC_URL=https://my-tunnel.example.com
```

接著在 `~/.hermes/config.yaml` 啟用：

```yaml
gateway:
  platforms:
    line:
      enabled: true
```

這樣就夠了 — `gateway/config.py` 的內建 plugin 掃描會自動載入 `plugins/platforms/line/`，不需要改 `Platform.LINE` enum，也不需要註冊 `_create_adapter`。

### 繁體中文介面（台灣建議設定）

把介面語言設為繁體中文：

```bash
hermes config set display.language zh-hant
```

慢回覆泡泡的文字預設是英文，可用以下環境變數改為繁體中文（建議值）：

```bash
LINE_PENDING_TEXT=🤔 還在思考中，好了再點下方按鈕領取答案。
LINE_BUTTON_LABEL=領取答案
LINE_DELIVERED_TEXT=已經回覆過了 ✅
LINE_INTERRUPTED_TEXT=這次執行已中斷，未能完成。
LINE_EXPIRED_TEXT=這則請求已過期 — 請重新傳一次訊息。
```

## 4. 設定 Webhook URL

回到 LINE console：

1. 開啟你的 channel → **Messaging API** 分頁。
2. 在 **Webhook settings** → **Webhook URL** 貼上 `https://<你的 tunnel>/line/webhook`（注意路徑是 `/line/webhook`，adapter 在該路徑監聽）。
3. 點 **Verify**。LINE 會 ping 該網址，應回傳 200。
4. 把 **Use webhook** 切換為 **On**。

## 5. 啟動

```bash
hermes gateway
```

Agent log 會顯示：

```
LINE: webhook listening on * (all interfaces, IPv4+IPv6):8646/line/webhook (public: https://my-tunnel.example.com)
```

在 LINE app 加入機器人為好友（掃描 channel **Messaging API** 分頁的 QR code），傳一則訊息試試。

## 慢回覆處理（Reply Token 與 Postback 按鈕）

LINE 的 reply token 只能使用一次，且在入站事件後約 60 秒過期。模型回覆太慢時趕不上，通常就得改用付費的 Push API。

當模型執行超過 `LINE_SLOW_RESPONSE_THRESHOLD` 秒（預設 `45`）仍未完成，adapter 會先用原始 reply token 送出一個 **Template Buttons** 泡泡：

> 🤔 還在思考中，好了再點下方按鈕領取答案。
>
> [ 領取答案 ]

使用者方便時點 **領取答案** — 該 postback 會帶來一個**新的** reply token，adapter 用它送出快取的答案（依然免費）。

狀態機：`PENDING → READY → DELIVERED`，另外有 `ERROR` 處理被取消的執行（`/stop` 後，孤兒 PENDING 按鈕會回覆「這次執行已中斷」訊息，避免按鈕無限迴圈）。

若要停用 postback 按鈕、永遠改用 Push：

```bash
LINE_SLOW_RESPONSE_THRESHOLD=0
```

為了讓 postback 流程可靠觸發，請抑制會在門檻時間前吃掉 reply token 的中途訊息：

```yaml
# ~/.hermes/config.yaml
display:
  interim_assistant_messages: false
  platforms:
    line:
      tool_progress: off
```

### 成本提醒（台灣官方帳號）

Reply API 不計入官方帳號的訊息額度；Push API 會依收件人數計入每月額度，超過免費額度後依方案計費。實務上：使用者主動提問的回覆大多走免費 Reply；排程主動通知（cron）與逾時改 Push 的回覆會消耗額度。規劃客服或公部門通知用途時，請先估算每日 Push 則數。

## Cron 與主動通知

```bash
LINE_HOME_CHANNEL=Uxxxxxxxxxxxxxxxxxxxx     # 預設投遞目標
```

設定 `deliver: line` 的 cron 工作會路由到 `LINE_HOME_CHANNEL`。Adapter 附有獨立的 Push-only sender，即使 cron 與 gateway 在不同 process 執行也能投遞。

## 環境變數參考

| 變數 | 必填 | 預設 | 說明 |
|---|---|---|---|
| `LINE_CHANNEL_ACCESS_TOKEN` | 是 | — | Long-lived channel access token |
| `LINE_CHANNEL_SECRET` | 是 | — | Channel secret（HMAC-SHA256 webhook 簽章驗證） |
| `LINE_HOST` | 否 | 未設定（雙協定：所有介面，IPv4+IPv6） | Webhook 綁定主機 |
| `LINE_PORT` | 否 | `8646` | Webhook 綁定埠 |
| `LINE_PUBLIC_URL` | 傳媒體時必填 | — | 公開 HTTPS 基礎網址；傳送圖片／語音／影片需要 |
| `LINE_ALLOWED_USERS` | 三選一 | — | 逗號分隔的使用者 ID（U 開頭） |
| `LINE_ALLOWED_GROUPS` | 三選一 | — | 逗號分隔的群組 ID（C 開頭） |
| `LINE_ALLOWED_ROOMS` | 三選一 | — | 逗號分隔的多人聊天室 ID（R 開頭） |
| `LINE_ALLOW_ALL_USERS` | 僅供開發 | `false` | 完全略過 allowlist |
| `LINE_HOME_CHANNEL` | 否 | — | Cron／通知的預設投遞目標 |
| `LINE_SLOW_RESPONSE_THRESHOLD` | 否 | `45` | 幾秒後送出 postback 按鈕（`0` = 停用） |
| `LINE_PENDING_TEXT` | 否 | "🤔 Still thinking…" | Postback 按鈕旁的泡泡文字 |
| `LINE_BUTTON_LABEL` | 否 | "Get answer" | 按鈕標籤 |
| `LINE_DELIVERED_TEXT` | 否 | "Already replied ✅" | 重複點已送達按鈕時的回覆 |
| `LINE_INTERRUPTED_TEXT` | 否 | "Run was interrupted before completion." | 點 `/stop` 後孤兒按鈕時的回覆 |
| `LINE_EXPIRED_TEXT` | 否 | "That request has expired — send your message again." | 點快取答案已消失的按鈕時的回覆 |

## 疑難排解

**Webhook Verify 出現 "invalid signature"。** Channel secret 複製錯誤，或 tunnel 改寫了請求內容。先用 `curl -i https://<tunnel>/line/webhook/health` 驗證，應回傳 `{"status":"ok","platform":"line"}`。

**群組裡機器人完全沒反應。** 確認 `LINE_ALLOWED_GROUPS` 包含該群組的 `C...` ID。找群組 ID 的方法：傳一則測試訊息，然後在 `~/.hermes/logs/gateway.log` 搜尋 `LINE: rejecting unauthorized source` — 被拒絕的來源資料裡有 ID。

**`send_image` 失敗，顯示 "LINE_PUBLIC_URL must be set"。** LINE Messaging API 不接受二進位上傳 — 圖片、音訊、影片必須是可公開存取的 HTTPS 網址。把 `LINE_PUBLIC_URL` 設為 tunnel 的公開主機名稱，adapter 會自動從 `/line/media/<token>/<filename>` 提供檔案。

**Postback 按鈕從未出現。** 不是模型回覆快於 `LINE_SLOW_RESPONSE_THRESHOLD`，就是其他泡泡（tool progress、串流）先吃掉了 reply token。見上方「慢回覆處理」的抑制設定。

**"already in use by another profile"。** 同一個 channel access token 已綁定另一個運行中的 Hermes agent。停止另一個 gateway，或改用不同的 channel。

**傳了訊息完全沒回應。** 先確認你的使用者 ID 在 `LINE_ALLOWED_USERS` 裡 — 不在 allowlist 上的人會被直接略過，不回覆也不報錯。官方帳號任何人都能加好友，正式使用不要開 `LINE_ALLOW_ALL_USERS`。

## 已知限制

- **泡泡與長度上限。** 每個 LINE 文字泡泡上限 5000 字。更長的回覆會以約 4500 字智慧切分，每次 Reply/Push 最多 5 個泡泡，盡量切在自然邊界。
- **無法編輯訊息。** LINE 沒有編輯訊息的 API — 串流回覆永遠是送新泡泡，不會修改舊的。
- **不支援 Markdown 呈現。** 粗體（`**`）、斜體（`*`）、code fence 與標題會以原始字元顯示。Adapter 會在送出前剝除這些標記；網址會保留（`[label](url)` 變成 `label (url)`）。
- **Loading indicator 僅限 1 對 1。** LINE 拒絕在群組與多人聊天室使用 chat/loading API，因此輸入中指示只出現在 1 對 1 聊天。
