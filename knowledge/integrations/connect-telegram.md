---
title: "新手教學:讓 Hermes 在 Telegram 上跟你對話"
description: "在手機上打一句話,你的 agent 就在遠端幫你做事再回你。現在最快可以用 QR code 建立 bot;手動接法也只要五步,大約十分鐘。最容易卡住的「授權自己」那一步,這篇會手把手帶你走。"
date: 2026-12-18
subcategory: "telegram"
human_reviewed: false
upstream_refs:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging/telegram"
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging"
  - "https://hermes-agent.nousresearch.com/docs/guides/migrate-from-openclaw"
tags:
  - "telegram"
  - "integrations"
status: "published"
---

> ⚠️ **待實測**:這篇依官方文件刷新(2026-12-18 查證),尚未完整實跑驗證。步驟與設定值來自官方文件;遇到不一致請以官方文件為準並回報本站。

先講這篇能幫你做到什麼。

把 Hermes 接上 Telegram 之後,你就能在手機上直接打字給它,也可以傳語音訊息(會自動轉成文字)、圖片和檔案附件,還能讓它在群組裡工作、把排程任務的結果送回 Telegram。它會在遠端(也就是你電腦或伺服器那一端)把事情做完,再把結果回傳給你。就像多了一個隨傳隨到的小助手。這也是最多人用的接法[^1]。

這裡先解釋一個一直會用到的詞:**agent**,你可以想成「一個會幫你辦事的程式助手」。下面講的 bot(機器人),就是這個 agent 在 Telegram 上的化身。

先給你打個預防針:**最容易卡住的不是技術,是「授權」這一步**。Hermes 一開始會拒絕所有人跟它講話,這是故意的(為了安全)。所以你得先親手把自己加進一份「允許名單」,不然連你自己傳訊息,它也只會回你未授權或一組配對碼,不會真的幫你做事。這篇會特別把那一步講清楚,你照著做就不會踩坑。

## 最快路徑:用 QR code 建立 bot

如果你已經有 Hermes 的 dashboard(儀表板)或桌面版 app,現在有比手動申請更快的接法:打開 **Messaging → Telegram**,點 **Create with QR**,用 Telegram 掃描 QR code(或點開連結)。Hermes 會幫你建立 bot、偵測你的 Telegram 使用者 ID、把 `TELEGRAM_BOT_TOKEN` 和 `TELEGRAM_ALLOWED_USERS` 寫進 agent 的 `.env`,並重新啟動 gateway[^1]。

想自己建立 bot、或你沒有 dashboard / 桌面版,就照下面的手動五步走,大約十分鐘。

> **Hermes Cloud 使用者注意**:如果你的 instance 開了 Team Gateway,Telegram 會走共用的 Hermes bot,Telegram 卡片會顯示 **Via Team Gateway** 而不是 **Create with QR**,要改用 **Link Telegram** 的連結流程,而且 gateway 必須正在運行那個按鈕才有效[^1]。這種情況不用照下面手動建立自己的 bot。

## 第一步:跟 BotFather 要一把「鑰匙」(token)

在 Telegram 裡,所有機器人都要先跟一個官方帳號 @BotFather 申請才能生出來[^1]。它就像是發機器人身分證的櫃檯。

跟著做:

1. 在 Telegram 上方搜尋 **@BotFather**(或直接開這個網址 `t.me/BotFather`)
2. 傳一則訊息給它:`/newbot`
3. 幫你的機器人取一個顯示名稱(就是別人看到的名字,例如「Hermes Agent」)
4. 再取一個 username(帳號名),規定要獨一無二、而且用 `bot` 結尾(例如 `my_hermes_bot`)
5. 弄完之後,BotFather 會回你一串亂碼,長得像這樣:`123456789:ABCdefGHIjklMNOpqrSTUvwxYZ`[^1]

這串亂碼叫做 **token**。你可以把它想成「你這個 bot 的鑰匙」或「密碼」。

⚠️ **這把鑰匙非常重要,一定要收好**:任何人只要拿到它,就能冒充你、控制你的 bot。所以千萬不要把它貼到公開的地方(例如聊天群組、論壇、GitHub)。如果不小心外洩,馬上回 BotFather 用 `/revoke` 撤銷它[^1]。

