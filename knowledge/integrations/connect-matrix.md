---
title: "新手教學:讓 Hermes 在 Matrix 上跟你對話"
description: "Matrix 是開放聯邦協定,可以自架 homeserver:建立 bot 帳號、拿 access token、設 allowlist,加密房間(E2EE)要另外裝 libolm 與 recovery key。"
date: 2026-12-18
subcategory: "matrix"
human_reviewed: false
upstream_refs:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging/matrix"
tags:
  - "matrix"
  - "integrations"
status: "published"
---

> ⚠️ **待實測**:這篇依官方文件整理(2026-12-18 查證),尚未完整實跑驗證。步驟與設定值來自官方文件;遇到不一致請以官方文件為準並回報本站。

先講這篇能幫你做到什麼。

Matrix 是開放、聯邦式的通訊協定,你可以用 matrix.org 這種公開 homeserver,也可以自己架(Synapse、Conduit、Dendrite 都支援)。把 Hermes 接上之後,它就是一個 Matrix bot:私訊直接聊,房間裡 @mention 它,支援文字、圖片、檔案、語音、影片、討論串,還能進端對端加密(E2EE)房間。

先給你打預防針,Matrix 的卡點跟其他平台不一樣:

1. **homeserver 是你的責任**:自架要自己維護;用公開站要遵守該站政策。bot 帳號、token 都在這台 homeserver 上。
2. **加密房間要額外設定**:E2EE 需要 `libolm` 系統函式庫和 recovery key,沒設好 bot 進加密房間會讀不到訊息。先用未加密房間跑通,再開 E2EE。

| 情境 | 行為 |
|---|---|
| 私訊(DM) | 回覆每一則,不用 @mention;每個 DM 獨立工作階段 |
| 房間 | 預設要 @mention 才回;邀請 bot 會自動加入 |
| 討論串 | 支援 MSC3440;bot 參與過的討論串不用再 mention |

小提醒:成員 2 人以下的房間會被當 DM 處理,繞過房間 allowlist 和 mention 規則;要它當一般房間,加第三個成員。

## 第一步:建立 bot 帳號

三種方式選一:

- **自架 homeserver(推薦)**:Synapse 用 `register_new_matrix_user -c /etc/synapse/homeserver.yaml http://localhost:8008` 建帳號,例如 `hermes`,完整 ID 是 `@hermes:your-server.org`。
- **公開 homeserver**:到 Element Web(app.element.io)註冊一個新帳號,例如 `hermes-bot`。
- **用你自己的帳號**:bot 會以你的身分發言,適合個人助理,但分不清誰說的。

## 第二步:拿 access token

推薦用 token,不要用密碼登入。用 bot 帳號登入 Element,**Settings → Help & About → Advanced** 裡就有 access token,立刻複製存好。也可以用 API:

```bash
curl -X POST https://your-server/_matrix/client/v3/login \
  -H "Content-Type: application/json" \
  -d '{"type":"m.login.password","user":"@hermes:your-server.org","password":"your-password"}'
```

回應裡的 `access_token` 就是。**這個 token 等於 bot 帳號的完整控制權**,不要公開、不要進 Git;外洩時把該帳號所有工作階段登出即可撤銷。

## 第三步:設定 Hermes

跑精靈 `hermes gateway setup` 選 Matrix,或手動填 `~/.hermes/.env`:

```bash
MATRIX_HOMESERVER=https://matrix.example.org
MATRIX_ACCESS_TOKEN=<your-access-token>
MATRIX_ALLOWED_USERS=@alice:matrix.example.org
MATRIX_ALLOWED_ROOMS=!abc123:matrix.example.org
```

兩個 allowlist 都建議設:`MATRIX_ALLOWED_USERS` 沒設,任何能在房間裡碰到 bot 的人都能觸發它;`MATRIX_ALLOWED_ROOMS` 沒設,bot 加入的任何房間都能觸發(DM 豁免房間清單)。房間要用內部 ID(`!` 開頭,Element 房間 Settings → Advanced 查),不是別名(`#` 開頭)。

## 第四步:啟動並測試

```bash
hermes gateway
```

幾秒內應該連上 homeserver 開始同步。私訊 bot 或在它加入的房間 @mention 它測試。指令跟其他平台相同(`/help`、`/model` 等);如果你的 client 把 `/` 保留給本地指令,改用 `!help` 這種寫法。

## 加密房間(E2EE)

要進加密房間,先裝系統函式庫和 E2EE extra:

```bash
sudo apt install libolm-dev        # Debian/Ubuntu;macOS 用 brew install libolm
hermes pm install --extra matrix-e2ee
```

再設模式:

```bash
MATRIX_E2EE_MODE=required
```

三種模式:`off`(預設,不啟用)、`optional`(裝得起來就用,失敗退回未加密)、`required`(失敗就拒絕啟動,不默默降級)。認真用加密房間請選 `required`。

如果 bot 帳號開了 cross-signing(Element 預設),還要給 recovery key,bot 才能在啟動時自我簽署裝置,否則其他 client 可能拒絕跟它分享加密工作階段:

```bash
MATRIX_RECOVERY_KEY=EsT...your-recovery-key
```

在 Element 的 **Settings → Security & Privacy → Encryption** 找。加密金鑰存在 `~/.hermes/platforms/matrix/store/`,**不要刪 crypto.db**:刪了 bot 會失去加密身分,最簡單的復原是重新發一個 access token(新裝置 ID)。

## 常用設定

| 變數 | 說明 |
|---|---|
| `MATRIX_REQUIRE_MENTION` | 房間是否要 @mention(預設 true) |
| `MATRIX_FREE_RESPONSE_ROOMS` | 免 mention 的房間 ID 清單 |
| `MATRIX_AUTO_THREAD` | 自動開討論串回覆(預設 true) |
| `MATRIX_SESSION_SCOPE` | `auto`/`room`/`thread`;多專案房間建議 `room` |
| `MATRIX_HOME_ROOM` | cron/主動訊息投遞房間(或在房間打 `/sethome`) |
| `MATRIX_MAX_MEDIA_BYTES` | 媒體大小上限(預設 100 MB) |
| `MATRIX_ALLOW_ROOM_MENTIONS` | 是否允許 `@room` 通知全房(預設 false) |

## 常見卡點

- **bot 不回話**:沒被邀進房間、你的 ID 不在 `MATRIX_ALLOWED_USERS`、房間不在 `MATRIX_ALLOWED_ROOMS`,或房間訊息沒 @mention 它。
- **連上了但每則都沒反應**:主機時鐘比真實時間快,啟動過濾會把訊息當舊事件丟掉。同步 NTP 後重啟。
- **加密房間讀不到**:E2EE 模式沒開、`libolm` 沒裝,或缺 recovery key 導致裝置未被簽署。
- **bridge 房間訊息迴圈**:Telegram/WhatsApp bridge 的 ghost 使用者用 `MATRIX_IGNORE_USER_PATTERNS='^@telegram_,^@whatsapp_'` 排除。

安全提醒:聯邦房間和不信任的 homeserver 當作不可信輸入,allowlist 收緊,工具型工作優先用私訊或私人房間。
