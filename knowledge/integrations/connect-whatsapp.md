---
title: "新手教學:讓 Hermes 在 WhatsApp 上跟你對話(先看封號風險)"
description: "用 Baileys bridge 把 Hermes 接上 WhatsApp:為什麼要用專用號碼、QR 配對、allowlist 與群組政策設定,以及什麼時候該改用官方 Cloud API。"
date: 2026-12-18
subcategory: "whatsapp"
human_reviewed: false
upstream_refs:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging/whatsapp"
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging/whatsapp-cloud"
tags:
  - "whatsapp"
  - "integrations"
status: "published"
---

> ⚠️ **待實測**:這篇依官方文件整理(2026-12-18 查證),尚未完整實跑驗證。步驟與設定值來自官方文件;遇到不一致請以官方文件為準並回報本站。

## 先講風險:這不是官方 API,號碼可能被限制

Hermes 接 WhatsApp 的預設方式,是內建的 **Baileys bridge**:它模擬一個 WhatsApp Web 工作階段,不是走官方 WhatsApp Business API。好處是不需要 Meta 開發者帳號、不需要公開 URL,掃 QR code 就能配對;代價是官方文件明寫的:**WhatsApp 不正式支援 Business API 以外的第三方 bot,使用第三方 bridge 有一小部分帳號被限制的風險。**

所以開始之前,先做這個決定:

- **用專用號碼,不要用你的私人號碼。**官方文件的第一條降風險建議就是這個。萬一被限制,傷到的是 bot 號碼,不是你用了十年的私人帳號與聯絡人。
- **不要大量群發或垃圾訊息**,維持正常對話型使用。
- **不要主動私訊沒先傳訊息給你的人**,不要把自動化 outbound 當行銷工具。
- 如果這是正式對外營運、不能承擔被限制風險的 bot,請直接跳到文末附錄的 **WhatsApp Business Cloud API**——那是 Meta 官方路徑,沒有封號風險,但要 Meta Business 帳號與公開 webhook。

另外一個營運風險:WhatsApp 會不定期更新 Web 協定,可能暫時讓第三方 bridge 失效。官方文件的處置順序是先更新 Hermes(bridge 相依套件會跟著更新),不要一出問題就急著重新配對,細節見疑難排解的 405 說明。

## 兩種模式,先選一個

| 模式 | 運作方式 | 適合 |
|---|---|---|
| **專用 bot 號碼(推薦)** | 給 bot 一個專屬號碼,大家直接傳訊息給那個號碼 | 體驗乾淨、多人可用、封號風險較低 |
| **個人 self-chat** | 用你自己的 WhatsApp,傳訊息給自己跟 agent 對話 | 快速設定、單人、測試 |

self-chat 雖然方便,但等於把私人號碼押上去,只建議短期測試;長期使用請走專用號碼。

## 前置條件

- **Node.js v20 以上**與 **npm**(bridge 是一個 Node.js 程序)
- **一支裝了 WhatsApp 的手機**(掃 QR code 用)

一般 QR 配對不需要瀏覽器,也不需要舊式 bridge 的 Chromium/Puppeteer。只有帳號被 WhatsApp 要求 passkey 驗證時,才需要另外準備 Chrome 或 Edge(見配對步驟)。

## 第一步:準備專用號碼(bot 模式)

bot 模式需要一個**還沒註冊過 WhatsApp** 的號碼。官方文件列三種取得方式:

| 方式 | 成本 | 注意 |
|---|---|---|
| Google Voice | 免費 | 僅限美國 |
| 預付 SIM 卡 | 一次性約 US$5–15 | 任何電信商都可以;啟用並驗證 WhatsApp 後 SIM 可以收起來,但號碼要保持有效(官方建議每 90 天打一通電話) |
| VoIP 服務 | 免費到每月約 US$5 | 例如 TextNow、TextFree;部分 VoIP 號碼會被 WhatsApp 擋,第一個不行就換一個試 |

台灣讀者實務上多半是預付 SIM 這條路(Google Voice 僅限美國)。拿到號碼後:

1. 在手機安裝 WhatsApp(雙 SIM 的話也可以用 WhatsApp Business app)。
2. 用新號碼註冊 WhatsApp。
3. 下一步執行 `hermes whatsapp`,用這個帳號掃 QR code。

## 第二步:QR 配對

```bash
hermes whatsapp
```

也可以跑 `hermes gateway setup` 選 **WhatsApp**,走同一個引導流程。精靈會:

1. 問你要哪種模式(**bot** 或 **self-chat**)
2. 需要時安裝 bridge 相依套件
3. 在終端機顯示 **QR code**
4. 等你掃描

