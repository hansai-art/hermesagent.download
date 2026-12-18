---
title: "新手教學:讓 Hermes 在 Signal 上跟你對話"
description: "Signal 沒有 bot API,要靠 signal-cli 連結裝置:先分清用自己號碼還是專用號碼,裝好 Java 與 signal-cli、連結、跑 daemon,再接上 Hermes 並設 allowlist。"
date: 2026-12-18
subcategory: "signal"
human_reviewed: false
upstream_refs:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging/signal"
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging"
tags:
  - "signal"
  - "integrations"
status: "published"
---

> ⚠️ **待實測**:這篇依官方文件整理(2026-12-18 查證),尚未完整實跑驗證。步驟與設定值來自官方文件;遇到不一致請以官方文件為準並回報本站。

先講這篇能幫你做到什麼。

把 Hermes 接上 Signal 之後,你可以在 Signal 私訊裡直接跟它聊天,圖片、語音、檔案都能互傳,回覆還支援 Signal 原生格式(粗體、斜體、程式碼)與引用回覆。Signal 是主流通訊軟體裡隱私取向最強的:預設端對端加密、協定開源、收集的中繼資料最少,適合對安全敏感的工作流。

先給你打個預防針:**Signal 沒有官方 bot API**,Hermes 是透過外部工具 **signal-cli** 以「連結裝置」身分接進你的 Signal 帳號——就像 WhatsApp Web,手機是主裝置,跑 signal-cli 的電腦是次要裝置。這帶來兩個先想清楚的決定:

1. **用自己的號碼,還是專用號碼?** 用自己的號碼最省事,還能用 Signal 的「Note to Self」(傳訊息給自己)跟 Hermes 對話;但連結裝置能讀到你帳號的訊息,這台電腦的權限等同你的 Signal。給團隊或對外服務,建議用專用號碼註冊一個 bot 帳號,權限與私人對話分開。
2. **signal-cli 的工作階段資料等同密碼**:它放在 `~/.local/share/signal-cli/`,裡面是帳號憑證,備份與權限都要比照密碼保護。

另外,加密保護的是傳輸過程;訊息在 Hermes 主機上是解密後處理的,模型與工具的隱私取決於你自己的設定,不是接了 Signal 就全程私密。

## 整體架構:兩個程序,缺一不可

```text
Signal 手機(主裝置)
        │ 連結裝置
signal-cli daemon(HTTP 模式,127.0.0.1:8080)
        │ SSE 收訊息 / JSON-RPC 回覆
Hermes gateway
```

signal-cli 是 Java 程式,需要 **Java 17+**;Hermes 這邊不需要額外 Python 套件(adapter 用既有的 `httpx`)。兩個程序都要常駐:daemon 掛了 Hermes 就收不到訊息,排查時先分清是哪一邊的問題。

## 第一步:安裝 signal-cli

```bash
# macOS
brew install signal-cli

# Linux(下載最新 release)
VERSION=$(curl -Ls -o /dev/null -w %{url_effective} \
  https://github.com/AsamK/signal-cli/releases/latest | sed 's/^.*\/v//')
curl -L -O "https://github.com/AsamK/signal-cli/releases/download/v${VERSION}/signal-cli-${VERSION}.tar.gz"
sudo tar xf "signal-cli-${VERSION}.tar.gz" -C /opt
sudo ln -sf "/opt/signal-cli-${VERSION}/bin/signal-cli" /usr/local/bin/
```

注意:signal-cli **不在 apt 或 snap 套件庫裡**,Linux 版是直接從 GitHub releases 下載。版本太舊時 Hermes 會退回純文字傳送並在 log 警告一次,保持 signal-cli 更新也能避開 Signal 伺服器變更造成的失效。

## 第二步:連結裝置

```bash
signal-cli link -n "HermesAgent"
```

這會產生連結 URI(顯示 QR code 或連結)。接著在手機上:

1. 開 **Signal**
2. **Settings → Linked Devices**
3. 點 **Link New Device**
4. 掃 QR code 或輸入 URI

連結完成後,這台電腦就是你帳號的一個次要裝置。之後想撤銷,在手機的 Linked Devices 清單裡移除即可。

## 第三步:啟動 daemon 並驗證

```bash
# 把 +1234567890 換成你的 Signal 號碼(E.164 格式:+國碼+號碼)
signal-cli --account +1234567890 daemon --http 127.0.0.1:8080
```

保持它在背景運行(systemd、tmux、screen 或做成服務都可以)。另開終端機驗證:

```bash
curl http://127.0.0.1:8080/api/v1/check
# 應回傳:{"versions":{"signal-cli":...}}
```

daemon 只綁 `127.0.0.1`(本機),不要為了方便改綁公開介面——這個 HTTP 入口等同你的 Signal 帳號操作權。

## 第四步:設定 Hermes

最簡單是互動式精靈:

```bash
hermes gateway setup
```

選 **Signal**,精靈會檢查 signal-cli 是否安裝、問 HTTP URL(預設 `http://127.0.0.1:8080`)、測試連線、問帳號號碼,並設定允許使用者與存取政策。

手動設定則在 `~/.hermes/.env` 加:

