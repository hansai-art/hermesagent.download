---
title: "新手教學:讓 Hermes 在 Slack 上跟你對話"
description: "用 Socket Mode 把 Hermes 接進 Slack 工作區:不需要公開網址,但要備齊 xoxb- 與 xapp- 兩把 token,並避開事件訂閱與 Messages Tab 兩個最常見的卡點。"
date: 2026-12-18
subcategory: "slack"
human_reviewed: false
upstream_refs:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging/slack"
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging"
tags:
  - "slack"
  - "integrations"
status: "published"
---

> ⚠️ **待實測**:這篇依官方文件整理(2026-12-18 查證),尚未完整實跑驗證。步驟與設定值來自官方文件;遇到不一致請以官方文件為準並回報本站。

先講這篇能幫你做到什麼。

把 Hermes 接上 Slack 之後,你可以在私訊(DM)裡直接跟它聊天,也可以在頻道裡 `@mention` 它叫它做事,回覆會開在該訊息的討論串裡。所有 Hermes 指令(`/btw`、`/stop`、`/new`、`/model`、`/help` 等)都是原生的 Slack slash commands,打 `/` 就有自動完成清單。

先給你打個預防針:**Slack 接法最容易卡住的不是連線,是權限與事件沒訂閱齊**。官方文件直接點名:缺事件訂閱是第一名設定問題——bot 在 DM 能用、頻道卻沒反應,幾乎都是忘了訂閱 `message.channels` / `message.groups`;另外 Messages Tab 沒開的話,連私訊都會被 Slack 擋下,顯示「Sending messages to this app has been turned off」。好消息是連線走 **Socket Mode**(WebSocket),你的 Hermes 不需要公開網址,在防火牆後、筆電上、私人伺服器都能跑,不用架 tunnel。

## 先搞懂它在 Slack 裡怎麼回話

| 情境 | 行為 |
|---|---|
| **私訊(DM)** | 每則都回,不用 @mention |
| **頻道** | 只有 `@mention` 它才回,回覆開在該訊息的討論串 |
| **討論串** | 在既有討論串裡 @ 它,就在同一串回;bot 在該串有進行中的工作階段後,後續回覆不用再 @ |
| **討論串裡的指令** | Slack 本身擋討論串裡的 slash commands;改用 `!` 前綴,例如 `!queue`、`!stop`,效果相同 |

頻道裡沒 @ 它就當作沒看到,這是刻意的,避免吵到忙碌的頻道。

## 需要兩把 token,先分清楚

| Token | 開頭 | 用途 | 在哪拿 |
|---|---|---|---|
| Bot Token | `xoxb-` | 以 bot 身分發訊息 | 安裝 app 到工作區後 |
| App-Level Token | `xapp-` | Socket Mode 連線(需 `connections:write` scope) | 開啟 Socket Mode 時產生 |

兩把都要,少一把都連不上。這也是最多人搞混的地方:把 `xapp-` 填進 bot token 欄位,或反過來。

## 第一步:建立 Slack App(推薦用 manifest)

最快的方法是讓 Hermes 幫你產生 manifest,一次宣告好所有 slash commands、OAuth scopes、事件訂閱,並開啟 Socket Mode:

```bash
hermes slack manifest --agent-view --write
```

這會寫出 `~/.hermes/slack-manifest.json`。新 app 必須用 Agent view,所以帶 `--agent-view`;舊的 Assistant view app 遷移前可以先不帶。