掃描方式:手機開 WhatsApp → **Settings → Linked Devices** → **Link a Device** → 相機對準終端機的 QR code。配對成功後精靈會確認連線並結束,工作階段自動保存,之後重啟 gateway 不用重掃。

幾個配對細節:

- QR code 顯示亂碼,通常是終端機太窄:至少 60 欄寬、支援 Unicode,或換一個終端機程式。
- QR code 大約每 20 秒刷新;逾時就重跑 `hermes whatsapp`。
- 掃完 QR 後若 WhatsApp 要求 passkey 驗證,改用:

```bash
hermes whatsapp --passkey-browser "/absolute/path/to/browser"
```

把路徑換成你機器上 Chrome 或 Edge 執行檔的實際路徑。設定會開一個暫時的 WhatsApp Web 視窗完成 passkey 請求;若畫面顯示確認碼,先跟手機核對一致才確認。這個流程需要互動式終端機與圖形瀏覽器,headless SSH 或 dashboard 引導不支援;瀏覽器只在配對當下需要,日常傳訊不用。

## 第三步:設定 allowlist 並啟動

在 `~/.hermes/.env` 加入:

```bash
# 必填
WHATSAPP_ENABLED=true
WHATSAPP_MODE=bot                          # "bot" 或 "self-chat"

# 存取控制:填允許傳訊息給 bot 的號碼(國碼開頭、不加 +、不加空格,逗號分隔)
WHATSAPP_ALLOWED_USERS=886912345678
```

台灣號碼就是 `886` 加上去掉開頭 0 的手機號碼,例如 0912-345-678 寫成 `886912345678`。

⚠️ **allowlist 不是裝飾**:沒有 allowlist(或核准的配對)時,gateway 會拒絕所有入站訊息——這是刻意的安全預設,因為這個 bot 有終端機存取權。`WHATSAPP_ALLOWED_USERS=*` 或 `WHATSAPP_ALLOW_ALL_USERS=true` 等於開放給所有人,除非你完全清楚後果,不要這樣設。

還有一個私人號碼必設的選項:預設情況下,陌生人私訊會收到一組配對碼回覆。想讓 bot 對陌生人完全沉默,在 `~/.hermes/config.yaml` 加:

```yaml
whatsapp:
  unauthorized_dm_behavior: ignore
```

設定完啟動 gateway:

```bash
hermes gateway              # 前景執行
hermes gateway install      # 安裝為使用者服務
sudo hermes gateway install --system   # 僅 Linux:開機啟動的系統服務
```

gateway 會自動用保存的工作階段啟動 WhatsApp bridge。用你自己的手機傳一則訊息給 bot 號碼測試。

## 群組:預設完全不回,要另外開

群組不看 DM allowlist,而是由**群組政策**管制。`WHATSAPP_GROUP_POLICY` 預設是 `pairing`,效果是**群組訊息一律不轉給 agent**——把 bot 拉進群組什麼都不會發生,這是正常的。

要讓 bot 在群組回話:

```bash
# 只允許清單內的群組(填群組 JID,格式像 120363001234567890@g.us,逗號分隔)
WHATSAPP_GROUP_POLICY=allowlist
WHATSAPP_GROUP_ALLOWED_USERS=120363001234567890@g.us

# 建議同時打開:群組裡只回 @mention、回覆 bot 的訊息或 / 指令
WHATSAPP_REQUIRE_MENTION=true
```

- `open` 則是 bot 所在的每個群組都放行,只適合 bot 只會進你完全掌控的群組的情況。
- 群組放行後,發訊者仍要通過使用者檢查:有設 `WHATSAPP_ALLOWED_USERS` 時,群組成員必須在名單上(或已配對)才會被處理。
- 預設 bot 會回每一則放行的群組訊息;`WHATSAPP_REQUIRE_MENTION=true` 改成只回 @mention、回覆 bot 或 slash 指令(例如 `/help`)。

## 工作階段安全:那個資料夾等於你的帳號

bridge 的工作階段存在 `~/.hermes/platforms/whatsapp/session`,裡面包含加密金鑰與裝置憑證:

- **不要分享、不要 commit 這個資料夾**——拿到它等於完整接管該 WhatsApp 帳號。
- Hermes 會把目錄設為僅擁有者可存取(`0700`),金鑰檔與 `bridge.log` 為 `0600`;容器或受管安裝請自行確認權限,必要時手動 `chmod 700 ~/.hermes/platforms/whatsapp/session`。
- 懷疑外洩時,到 WhatsApp → Settings → Linked Devices 解除連結裝置。

工作階段壞掉(手機重置、WhatsApp 更新、手動解除連結)時,重跑 `hermes whatsapp` 掃新 QR 即可重新建立;短暫斷線 gateway 會自動重連。