```bash
# 必填
SIGNAL_HTTP_URL=http://127.0.0.1:8080
SIGNAL_ACCOUNT=+1234567890

# 安全(建議):逗號分隔的 E.164 號碼或 UUID
SIGNAL_ALLOWED_USERS=+1234567890,+0987654321

# 選填
SIGNAL_GROUP_ALLOWED_USERS=groupId1,groupId2     # 啟用群組(省略=停用,* =全部)
SIGNAL_HOME_CHANNEL=+1234567890                  # cron 預設投遞目標
SIGNAL_REQUIRE_MENTION=false                     # true=群組裡只回 @mention 的訊息
SIGNAL_REACTIONS=true                            # false=不在入站訊息加 👀/結果反應
SIGNAL_IGNORE_STORIES=true                       # false=也處理 Signal story 訊息
```

然後啟動 gateway:

```bash
hermes gateway              # 前景
hermes gateway install      # 安裝為使用者服務
sudo hermes gateway install --system   # Linux 限定:開機系統服務
```

## 誰能跟它說話:allowlist 與群組

私訊存取跟其他 Hermes 平台同一套邏輯:

1. **設了 `SIGNAL_ALLOWED_USERS`** → 只有名單上的人能傳
2. **沒設 allowlist** → 陌生人收到 DM 配對碼,你用 `hermes pairing approve signal CODE` 核准
3. **`SIGNAL_ALLOW_ALL_USERS=true`** → 任何人都能傳(謹慎使用)

群組由 `SIGNAL_GROUP_ALLOWED_USERS` 控制:

| 設定 | 行為 |
|---|---|
| 未設定(預設) | 忽略所有群組訊息,只回私訊 |
| 填群組 ID | 只監看列出的群組 |
| `*` | 任何它在的群組都回 |

允許的群組裡預設每則都回;設 `SIGNAL_REQUIRE_MENTION=true` 改成只回 @mention 它的訊息。建議維持群組停用,真的需要再逐一 allowlist 你信任的群組。

## 用自己號碼的玩法:Note to Self

用自己號碼連結時,可以用 Signal 的「Note to Self」跟 Hermes 對話:從手機傳訊息給自己,signal-cli 收到後 Hermes 在同一個對話回覆,不需要額外設定(`SIGNAL_ACCOUNT` 與你的號碼一致即可)。adapter 有 echo 保護,bot 自己的回覆不會觸發無限迴圈。

## 附件與訊息限制

- **入站**:圖片(PNG/JPEG/GIF/WebP)、音訊(MP3/OGG/WAV/M4A,語音訊息在設定 Whisper 時會轉錄)、文件(PDF/ZIP 等)
- **出站**:圖片、語音、影片(MP4)、文件都以 Signal 原生附件傳送;Signal 協定不區分語音訊息與檔案附件
- **附件上限 100 MB**(雙向);Signal 伺服器會對附件上傳限流,adapter 會把多圖分批(每批 32)並節流
- **單則訊息上限 8,000 字元**:超長回覆自動切成編號分段(`(1/3)`、`(2/3)`…),原生格式在分段邊界保持
- **不能編輯已送出的訊息**:所以 Signal 上不顯示工具進度泡泡,即使開了 `/verbose`;要看即時工具活動請用 CLI 或支援編輯訊息的平台
- 處理中會送 typing indicator,每 8 秒刷新;電話號碼在 log 中自動遮罩

連線方面 adapter 會監控 SSE 連線,斷線自動重連(指數退避 2 秒→60 秒),120 秒無活動會 ping signal-cli 確認。

## 疑難排解

| 問題 | 解法 |
|---|---|
| 設定時「Cannot reach signal-cli」 | 確認 daemon 在跑:`signal-cli --account +你的號碼 daemon --http 127.0.0.1:8080` |
| 收不到訊息 | 確認 `SIGNAL_ALLOWED_USERS` 含寄件者號碼,E.164 格式(帶 `+` 前綴) |
| 「signal-cli not found on PATH」 | 安裝 signal-cli 並確認在 PATH,或用 Docker |
| 連線一直掉 | 看 signal-cli log;確認 Java 17+ 已安裝 |
| 群組訊息被忽略 | 設定 `SIGNAL_GROUP_ALLOWED_USERS` 填群組 ID,或 `*` 允許全部 |
| bot 誰都不回 | 設定 `SIGNAL_ALLOWED_USERS`、用 DM 配對,或明確允許全部使用者 |
| 訊息重複 | 確認只有一個 signal-cli 實例在監聽你的號碼 |
| SSH loopback tunnel 被拒 | 本地轉發、遠端監聽與 `SIGNAL_HTTP_URL` 用同一個明確埠(例如三處都 18080);signal-cli 0.14.4 會驗證 HTTP authority 埠與 daemon 監聽埠一致,不要改 Host header 或放寬綁定位址 |

## 安全提醒

- **一定要設定存取控制**:bot 預設有終端機存取權,沒有 allowlist 或 DM 配對時 gateway 會拒絕所有入站訊息,這是刻意的安全預設
- `~/.local/share/signal-cli/` 的工作階段資料含帳號憑證,比照密碼保護
- 群組維持停用,除非真的需要;要開就只 allowlist 信任的群組
- 電話號碼在所有 log 輸出中自動遮罩