可選的小美化:回 BotFather 用 `/setdescription` 設定「這個 bot 能做什麼」的說明、`/setabouttext` 設定個人頁簡介、`/setuserpic` 上傳頭像。指令選單(聊天裡的 `/` 按鈕)Hermes 啟動 gateway 時會自動註冊,不用自己用 `/setcommands` 一個個填[^1]。

## 第二步:先找出自己的 Telegram ID

這步以前排在設定後面,很多人填到一半才發現不知道 ID 是什麼。先把它找出來,後面就順了。

Hermes 用「數字 ID」控制誰能跟 bot 講話,不是用 `@username`(帳號名可以改,數字 ID 不會變)。每個 Telegram 使用者都有一組專屬的數字編號,就像身分證字號,長得像 `123456789`[^1]。

找出自己 ID 的方法很簡單:在 Telegram 搜尋 **@userinfobot**,傳任何一句話給它,它馬上會回你一串數字,那就是你的 ID。@userinfobot 沒反應的話,也可以改問 **@get_id_bot**[^1]。把這串數字記下來,下一步要用。

## 第三步:把自己加進允許名單,並告訴 Hermes 那把鑰匙(最容易卡的一步!)

這步最重要,請看仔細。

Hermes 有一層叫 **gateway(閘道,就是負責讓 bot 收訊息、發訊息的那一層)**。它**一開始會拒絕所有人**,這是故意設計成這樣的,為了安全[^1][^2]。意思是:就算是你本人,只要沒被加進允許名單,它就不會幫你做事——它可能會回你「未授權」,或給你一組一次性的配對碼(見本節最後)。

最簡單的做法是用「互動式設定」。你只要下一行指令,它就會一步步問你、帶你填好 token 和允許的使用者[^1]。

先解釋一下:下面框框裡的東西是**指令**,要打在「終端機」裡。終端機就是那個黑黑的、可以打字下命令給電腦的視窗(在 Mac 叫「終端機 Terminal」,在 Windows 常用的是 PowerShell)。

```bash
hermes gateway setup
```

按 Enter 之後,畫面會跳出一個選單。選 Telegram,把第一步的 token 貼上去,再填入第二步找到的你的數字 ID。

**如果你比較想自己手動設定**,也可以。做法是打開一個叫 `~/.hermes/.env` 的檔案來編輯。

這裡解釋兩個名詞。`~` 是一個代號,代表「你的家目錄」(也就是你自己的使用者資料夾)。副檔名是 `.env` 的檔案,是專門用來存「設定值」的地方,裡面一行寫一個設定。在裡面填上這兩行:

```text
TELEGRAM_BOT_TOKEN=<你的 bot token>
TELEGRAM_ALLOWED_USERS=123456789
```

第一行 `TELEGRAM_BOT_TOKEN` 放的就是你的鑰匙。第二行 `TELEGRAM_ALLOWED_USERS` 放的是「允許跟 bot 講話的人的 ID」。如果要允許好幾個人,ID 之間用逗號隔開就行[^1]。

如果這一步漏掉,你會遇到的狀況是:「bot 明明上線了,可是不管我傳什麼它都不理我,或只回我一組配對碼」。這時候**它沒有壞,只是不認得你**。把 ID 加進去就好了。

**另一種授權方式:DM 配對。** 沒有預先填 allowlist 的人私訊 bot 時,會收到一組一次性配對碼;你(管理者)在終端機核准它,對方就進來了,不用重啟 gateway:

```bash
hermes pairing approve telegram <配對碼>
hermes pairing list                # 看待核准與已核准名單
hermes pairing revoke telegram <使用者 ID>   # 取消某人的授權
```

配對碼 1 小時後過期,而且有速率限制,不是誰都能亂猜[^2]。自己一個人用,直接填 `TELEGRAM_ALLOWED_USERS` 就好;要開放給家人或團隊成員,配對比較省事。