## 日常使用行為

- **語音訊息**:入站語音(.ogg opus)會用你設定的 STT 供應商自動轉文字;出站 TTS 以 MP3 音訊附件送出。
- **串流回覆**:bot 會即時編輯訊息呈現生成進度;長回覆自動以每段 4,096 字元切分依序送出。
- **格式轉換**:Markdown 會自動轉成 WhatsApp 格式(`**粗體**` → `*粗體*`、標題變粗體、連結變 `文字 (網址)`),程式碼區塊原樣保留。
- **回覆前綴**:預設每則回覆帶「☤ **Hermes Agent**」標頭,可用 `WHATSAPP_REPLY_PREFIX` 自訂,設空字串停用。
- **已讀回條**:預設關閉(隱私考量);`WHATSAPP_SEND_READ_RECEIPTS=true` 才會把通過政策檢查的入站訊息標為已讀。
- **引用回覆**:引用先前訊息時,agent 會看到被引用的文字;引用圖片、語音、影片或文件也會附上檔案(限 bridge 快取或本機索引涵蓋的近期訊息)。
- bot 模式還支援原生投票(clarify 多選問題會渲染成單選投票)、位置圖釘等訊息類型,不需額外設定。

## 常用設定速查

| 變數 | 預設 | 說明 |
|---|---|---|
| `WHATSAPP_ENABLED` | — | 啟用 WhatsApp 平台 |
| `WHATSAPP_MODE` | `self-chat` | `bot`(專用號碼)或 `self-chat` |
| `WHATSAPP_ALLOWED_USERS` | — | 允許傳訊息的號碼,逗號分隔,或 `*` 開放所有人 |
| `WHATSAPP_ALLOW_ALL_USERS` | `false` | 允許所有發訊者 |
| `WHATSAPP_DM_POLICY` | `pairing` | 私訊放行政策 |
| `WHATSAPP_GROUP_POLICY` | `pairing` | 群組放行政策:`pairing`、`allowlist` 或 `open` |
| `WHATSAPP_GROUP_ALLOWED_USERS` | — | `allowlist` 模式放行的群組 JID 清單 |
| `WHATSAPP_REQUIRE_MENTION` | `false` | 群組只回 @mention、回覆 bot 或 slash 指令 |
| `WHATSAPP_FREE_RESPONSE_CHATS` | — | 免 mention 要求的群組 JID 清單 |
| `WHATSAPP_REPLY_PREFIX` | `☤ **Hermes Agent**` 標頭 | 每則回覆的前綴;空字串停用 |
| `WHATSAPP_SEND_READ_RECEIPTS` | `false` | 把接受的入站訊息標為已讀(藍勾) |
| `WHATSAPP_MAX_MESSAGE_LENGTH` | `4096` | 每段出站訊息字元數 |
| `WHATSAPP_DEBUG` | `false` | 把原始訊息事件寫進 `bridge.log` |

多數設定在 `config.yaml` 的 `whatsapp:` 區段也有對應鍵(例如 `require_mention`、`reply_prefix`、`send_read_receipts`)。

## 如果 bot 要面對客戶,先做這幾件事

預設值是假設 allowlist 上都是你和你的團隊。如果 bot 號碼要回答客戶(`WHATSAPP_ALLOWED_USERS=*` 或一串客戶號碼),名單上每個人都被同等信任,上線前請先強化:

- 關掉工具進度與中途訊息(`display.platforms.whatsapp.tool_progress: "off"`、`interim_assistant_messages: false`),不然客戶會看到 agent 執行每個工具的過程。
- 設定 home channel 指向你自己的聊天,否則任何人都能用 `/sethome` 接管 cron 與通知投遞。
- 用 `allow_admin_from` / `group_allow_admin_from` 限制誰能跑管理員 slash 指令;傳 `/whoami` 給 bot 可以拿到自己的確切 ID。

## 疑難排解

**QR code 掃不了**
終端機至少 60 欄寬,或換一個終端機;確認掃的是 bot 號碼的 WhatsApp 帳號,不是私人帳號。

**配對中斷,顯示 405**
WhatsApp 拒絕了 bridge 呈現的 WhatsApp Web 版本,不是帳號登出。先重跑 `hermes whatsapp`;反覆出現就 `hermes update` 後再試。**不要因為 405 就刪工作階段重新配對**——gateway 端的 405 會自動退避重試(3 秒到 5 分鐘),等版本來源更新後自行恢復。緊急時可用 `config.yaml` 的 `whatsapp.web_version` 釘住版本,恢復後記得移除。

