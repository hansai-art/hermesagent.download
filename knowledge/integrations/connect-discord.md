---
title: "新手教學:讓 Hermes 在 Discord 上跟你對話"
description: "把 Hermes 接進你的 Discord 伺服器:建立 bot、打開最容易漏掉的 Message Content Intent、邀請進伺服器並設定 allowlist,私訊和頻道 @mention 都能用。"
date: 2026-12-18
subcategory: "discord"
human_reviewed: false
upstream_refs:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging/discord"
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging"
tags:
  - "discord"
  - "integrations"
status: "published"
---

> ⚠️ **待實測**:這篇依官方文件整理(2026-12-18 查證),尚未完整實跑驗證。步驟與設定值來自官方文件;遇到不一致請以官方文件為準並回報本站。

先講這篇能幫你做到什麼。

把 Hermes 接上 Discord 之後,你可以在私訊裡直接跟它聊天,也可以在伺服器頻道裡 `@mention` 它來叫它做事。它支援文字、語音訊息、檔案附件與 slash commands,而且走的是完整的 gateway(閘道,負責收發訊息的那一層):工具、記憶、排程都跟你在終端機裡用的是同一套,不是一個只會回話的 webhook。

先給你打個預防針:**Discord 接法最容易卡住的不是 token,是兩個開關**。官方文件直接說這是「bot 不能用的第一名原因」:Privileged Gateway Intents 沒打開,Discord 會拒絕連線,bot 永遠不會上線。這篇會把那一步放在最前面講清楚。

## 先搞懂它在伺服器裡怎麼回話

| 情境 | 行為 |
|---|---|
| **私訊(DM)** | 每則都回,不用 @mention,每個私訊是獨立的工作階段 |
| **伺服器頻道** | 預設只有 `@mention` 它才回,沒提到它就當作沒看到 |
| **免 mention 頻道** | 把頻道 ID 加進 `DISCORD_FREE_RESPONSE_CHANNELS`,該頻道不用 @ 也會回 |
| **討論串(Thread)** | 在同一個討論串裡回,工作階段與父頻道隔離 |
| **多人共用頻道** | 預設每個人的工作階段分開,兩個人在同一頻道聊天不會共用同一份對話紀錄 |

想要一個「不用每次 tag、直接打字就有人回」的 bot 專用頻道,把那個頻道加進 `DISCORD_FREE_RESPONSE_CHANNELS` 就好。

## 第一步:在 Developer Portal 建立應用程式