⚠️ **不要為了省事就把門全開**:`GATEWAY_ALLOW_ALL_USERS=true` 會讓任何找到你 bot 的人都能用它,而這個 bot 有終端機存取權。官方文件直接警告不要這樣設[^2]。

## 第四步:把 bot 開起來(開 gateway)

設定都填好了,現在下這行指令,把剛剛講的那層 gateway 開起來:

```bash
hermes gateway
```

順利的話,你的 bot 幾秒鐘之內就會上線[^1]。

> **想讓它一直開著、不要一關電腦就斷?** 先講清楚:`hermes gateway` 是「前景執行」,它會一直佔用你這個終端機視窗;你一旦把視窗關掉,bot 就跟著停了。
>
> 想讓它長時間掛在背景、重開機後也自己回來,官方做法是把它裝成系統服務:
>
> ```bash
> hermes gateway install   # Linux 裝 systemd 使用者服務,macOS 裝 launchd 服務
> hermes gateway start     # 啟動服務
> hermes gateway status    # 看它現在跑得如何
> ```
>
> Linux 伺服器想在開機時就啟動(不用等人登入),可以用 `sudo hermes gateway install --system` 裝成系統級服務[^2]。
>
> **WSL 使用者特別注意**:在 WSL(在 Windows 裡跑 Linux 的那套東西)裡,systemd 的支援不太可靠,而且 WSL 的虛擬機沒人在用時會自己睡著,服務跟著停。這種環境官方建議用前景模式,搭配 **tmux**(一個能讓程式在你關掉視窗後還在背景繼續活著的小工具):`tmux new -s hermes 'hermes gateway run'`。詳細做法看 [WSL2 教學](/install/wsl2/) 和 [Telegram 常見坑](/troubleshoot/telegram/)。

## 第五步:測測看成功了沒

打開 Telegram,傳一句話給你剛做好的 bot,例如「你好」。也可以傳一則語音訊息,它應該會自動轉成文字再回答你[^1]。

**怎麼算成功**:它有回你話,就成功了。

**如果它沒反應**,先別緊張。依序檢查這幾件事:

- **它回你「未授權」或配對碼** → 你的數字 ID 沒正確填進 `TELEGRAM_ALLOWED_USERS`,回到第三步;或用 `hermes pairing approve telegram <配對碼>` 核准自己[^1][^2]
- **完全沒回應** → 先確認 gateway 確實有在跑(`hermes gateway status`),再看紀錄檔查連線狀況。macOS 看 `~/.hermes/logs/gateway.log`,Linux 用 systemd 服務的話看 `journalctl --user -u hermes-gateway -f`[^2]
- **紀錄出現 `Telegram polling conflict`(409)** → 同一把 token 被另一個 gateway 同時在用(例如另一台機器、或忘了關的舊程序)。Telegram 不允許同一把 token 同時被兩個地方輪詢;把另一邊停掉,再 `hermes gateway restart`。記住:一個 agent 一把 token,不要共用[^1]
- **token 失效或被撤銷** → 回 BotFather 用 `/revoke` 後再 `/token`(或重新 `/newbot`)拿新的,並更新 `.env` 裡的 `TELEGRAM_BOT_TOKEN`[^1]

## 想在「群組」裡用它?

如果你想把 bot 拉進一個 Telegram 群組、讓群裡的人都能用它,要先搞懂 Telegram 的「隱私模式」(privacy mode)。它**預設是開著的**,也是群組裡最常見的卡點[^1]:

- **隱私模式開著**:bot 在群組裡只看得到 `/` 開頭的指令、直接回覆它訊息的內容、系統訊息(有人加入/離開、置頂等),以及它當管理員的頻道訊息。一般聊天它根本收不到。
- **隱私模式關掉**:bot 才收得到群組裡的每一則訊息。

兩個做法,選一個:

1. **關掉隱私模式**:傳訊息給 @BotFather → `/mybots` → 選你的 bot → **Bot Settings → Group Privacy → Turn off**。改完之後,**必須把 bot 從群組移除、再重新加回去**,新設定才會生效(Telegram 會把舊狀態記住)[^1]。
2. **把 bot 升為群組管理員**:管理員 bot 不管隱私模式開關都收得到所有訊息,不用動全域設定[^1]。