**傳了訊息完全沒回應**
檢查 `WHATSAPP_ALLOWED_USERS` 是否包含發訊者號碼(國碼開頭、無 `+`、無空格)。需要看原始事件時,設 `WHATSAPP_DEBUG=true` 重啟 gateway,看 `bridge.log`。

**bot 回陌生人配對碼**
設 `whatsapp.unauthorized_dm_behavior: ignore`,讓未授權私訊被靜默忽略。

**群組裡 bot 完全沒反應**
預設群組政策就是不轉發。確認 `WHATSAPP_GROUP_POLICY=allowlist` 且群組 JID 在 `WHATSAPP_GROUP_ALLOWED_USERS` 裡,發訊者本人也在 `WHATSAPP_ALLOWED_USERS` 上;有開 `WHATSAPP_REQUIRE_MENTION` 的話要 @mention 它。

**工作階段沒保存 / 被登出**
確認 `~/.hermes/platforms/whatsapp/session` 存在且可寫;容器環境要掛 persistent volume。長時間不活動 WhatsApp 會解除連結裝置,保持手機開機連網,需要時重跑 `hermes whatsapp` 重新配對。

**bridge.log 出現 Bad MAC / 無法解密**
配對工作階段已無法解密聯絡人訊息。從 dashboard 重新配對或重跑 `hermes whatsapp`;若之後有訊息成功解密,警告會自行消失。

**macOS 說 Node.js 未安裝,但終端機裡 node 正常**
launchd 服務不繼承 shell 的 PATH。重跑 `hermes gateway install` 把目前 PATH 快照進 plist,再 `hermes gateway start`。

---

## 附錄:官方路徑 WhatsApp Business Cloud API

如果你的 bot 是正式營運、要面對客戶,或不想承擔 Baileys 的封號與協定更新風險,官方文件建議改用 Meta 的 **WhatsApp Business Cloud API**。它與 Baileys 的差異:

| | Baileys bridge(本篇) | Cloud API |
|---|---|---|
| 帳號類型 | 個人帳號(專用號碼) | Meta Business 帳號 + 專用商業號碼 |
| 設定方式 | 掃 QR code | Meta app + WABA + token |
| 相依 | Node.js + npm | 純 Python |
| 公開 URL | 不需要 | 需要公開 HTTPS webhook |
| 封號風險 | 有(非官方 API) | 無(官方支援) |
| 群組 | 完整支援 | 僅私訊(v1) |
| 24 小時窗口 | 無限制 | 硬規則:超過 24 小時未互動只能用預先核准的範本訊息 |
| 互動按鈕 | 文字降級 | 原生按鈕(clarify、核准、slash 確認) |
| 正式營運 | 有風險 | 為此設計 |

Cloud API 的代價要先知道:

- 需要 **Meta Business 帳號**與啟用 WhatsApp 的 Meta app,bot 用專用商業號碼,不是私人號碼。
- gateway 需要**公開 HTTPS URL** 讓 Meta 送 webhook(官方推薦 Cloudflare Tunnel)。
- **24 小時客戶服務窗口**:使用者最後一則訊息後 24 小時外,只能送預先核准的範本訊息;Hermes 目前尚未實作範本訊息,所以逾時的 cron 投遞會失敗(Graph 錯誤碼 `131047`)。
- 開發模式下 Meta 限制可傳訊的號碼(最多 5 個測試號碼),要移除限制需通過 App Review。

設定入口是專用精靈:

```bash
hermes whatsapp-cloud
```

精靈會逐步引導每一組憑證並即時驗證(特別是擋下第一名陷阱:把電話號碼貼進 Phone Number ID 欄位——那是 15–17 位數的內部 ID,不是號碼本身)。手動設定時,`~/.hermes/.env` 需要:

```bash
WHATSAPP_CLOUD_PHONE_NUMBER_ID=<15-17 位數 ID,不是電話號碼>
WHATSAPP_CLOUD_ACCESS_TOKEN=<Meta access token,EAA 開頭>
WHATSAPP_CLOUD_APP_SECRET=<32 字元 hex,驗 webhook 簽章;沒設入站會被拒 503>
WHATSAPP_CLOUD_VERIFY_TOKEN=<webhook 握手共用密鑰,精靈自動產生>
WHATSAPP_CLOUD_ALLOWED_USERS=886912345678   # 國碼開頭、無 + / 空格 / 連字號
```

webhook 預設監聽埠 `8090`、路徑 `/whatsapp/webhook`;臨時 access token 24 小時就過期,正式環境要用 System User 永久 token。沒有 allowlist 時所有入站訊息都會被拒,跟 Baileys 版同樣是安全預設。

兩個 adapter 也可以同時啟用,各綁不同號碼。個人專案與快速測試用 Baileys;面對客戶的正式 bot 用 Cloud API——這是官方文件給的選擇原則。