1. 前往 [Discord Developer Portal](https://discord.com/developers/applications),用你的 Discord 帳號登入。
2. 點右上角 **New Application**。
3. 取個名字(例如「Hermes Agent」),同意 Developer Terms of Service。
4. 點 **Create**。

你會進到 **General Information** 頁面。記下 **Application ID**,後面組邀請連結會用到。

## 第二步:設定 bot

1. 左側欄點 **Bot**,Discord 會自動幫你的應用程式建立一個 bot 使用者。
2. 在 **Authorization Flow** 底下:**Public Bot** 設為 **ON**(要用 Discord 提供的邀請連結就需要它),**Require OAuth2 Code Grant** 保持 **OFF**。

> 如果你想把 bot 設為私人(Public Bot = OFF),邀請時必須用下面第四步的手動 URL 方式,不能用 Installation 分頁的連結。

## 第三步:打開兩個 Intents(最關鍵的一步)

Hermes 一定會向 Discord 索取訊息內容,所以 **Message Content Intent** 沒開,Discord 就會拒絕連線,bot 永遠不會上線。

在 **Bot** 頁往下捲到 **Privileged Gateway Intents**,有三個開關:

| Intent | 用途 | 需要嗎 |
|---|---|---|
| **Presence Intent** | 看使用者上線/離線狀態 | 選填 |
| **Server Members Intent** | 存取成員清單、解析使用者名稱 | **必要** |
| **Message Content Intent** | 讀取訊息文字內容 | **必要** |

把 **Server Members Intent** 和 **Message Content Intent** 都打開,然後點 **Save Changes**。

- 沒開 Message Content Intent:`gateway.log` 會出現「Discord rejected the connection because privileged Gateway Intents are not enabled」。
- 沒開 Server Members Intent:bot 無法把 allowlist 裡的使用者名稱解析成 ID,可能認不出是誰在傳訊息。
- bot 在 100 個以下伺服器時,這兩個開關可以自由開關;100 個以上 Discord 會要求送審,個人使用不用擔心。

## 第四步:拿到 bot token

還是在 **Bot** 頁:

1. 在 **Token** 區點 **Reset Token**。
2. 如果你的帳號有開兩步驟驗證,輸入驗證碼。
3. Discord 會顯示新的 token,**馬上複製起來**。

⚠️ **token 只顯示一次**,弄丟就要重新 Reset。而且它等於你 bot 的鑰匙:任何人拿到都能完全控制你的 bot,千萬不要貼到公開的地方,也不要 commit 進 Git。建議存在密碼管理器裡。

## 第五步:邀請 bot 進你的伺服器

兩種方式,選一種就好:

**方式 A:Installation 分頁(Public Bot = ON 時)**

1. 左側欄點 **Installation**。
2. **Installation Contexts** 啟用 **Guild Install**。
3. **Install Link** 選 **Discord Provided Link**。
4. **Default Install Settings** 的 Scopes 勾 `bot` 和 `applications.commands`,Permissions 勾下面列的權限。

**方式 B:手動組 URL**

```
https://discord.com/oauth2/authorize?client_id=YOUR_APP_ID&scope=bot+applications.commands&permissions=309237763136
```

把 `YOUR_APP_ID` 換成第一步記下的 Application ID。`309237763136` 是官方建議權限組合(View Channels、Send Messages、Embed Links、Attach Files、Read Message History、Create Public Threads、Send Messages in Threads、Add Reactions)。

打開邀請連結,在 **Add to Server** 下拉選你的伺服器,點 **Continue** → **Authorize**。注意:你需要該伺服器的 **Manage Server** 權限,沒有的話請管理員幫你點這個連結。授權完 bot 會出現在成員清單(在 gateway 啟動前顯示離線是正常的)。

> 小捷徑:做完第一到四步後直接跑 `hermes gateway setup` 選 Discord,精靈會驗證 token、檢查 Intents 有沒有開、印出邀請連結,還會把你加進 allowlist,連 Developer Mode 都不用開。

## 第六步:找到自己的 Discord User ID

Hermes 用 User ID 控制誰能跟 bot 講話:

1. 開 Discord(桌面版或網頁版),進 **Settings** → **Advanced**,把 **Developer Mode** 打開。
2. 右鍵點自己的使用者名稱(訊息、成員清單或個人檔案都可以)→ **Copy User ID**。

ID 是一串長數字,像 `284102345871466496`。Developer Mode 開著還能用同樣方法複製 Channel ID 和 Server ID,之後設定 home channel 會用到。

## 第七步:設定 Hermes 並啟動

最簡單是用互動式設定:

```bash
hermes gateway setup
```

選 **Discord**,貼上 bot token。精靈會先跟 Discord 驗證 token(打錯或過期的會在存檔前被擋下)、檢查 Intents、印邀請連結,並提議把 bot 擁有者——也就是你——加進 allowlist。

想手動設定的話,在 `~/.hermes/.env` 加入:

```bash
# 必填
DISCORD_BOT_TOKEN=<你的 bot token>
DISCORD_ALLOWED_USERS=284102345871466496

# 多位使用者用逗號分隔
# DISCORD_ALLOWED_USERS=284102345871466496,198765432109876543
```

然後啟動 gateway:

```bash
hermes gateway
```

幾秒內 bot 就會在 Discord 上線。傳一則私訊給它,或在它看得到的頻道 `@mention` 它,測試看看。

⚠️ **allowlist 是安全預設,不是裝飾**:沒有 allowlist(或核准的配對),gateway 會拒絕所有人——這是故意的,因為這個 bot 有終端機存取權。不要為了省事就開 `DISCORD_ALLOW_ALL_USERS=true`,除非是完全信任的私人伺服器或開發環境。

## 常用設定速查

完整清單看官方文件,這裡只列新手最會用到的:

| 變數 | 預設 | 說明 |
|---|---|---|
| `DISCORD_ALLOWED_USERS` | — | 允許互動的 User ID,逗號分隔;使用者名稱也可以(需要 Server Members Intent) |
| `DISCORD_ALLOWED_ROLES` | — | 允許的身分組 ID,與 ALLOWED_USERS 是 OR 關係 |
| `DISCORD_HOME_CHANNEL` | — | 主動訊息(cron 結果、提醒、通知)要送去的頻道 ID |
| `DISCORD_REQUIRE_MENTION` | `true` | 頻道裡要不要 @mention 才回 |
| `DISCORD_FREE_RESPONSE_CHANNELS` | — | 不用 @mention 也回的頻道 ID 清單 |
| `DISCORD_AUTO_THREAD` | `true` | 每次 @mention 自動開新討論串,隔離對話 |
| `DISCORD_IGNORED_CHANNELS` | — | 永遠不回的頻道,就算被 @ 也不回,優先級最高 |
| `DISCORD_ALLOWED_CHANNELS` | — | 設定後只在這些頻道回(私訊另外算) |
| `DISCORD_REACTIONS` | `true` | 處理中用 emoji 表情回應(👀 開始、✅ 成功、❌ 錯誤) |

行為設定也可以寫在 `~/.hermes/config.yaml` 的 `discord:` 區段;兩邊都有設時,`.env` 的值優先。

一個進階但實用的:多人頻道預設每個人工作階段分開(`group_sessions_per_user: true`)。想讓整個房間共用同一份對話(例如協作頻道),在 config.yaml 把它設成 `false`——但要有心理準備:大家共用上下文成長與 token 成本,一個人的長任務會塞爆全房間的上下文。

## 疑難排解

**bot 一直離線**
先看 `gateway.log`。如果提到 privileged Gateway Intents,就是 Message Content Intent 沒開:回 Developer Portal → 你的應用程式 → Bot → Privileged Gateway Intents,把它打開並 **Save Changes**。這是官方文件認證的第一名原因。

**bot 上線了,但傳什麼都不回**
依序檢查:(1) 你的 User ID 有沒有在 `DISCORD_ALLOWED_USERS` 裡;(2) 在頻道裡有沒有 `@mention` 它(私訊不用);(3) 該頻道是不是在 `DISCORD_IGNORED_CHANNELS` 裡,或不在 `DISCORD_ALLOWED_CHANNELS` 範圍內。

**邀請時下拉選單找不到我的伺服器**
你沒有該伺服器的 Manage Server 權限,請管理員用邀請連結幫你加。

**token 弄丟了**
回 Bot 頁 Reset Token 拿新的,舊的會失效;記得同步更新 `~/.hermes/.env` 或重跑 `hermes gateway setup`。

**以前邀請過,但新功能(例如自動開討論串)不能用**
既有安裝不會自動取得新權限。用第五步的建議權限 URL 重新邀請一次,補上 Create Public Threads 等權限。

---

下一步:想讓 cron 排程結果自動送進某個頻道,設定 `DISCORD_HOME_CHANNEL`;想把 bot 開放給社群成員,用 `DISCORD_ALLOWED_ROLES` 依身分組授權,比逐一加 ID 好管理。
