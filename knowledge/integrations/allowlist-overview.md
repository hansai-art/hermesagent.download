---
title: "跨平台總覽:誰能跟你的 Hermes 說話(allowlist 與 DM 配對)"
description: "Hermes 的 bot 有終端機存取權,所以預設拒絕所有人。這篇對照 Telegram、LINE、Discord、WhatsApp、Slack、Email、Signal 的 allowlist 變數、ID 格式與 DM 配對流程,一次搞懂授權模型。"
date: 2026-12-18
subcategory: "allowlist"
human_reviewed: false
upstream_refs:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging"
  - "https://hermes-agent.nousresearch.com/docs/user-guide/security"
tags:
  - "allowlist"
  - "security"
  - "integrations"
status: "published"
---

> ⚠️ **待實測**:這篇依官方文件整理(2026-12-18 查證),尚未逐平台完整實跑驗證。各平台細節以官方文件與本站各平台教學為準;遇到不一致請回報本站。

先講為什麼這篇重要。

接上任何通訊平台的 Hermes,不是只會回話的聊天機器人——它有**終端機存取權**,能跑指令、讀檔案、用工具。所以「誰能跟它說話」等於「誰能操作你的電腦」。Hermes 的預設因此是**拒絕所有人**:不在 allowlist 上、也沒通過 DM 配對的人,訊息一律不處理。這不是壞掉,是刻意的安全預設;幾乎每個平台教學的「bot 不回我」卡點,根源都是還沒把自己授權進去。

## 授權模型:六層判斷,預設拒絕

gateway 收到訊息時,依序檢查(官方安全文件):

1. **平台 allow-all 旗標**(例如 `DISCORD_ALLOW_ALL_USERS=true`)
2. **DM 配對核准名單**(用配對碼核准過的人)
3. **平台專屬 allowlist**(例如 `TELEGRAM_ALLOWED_USERS=12345,67890`)
4. **跨平台 allowlist**(`GATEWAY_ALLOWED_USERS=12345,67890`,所有平台都查)
5. **全域 allow-all**(`GATEWAY_ALLOW_ALL_USERS=true`)
6. **預設:拒絕**

實務上你只需要用到第 2、3 層:自己和固定成員用 allowlist 明列,臨時加入的人用 DM 配對。allow-all 兩層是給完全隔離的測試環境用的,正式使用不要開。

## 各平台對照表

| 平台 | allowlist 變數 | ID 格式 | 群組控制 | 備註 |
|---|---|---|---|---|
| Telegram | `TELEGRAM_ALLOWED_USERS` | 數字 user ID | 群組另有政策設定 | ID 可用 @userinfobot 查 |
| LINE | `LINE_ALLOWED_USERS` | `U` 開頭 user ID | `LINE_ALLOWED_GROUPS`(C 開頭)/`LINE_ALLOWED_ROOMS`(R 開頭) | 三份名單分開;至少設一份 |
| Discord | `DISCORD_ALLOWED_USERS` | 18 位數字 user ID | `DISCORD_ALLOWED_CHANNELS`、`DISCORD_ALLOWED_ROLES` | 可用角色授權,不必逐人列 |
| WhatsApp | `WHATSAPP_ALLOWED_USERS` | 電話號碼(國碼+號碼) | 群組政策另設 | `*` 等於開放所有人,不要這樣設 |
| Slack | `SLACK_ALLOWED_USERS` | `U` 開頭 member ID | 頻道以 @mention 為主 | ID 在個人資料的更多選項裡 |
| Email | `EMAIL_ALLOWED_USERS` | email 地址 | 不適用 | 陌生寄件者預設直接忽略(見下) |
| Signal | `SIGNAL_ALLOWED_USERS` | E.164 號碼(`+886…`)或 UUID | `SIGNAL_GROUP_ALLOWED_USERS`(省略=群組全停用) | 群組預設停用是好設計 |