這兩步只要漏做,bot 在群組裡就會收不到訊息、像個木頭人。

另外三件群組專屬的事:

- **授權照樣適用**:群組裡也只有 `TELEGRAM_ALLOWED_USERS` 名單上的人叫得動它。想讓「某個人只能在群組用、不能私訊」,把他的 ID 放 `TELEGRAM_GROUP_ALLOWED_USERS`;想讓「整個群組的成員都能用」,把群組的 chat ID(負數,例如 `-1001234567890`)放 `TELEGRAM_GROUP_ALLOWED_CHATS`。注意:舊寫法把 chat ID 塞進 `TELEGRAM_GROUP_ALLOWED_USERS` 還能用,但已被標記為淘汰,新設定請用 `TELEGRAM_GROUP_ALLOWED_CHATS`[^1]。
- **建議只在被叫到時回話**:在 `~/.hermes/config.yaml` 設定 `telegram.require_mention: true`,bot 就只回覆 @mention 它、回覆它訊息、`/指令@botname`,或符合你自訂喚醒詞(`mention_patterns`)的訊息,不會插嘴一般聊天[^1]。
- **群組裡有多個 Hermes bot 時**:每個 agent 要用自己的一把 token;預設開啟的 `exclusive_bot_mentions` 會讓訊息只被 @ 到的那個 bot 處理,其他 bot 不會搶答[^1]。

## 常用設定速查

完整清單看官方文件,這裡只列新手最會用到的:

| 變數 / 設定 | 說明 |
|---|---|
| `TELEGRAM_ALLOWED_USERS` | 允許互動的數字 ID,逗號分隔;私訊與群組都適用 |
| `TELEGRAM_GROUP_ALLOWED_USERS` | 只在群組/論壇能叫動 bot 的人(不給私訊權限) |
| `TELEGRAM_GROUP_ALLOWED_CHATS` | 整個群組授權,填負數 chat ID,成員都能用 |
| `TELEGRAM_HOME_CHANNEL` | 主動訊息(cron 排程結果、提醒)要送去的 chat;也可以在該聊天裡傳 `/sethome` 直接設定。群組 ID 是負數,個人私訊的 chat ID 就是你的使用者 ID |
| `telegram.require_mention`(config.yaml) | 群組裡要不要 @mention 才回,建議 `true` |
| `TELEGRAM_REACTIONS` | 處理中用 emoji 表情回應(👀 開始、👍 成功、👎 錯誤);**預設關閉**,要 `true` 才開 |
| `TELEGRAM_PROXY` | Telegram 連不上、需要走代理時填,例如 `socks5://127.0.0.1:1080`;沒設會自動用系統的 `HTTPS_PROXY` 等變數 |

三個行為提醒:

- **gateway 關著的時候傳的訊息不會消失**:它們會在 Telegram 的佇列裡等最多 24 小時,gateway 一啟動就依序回答。不想補答舊訊息的人可以在 config 設定 `drop_pending_on_cold_boot: true` 丟棄積壓[^1]。
- **檔案有 20 MB 上限**:Telegram 公開 Bot API 限制下載 20 MB,更大的語音、影片或文件會被拒絕並回覆太大。真的需要傳大檔,官方文件有自架 local Bot API server 把上限拉到 2 GB 的進階做法[^1]。
- **語音回覆變成檔案而不是語音泡泡**:多半是缺 ffmpeg(Edge TTS 需要它轉格式),裝起來就好[^1]。

## 常見問題

### 為什麼指令選單裡的功能(skill)少了幾個?

Hermes 啟動時會自動註冊指令選單,但為了讓 Telegram 穩定接受,**預設上限是 60 個指令**(Telegram 本身上限 100 個,Hermes 允許設定 1–100)。超過的部分不會出現在 `/` 選單裡,但指令本身還在:用 `/help <頁碼>`(例如 `/help 2`)看完整清單,或在 config 的 `platforms.telegram.extra.command_menu` 裡用 `priority` 指定哪些指令一定要優先顯示[^1]。