1. 前往 [api.slack.com/apps](https://api.slack.com/apps) → **Create New App** → **From an app manifest**
2. 選工作區,貼上 JSON 內容,檢查後點 **Next** → **Create**
3. 直接跳到下面「安裝到工作區」那一步,scopes、事件、slash commands 都處理好了

想手動建也可以:**Create New App** → **From scratch**,取名字、選工作區、**Create App**,然後依序做完下面第二到五步。注意舊的 Classic Slack Apps(RTM API)已在 2025 年 3 月完全停用,有舊 app 也要照這篇重建。

## 第二步:設定 Bot Token Scopes(手動建才需要)

到 **Features → OAuth & Permissions**,在 **Scopes → Bot Token Scopes** 加入:

| Scope | 用途 |
|---|---|
| `chat:write` | 以 bot 身分發訊息 |
| `app_mentions:read` | 偵測頻道裡的 @mention |
| `channels:history` | 讀 bot 所在公開頻道的訊息 |
| `channels:read` | 列出與查詢公開頻道 |
| `groups:history` | 讀 bot 被邀請的私人頻道訊息 |
| `im:history` | 讀私訊紀錄 |
| `im:read` | 查看私訊基本資訊 |
| `im:write` | 開啟與管理私訊 |
| `mpim:history` | 讀多人私訊紀錄 |
| `mpim:read` | 查看多人私訊基本資訊 |
| `users:read` | 查詢使用者資訊 |
| `files:read` | 讀取與下載附件,含語音訊息 |
| `files:write` | 上傳檔案(圖片、音訊、文件) |

⚠️ **缺 scope 就是缺功能**:沒有 `channels:history` 與 `groups:history`,bot 在頻道裡收不到訊息,只能用 DM;沒有 `files:read`,能聊天但讀不了使用者上傳的附件。這幾個是最常漏的。選配的 `groups:read`(列私人頻道)與 `assistant:write`(顯示「思考中」狀態列)有需要再加。

## 第三步:開啟 Socket Mode,拿 xapp- token(手動建才需要)

1. 左側 **Settings → Socket Mode**,把 **Enable Socket Mode** 打開
2. 系統會要你建一個 **App-Level Token**:名字隨意(例如 `hermes-socket`),加上 **`connections:write`** scope,點 **Generate**
3. 複製產生的 token(`xapp-` 開頭),這就是 `SLACK_APP_TOKEN`

之後要找或重新產生 app-level token,在 **Settings → Basic Information → App-Level Tokens**。

## 第四步:訂閱事件(手動建才需要,最容易漏)

這一步決定 bot 看得到什麼訊息:

1. 左側 **Features → Event Subscriptions**,**Enable Events** 打開
2. 展開 **Subscribe to bot events**,加入:

| 事件 | 必要? | 用途 |
|---|---|---|
| `message.im` | 必要 | 收到私訊 |
| `message.mpim` | 必要 | 收到多人私訊 |
| `message.channels` | 必要 | 收到所在公開頻道的訊息 |
| `message.groups` | 建議 | 收到被邀請的私人頻道訊息 |
| `app_mention` | 必要 | 避免被 @ 時 Bolt SDK 出錯 |

3. 點頁面底部的 **Save Changes**

## 第五步:打開 Messages Tab(手動建才需要)

沒開這步,使用者私訊 bot 會看到「Sending messages to this app has been turned off」:

1. 左側 **Features → App Home**,捲到 **Show Tabs**
2. **Messages Tab** 打開
3. 勾選 **Allow users to send Slash commands and messages from the messages tab**

這是 Slack 平台的要求,不是 Hermes 的設定問題;scopes 和事件都對也一樣會被擋。

## 第六步:安裝到工作區,拿 xoxb- token

1. 左側 **Settings → Install App** → **Install to Workspace**
2. 檢查權限,點 **Allow**
3. 授權後會看到 **Bot User OAuth Token**(`xoxb-` 開頭),複製起來,這就是 `SLACK_BOT_TOKEN`

之後若改了 scopes 或事件訂閱,**必須重新安裝 app** 才會生效,Install App 頁面會出現提示橫幅。

## 第七步:找出你的 Member ID

allowlist 用的是 Slack **Member ID**,不是使用者名稱或顯示名稱:

1. 在 Slack 點你的名字或頭像
2. 點 **View full profile**
3. 點 **⋮** → **Copy member ID**

長得像 `U01ABC2DEF3`,至少要拿到你自己的。

## 第八步:把設定交給 Hermes 並啟動

在 `~/.hermes/.env` 加入:

```bash
# 必填
SLACK_BOT_TOKEN=xoxb-你的-bot-token
SLACK_APP_TOKEN=xapp-你的-app-token
SLACK_ALLOWED_USERS=U01ABC2DEF3              # 逗號分隔的 Member ID

# 選填
SLACK_HOME_CHANNEL=C01234567890              # cron/排程訊息的預設頻道
SLACK_HOME_CHANNEL_NAME=general              # 該頻道的可讀名稱(選填)
```

或用互動式設定:`hermes gateway setup`,選 Slack。

啟動 gateway(閘道,負責收發訊息的那一層):

```bash
hermes gateway              # 前景執行
hermes gateway install      # 安裝成使用者服務常駐
```

## 第九步:把 bot 邀進頻道

bot 不會自動加入任何頻道。在每個想讓它回話的頻道裡下:

```
/invite @Hermes Agent
```

邀完在頻道 `@Hermes Agent 你好` 測試,應該會在討論串裡回覆;私訊它則是每則都回。

## 進階:多工作區與行為調整

同一個 gateway 可以同時連多個 Slack 工作區:`SLACK_BOT_TOKEN` 填逗號分隔的多把 bot token,app-level token 仍用一把。Hermes 也會讀 `~/.hermes/slack_tokens.json` 的 OAuth token 檔。

行為可在 `~/.hermes/config.yaml` 調整,例如 `platforms.slack.reply_to_mode`(多段回覆的討論串模式,預設 `"first"`)、`platforms.slack.extra.reply_in_thread`(預設 `true`,關掉則頻道直接回覆不開串)、`platforms.slack.extra.allow_bots`(是否接受其他 bot 的訊息,預設 `"none"`)。完整清單見官方文件。

## 疑難排解

| 症狀 | 先檢查 |
|---|---|
| DM 能用、頻道沒反應 | 事件訂閱缺 `message.channels` / `message.groups`,或缺 `channels:history` / `groups:history` scope;改完記得重新安裝 app |
| 私訊顯示「Sending messages to this app has been turned off」 | App Home 的 Messages Tab 沒開,或沒勾允許從 messages tab 發訊息 |
| bot 沒被邀進頻道 | 每個頻道都要 `/invite @Hermes Agent`,不會自動加入 |
| 頻道裡打了沒 @ 它 | 頻道預設只有 @mention 才回;討論串進行中則不用 |
| 討論串裡 slash command 被擋 | Slack 平台限制,改用 `!queue`、`!stop` 這種 `!` 前綴 |
| 改了 scopes 沒生效 | 要重新安裝 app 到工作區 |
| token 填了還是連不上 | 確認 `xoxb-` 填 `SLACK_BOT_TOKEN`、`xapp-` 填 `SLACK_APP_TOKEN`,沒有填反;app token 要有 `connections:write` scope |