共同規則:

- 值都是**逗號分隔**,寫在 `~/.hermes/.env`,改完重啟 gateway 生效
- 每個平台都有對應的 `<平台>_ALLOW_ALL_USERS=true` 旗標,效果是跳過該平台 allowlist——除非你完全清楚後果,不要用
- `GATEWAY_ALLOWED_USERS` 是跨平台名單,同一個 ID 在各平台格式不同,實務上多半還是逐平台設比較清楚

## DM 配對:不用先查 ID 的授權方式

不想先去查每個人的 ID,可以用 DM 配對:陌生人私訊 bot 時,會收到一組一次性配對碼;你確認對方身分後,在終端機核准:

```bash
hermes pairing approve telegram XKGH5N7P   # 平台名換成對應平台,如 signal
hermes pairing list                      # 看待核准與已核准名單
hermes pairing revoke telegram 123456789 # 移除存取權
```

配對碼 1 小時過期、有速率限制、用密碼學隨機產生。兩個例外要注意:

- **Email 是例外**:陌生寄件者預設直接被忽略、不發配對碼,除非明確啟用 email 配對——因為寄件者地址可以偽造,Email 還要配合寄件者驗證(見本站 Email 篇的 `EMAIL_AUTHSERV_ID` 說明)
- **私人號碼想完全沉默**:WhatsApp 用私人號碼時,陌生人私訊會收到配對碼回覆,等於宣告這個號碼有 bot;想對陌生人完全不回應,本站 WhatsApp 篇有對應設定

配對適合「偶爾加一個人」;固定團隊建議還是 allowlist 明列,名單在 .env 裡一眼可稽核,也方便版控與備份(注意 .env 本身不要進公開版控)。

## 群組:預設更嚴格,而且各平台不同

私訊授權不等於群組授權,這是最多人搞混的地方:

- **Signal**:群組預設全停用,要逐一 allowlist 群組 ID;允許的群組預設每則都回,可改 @mention 才回
- **LINE**:使用者、群組、聊天室三份名單分開,群組在名單上才回
- **Discord / Slack**:頻道以 @mention 觸發為主,Discord 還能用頻道與角色名單再收斂範圍
- **Telegram / WhatsApp**:群組政策在各自設定裡,加入群組前先確認觸發條件,避免 bot 在大群每則都回

原則:群組裡任何人的一句話都能驅動 agent,授權範圍比私訊大得多。先私訊跑通、確認行為,再逐一開放你信任的群組。

## 進階:管理員與一般使用者

授權進來的人還可以再分層:管理員有完整 slash 指令權限,一般使用者只能用你明確啟用的指令。團隊共用一個 bot 時,建議只有你自己是管理員,其他人給日常指令就好;設定方式見官方安全文件。

## 安全原則清單

1. **先授權自己,再測試**:bot 上線不回訊息,先查 allowlist 有沒有自己的 ID、格式對不對(Telegram 數字、LINE 的 U 開頭、Signal 的 +國碼),再查其他問題
2. **永遠不要開 allow-all**:`GATEWAY_ALLOW_ALL_USERS=true` 或平台版旗標,等於把終端機開放給任何能傳訊息給 bot 的人
3. **專用帳號優先**:WhatsApp、Signal 這類連結裝置接法,用專用號碼把 bot 權限與私人對話分開;Email 用專用信箱
4. **群組逐一開放**:不要用 `*` 允許所有群組;開一個、觀察一陣子、再開下一個
5. **定期稽核名單**:`hermes pairing list` 看核准名單,.env 的 allowlist 逐行確認,離職或不用的人即時 revoke
6. **憑證比照密碼**:各平台 token、signal-cli 工作階段資料、.env 檔案本身,權限與備份都要當密碼處理

各平台的完整設定步驟見本站 integrations 分類的對應教學(Telegram、LINE、Discord、WhatsApp、Slack、Email、Signal)。