另一個找指令的方法是 Telegram 的 inline mode:先到 BotFather 用 `/setinline` 開啟,之後在任何聊天輸入 `@你的bot名稱 關鍵字`,就會出現可搜尋的完整指令清單,不受選單上限影響。查詢結果只會給通過 allowlist 的人,陌生人看到的是空清單[^1]。

### 我從 OpenClaw 搬過來,授權名單要重設嗎?

不用。現在的搬家指令是 `hermes migrate openclaw`(它會在需要時自動安裝官方 `agent-importers` plugin,先預覽、確認後才動手)。Telegram 的允許名單會從 OpenClaw 的 `credentials/telegram-default-allowFrom.json` 搬成 `TELEGRAM_ALLOWED_USERS`;token 屬於秘密,預設不搬,要加 `--migrate-secrets` 才會連 `TELEGRAM_BOT_TOKEN` 一起搬。搬完還是建議你自己再確認一次比較保險,詳見 [遷移指南](/migrate/migrate-from-openclaw/)[^3]。

### 可以同時接好幾個聊天平台嗎?

可以。Hermes 的 gateway 支援 20 多個訊息平台,Telegram 只是其中一個,而且是同一個 gateway 程序同時連所有平台,你可以同時接好幾個[^2]。

### bot 上線了,但完全不回我?

先分清楚是哪一種:回你「未授權」或配對碼,是允許名單問題(第三步);私訊正常、群組不回,是隱私模式或 mention 設定問題(群組那一節);完全沒反應,先確認 gateway 有在跑,再看紀錄檔有沒有 polling conflict 或 token 錯誤(第五步)。

### 有沒有更進階的玩法?

有,官方文件都寫了,這篇先不展開:私訊裡用 `/topic` 開多個獨立對話主題、webhook 模式(部署在雲端、想讓機器閒置時睡覺時用,設定 `TELEGRAM_WEBHOOK_URL` 時**必須**同時設 `TELEGRAM_WEBHOOK_SECRET`,不然 gateway 拒絕啟動)、bot 上線狀態顯示(`status_indicator`)、管理員/一般使用者的指令權限分級等。需要時直接看官方 Telegram 文件[^1]。

## 接下來可以看什麼

- 想讓 gateway 一直掛著、或遇到斷線問題 → [Telegram 常見坑與解法](/troubleshoot/telegram/)
- WSL 使用者要怎麼讓它常駐 → [WSL2 完整教學](/install/wsl2/)
- 想讓 agent 用上外部工具 → [接上你的第一個 MCP](/integrations/connect-first-mcp/)

[^1]: Nous Research, Telegram:https://hermes-agent.nousresearch.com/docs/user-guide/messaging/telegram (2026-12-18 存取)。含 Create with QR 與 Team Gateway、BotFather 建立流程與 `/revoke`、數字 ID 查詢(@userinfobot / @get_id_bot)、`hermes gateway setup` 與 `TELEGRAM_BOT_TOKEN` / `TELEGRAM_ALLOWED_USERS` 設定、隱私模式與群組授權(`TELEGRAM_GROUP_ALLOWED_USERS` / `TELEGRAM_GROUP_ALLOWED_CHATS`)、`require_mention`、指令選單上限 60 與 inline mode、離線訊息佇列 24 小時、20 MB 檔案上限、polling conflict 排解
[^2]: Nous Research, Messaging Gateway:https://hermes-agent.nousresearch.com/docs/user-guide/messaging (2026-12-18 存取)。含預設拒絕未授權使用者、DM 配對(`hermes pairing approve`、配對碼 1 小時過期)、`GATEWAY_ALLOW_ALL_USERS` 警告、`hermes gateway install` 系統服務、紀錄檔位置、20 多個訊息平台
[^3]: Nous Research, Migrate from OpenClaw:https://hermes-agent.nousresearch.com/docs/guides/migrate-from-openclaw (2026-12-18 存取)。含 `hermes migrate openclaw` / `agent-importers` plugin、Telegram allowlist 與 token 的搬移對應、`--migrate-secrets` 才搬秘密
