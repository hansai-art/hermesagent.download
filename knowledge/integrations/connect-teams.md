---
title: "新手教學:讓 Hermes 在 Microsoft Teams 上跟你對話"
description: "把 Hermes 接進公司 Teams:先搞懂公開 HTTPS webhook 與租戶限制,用 Teams CLI 註冊 bot、設 allowlist,私訊與頻道 @mention 都能用。"
date: 2026-12-18
subcategory: "teams"
human_reviewed: false
upstream_refs:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging/teams"
tags:
  - "teams"
  - "integrations"
status: "published"
---

> ⚠️ **待實測**:這篇依官方文件整理(2026-12-18 查證),尚未完整實跑驗證。步驟與設定值來自官方文件;遇到不一致請以官方文件為準並回報本站。

先講這篇能幫你做到什麼。

把 Hermes 接上 Microsoft Teams 之後,你可以在 Teams 私訊裡直接跟它聊天,也可以在群組或頻道裡 `@mention` 它來叫它做事。危險指令的核准會變成 Adaptive Card 按鈕(Allow Once / Allow Session / Always Allow / Deny),不用打字回覆。

先給你打兩個預防針,這是 Teams 跟 Slack 最大的不同:

1. **需要公開 HTTPS 入口**:Teams 用 webhook 主動打你的 Hermes,不像 Slack Socket Mode 可以躲在防火牆後面。正式環境要有公開網域,本機開發要用 tunnel。
2. **租戶限制**:bot 註冊在你的 Azure AD 租戶(tenant)底下,公司 IT 政策可能擋自訂 app 安裝。開始前先確認你有權限在組織裡註冊和安裝 bot,否則做到一半會卡在管理員核准。

| 情境 | 行為 |
|---|---|
| 私人聊天(DM) | 回覆每一則,不用 @mention |
| 群組聊天 | 只回 @mention 它的訊息 |
| 頻道 | 只回 @mention 它的訊息 |

補充:如果 app manifest 取得 RSC 權限(`ChannelMessage.Read.Group` 或 `ChatMessage.Read.Chat`),Teams 會把**每一則**訊息都送來,這時要設 `TEAMS_REQUIRE_MENTION=true`,bot 才只回 @mention 或回覆它自己的訊息。

## 第一步:裝 Teams CLI 並登入

官方推薦用 `@microsoft/teams.cli` 自動化 bot 註冊,不用進 Azure 入口網站手點:

```bash
npm install -g @microsoft/teams.cli@preview
teams login
teams status --verbose
```

`teams status --verbose` 會顯示你的 AAD object ID,之後填 allowlist 會用到,先記下來。

如果是原始碼安裝,還要把 Teams SDK extra 裝進 Hermes 環境(依官方文件在 PM 準備的 checkout 裡執行):

```bash
python -c "import pm; pm.sync_venv(['teams'], explicit=True)"
```

## 第二步:準備公開 HTTPS 入口

Teams 不能把訊息送到 `localhost`。Hermes 預設在埠 `3978` 聽 webhook(可用 `TEAMS_PORT` 改),本機開發用 tunnel 把它露出去:

```bash
# devtunnel(Microsoft,網址固定)
devtunnel create hermes-bot --allow-anonymous
devtunnel port create hermes-bot -p 3978 --protocol http
devtunnel host hermes-bot

# 或 ngrok / cloudflared
ngrok http 3978
cloudflared tunnel --url http://localhost:3978
```

注意:tunnel 對外是 HTTPS,但 Hermes 本機聽的是 plain HTTP,tunnel 負責終止 TLS 再轉 HTTP 進來,不要把本機埠設成 HTTPS。正式環境請用自己的網域加反向代理,Teams 不接受自簽憑證。

## 第三步:註冊 bot

```bash
teams app create \
  --name "Hermes" \
  --endpoint "https://<your-tunnel-url>/api/messages"
```

CLI 會輸出 `CLIENT_ID`、`CLIENT_SECRET`、`TENANT_ID` 和安裝連結。**Client secret 只顯示一次**,立刻存好。

## 第四步:設定 Hermes

把憑證填進 `~/.hermes/.env`:

```bash
TEAMS_CLIENT_ID=<your-client-id>
TEAMS_CLIENT_SECRET=<your-client-secret>
TEAMS_TENANT_ID=<your-tenant-id>
TEAMS_ALLOWED_USERS=<your-aad-object-id>
```

`TEAMS_ALLOWED_USERS` 一定要設(逗號分隔多個 AAD object ID)。沒設的話,任何能找到或安裝這個 bot 的人都能跟它講話。也可以跑 `hermes gateway setup` 選 Microsoft Teams 跟著精靈走。

## 第五步:啟動 gateway 並驗證

```bash
hermes gateway restart
curl http://localhost:3978/health   # 應回 ok
```

log 裡看到 `[teams] Webhook server listening on ...:3978/api/messages` 就是起來了。

## 第六步:安裝到 Teams

```bash
teams app get <teamsAppId> --install-link
```

打開輸出的連結,在 Teams 裡安裝 app,然後私訊 bot 一句話測試。

## 常用設定

| 變數 | 說明 |
|---|---|
| `TEAMS_ALLOWED_USERS` | 允許使用的 AAD object ID(逗號分隔) |
| `TEAMS_ALLOW_ALL_USERS` | `true` 跳過 allowlist(不建議) |
| `TEAMS_HOME_CHANNEL` | cron/主動訊息的投遞 conversation ID |
| `TEAMS_PORT` | webhook 埠(預設 3978) |
| `TEAMS_REQUIRE_MENTION` | RSC 權限下只回 @mention(預設 false) |

## 常見卡點

- **health 正常但 bot 不回**:tunnel 斷了,或 bot 的 endpoint 跟 tunnel 網址對不上。ngrok/cloudflared 免費版每次重啟網址都變,用 `teams app update --id <teamsAppId> --endpoint "..."` 更新,或改用 devtunnel 固定網址。
- **log 出現 `"UNKNOWN / HTTP/1.0" 400`**:代理把 HTTPS 直接轉給 Hermes 的 HTTP listener 了,代理要終止 TLS 再轉 HTTP。
- **bot 收到訊息但裝沒看到**:你的 AAD object ID 不在 `TEAMS_ALLOWED_USERS` 裡。
- **auth 錯誤**:檢查三個憑證都填對,且 tenant ID 跟 `teams login` 的帳號一致。
- **會議摘要**:那是另一條管線(Teams Meetings + teams-pipeline plugin),不在這篇範圍。

安全提醒:`TEAMS_CLIENT_SECRET` 當密碼看待,`.env` 權限設 600,定期輪替。公開 endpoint 由 Bot Framework JWT 驗證,無效請求會被拒。
