---
title: "新手教學:讓 Hermes 用 Email 跟你對話"
description: "給 Hermes 一個專用信箱,用標準 IMAP/SMTP 收信回信:先備好應用程式密碼與 allowlist,再搞懂 EMAIL_AUTHSERV_ID 為什麼沒設就全部被丟掉。"
date: 2026-12-18
subcategory: "email"
human_reviewed: false
upstream_refs:
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging/email"
  - "https://hermes-agent.nousresearch.com/docs/user-guide/messaging"
tags:
  - "email"
  - "integrations"
status: "published"
---

> ⚠️ **待實測**:這篇依官方文件整理(2026-12-18 查證),尚未完整實跑驗證。步驟與設定值來自官方文件;遇到不一致請以官方文件為準並回報本站。

先講這篇能幫你做到什麼。

給 Hermes 一個專用 email 地址,你寄信給它,它就在同一串信件裡回覆,不需要特殊用戶端或 bot API。Gmail、Outlook、Yahoo、Fastmail,或任何支援 IMAP/SMTP 的服務都可以。這個 Email gateway adapter 用的是 Python 內建的 `imaplib`、`smtplib`、`email` 模組,不用另外裝套件。

先分清楚一個容易混淆的點:這篇是「**用 email 跟 Hermes 聊天**」的 gateway adapter;另一個內建的 Himalaya email skill 是讓 agent 在終端機裡操作信箱(查信、寄信、整理),需要外部 `himalaya` CLI。兩個可以同時跑,官方建議用不同帳號。

先給你打個預防針:**Email 接法最容易卡住的不是 IMAP 連不上,是寄件者驗證**。Hermes 只處理寄件網域通過驗證(DMARC,或對齊的 SPF/DKIM)的信,而且你必須設定 `EMAIL_AUTHSERV_ID`,告訴它信任哪一台收信伺服器蓋的 `Authentication-Results` 章;沒設的話,需要驗證的信會**全部被丟掉**,log 只講一次原因。Gmail 的值是 `mx.google.com`,這一步在下面設定時會一起做。

## 安全前提:專用信箱 + allowlist,缺一不可

- **專用帳號**:不要用你的個人信箱。agent 會把密碼存在 `.env`,並擁有該信箱的完整 IMAP 存取權。
- **allowlist**:設定 `EMAIL_ALLOWED_USERS` 只接受你列的寄件地址。沒設 allowlist 時,未知寄件者會被靜默忽略;`EMAIL_ALLOW_ALL_USERS=true` 則是誰寄都收,官方不建議——知道地址的人都能下指令,而 agent 預設有終端機存取權。
- **應用程式密碼**:Gmail 等開了兩步驟驗證的服務,要用應用程式密碼,不是帳號密碼。

## 第一步:準備專用信箱

1. 建一個專給 Hermes 的 email 帳號,並啟用 IMAP。
2. 依服務商產生應用程式密碼:
   - **Gmail**:先開啟 Google 帳號的兩步驟驗證,再到「應用程式密碼」頁面建立一組(選 Mail 或 Other),複製那 16 個字元的密碼。IMAP host 是 `imap.gmail.com`,SMTP host 是 `smtp.gmail.com`。
   - **Outlook / Microsoft 365**:到安全性設定開啟兩步驟驗證,在「其他安全性選項」建立應用程式密碼。IMAP host 是 `outlook.office365.com`,SMTP host 是 `smtp.office365.com`。
   - **其他服務**:查服務商文件確認 IMAP/SMTP host 與埠(通常 IMAP 993 SSL、SMTP 587 STARTTLS),以及是否需要應用程式密碼。

## 第二步:把設定交給 Hermes

最簡單是互動式設定:

```bash
hermes gateway setup
```

選 **Email**,它會依序問 email 地址、密碼、IMAP/SMTP host 與允許的寄件者。

或手動在 `~/.hermes/.env` 加入(以 Gmail 為例):

```bash
# 必填
EMAIL_ADDRESS=hermes@gmail.com
EMAIL_PASSWORD=你的應用程式密碼
EMAIL_IMAP_HOST=imap.gmail.com
EMAIL_SMTP_HOST=smtp.gmail.com

# 安全(強烈建議)
EMAIL_ALLOWED_USERS=your@email.com,colleague@work.com

# 必填:你的收信伺服器在最上方 Authentication-Results 標頭寫的
# authserv-id(Gmail 是 mx.google.com)。沒設的話,需要驗證
# 寄件者的信會全部被丟掉。
EMAIL_AUTHSERV_ID=mx.google.com

# 選填
EMAIL_IMAP_PORT=993                    # 預設 993(IMAP SSL)
EMAIL_SMTP_PORT=587                    # 預設 587(SMTP STARTTLS)
EMAIL_POLL_INTERVAL=15                 # 檢查收件匣的間隔秒數(預設 15)
EMAIL_HOME_ADDRESS=your@email.com      # cron 排程訊息的預設寄送對象
```

`EMAIL_AUTHSERV_ID` 怎麼找:打開一封你伺服器送達的信,看原始內容(show original),找**最上方**的 `Authentication-Results` 標頭,取第一個 `;` 前面的那個值。Gmail 就是 `mx.google.com`。

## 第三步:啟動 gateway

```bash
hermes gateway              # 前景執行
hermes gateway install      # 安裝成使用者服務常駐
```

啟動時 adapter 會:測試 IMAP 與 SMTP 連線、把收件匣既有信件全部標記為已讀(只處理新信,不會回舊信)、開始輪詢新信。接著用你 allowlist 裡的地址寄一封測試信給 Hermes 的信箱,等它回覆——預設每 15 秒檢查一次,所以回覆不是即時的。

## 它怎麼收信與回信

- 輪詢 IMAP 收件匣的未讀信(預設 15 秒一次)。
- 主旨會作為上下文帶入(例如 `[Subject: Deploy to production]`);`Re:` 開頭的回信跳過主旨前綴。
- 附件會快取到本機:圖片(JPEG、PNG、GIF、WebP)給視覺工具,文件(PDF、ZIP 等)給檔案存取。想完全忽略附件(防惡意檔案或省頻寬),在 `config.yaml` 設 `platforms.email.skip_attachments: true`。
- HTML-only 的信會去除標籤抽純文字。
- 自己寄給自己的信會被過濾,避免回覆迴圈;`noreply@`、`mailer-daemon@` 等自動寄件者,以及帶 `Auto-Submitted`、`Precedence: bulk`、`List-Unsubscribe` 標頭的信,會被靜默忽略。
- 回覆用 SMTP 寄出,帶正確的 `In-Reply-To` 與 `References` 標頭維持同一串,主旨加 `Re:`(不會疊成 `Re: Re:`),內容是純文字 UTF-8。回覆裡寫 `MEDIA:/path/to/file` 可以附上檔案。

## 存取控制與寄件者驗證(重要)

Email 的預設比聊天平台嚴格:

1. 有設 `EMAIL_ALLOWED_USERS` → 只處理名單內地址(以及 `GATEWAY_ALLOWED_USERS` 或已核准配對)的信。
2. 沒設 allowlist → 未知寄件者靜默忽略。
3. `EMAIL_ALLOW_ALL_USERS=true` → 誰寄都收(謹慎使用)。
4. `platforms.email.unauthorized_dm_behavior: pair` → 未知寄件者收到配對碼;`decline` → 收到一次禮貌拒絕,24 小時內不再回應。配對是 opt-in,因為共用信箱常有不相關的未讀信,Hermes 不該預設回覆那些聯絡人。

allowlist 比對的是完整地址:`alice` 這種裸名稱不會放行任何網域的 `alice@`,那種信會被丟掉,不會進入配對或拒絕流程。

寄件者驗證是另一層:Hermes 只在收信伺服器蓋的 `Authentication-Results` 章驗證通過寄件網域(DMARC,或對齊的 SPF/DKIM)時才處理。開放存取時也一樣,因為對話與回覆都以 `From:` 為鍵,偽造的 `From:` 會把攻擊者的文字塞進那個地址的工作階段,還讓 Hermes 寄信給它。`EMAIL_AUTHSERV_ID` 就是釘住「信任哪台伺服器的章」:沒釘的話,Hermes 分不出伺服器蓋的章和寄件者自己寫的,於是誰都不信任,信全丟,log 講一次並附解法。

如果你的郵件伺服器不蓋這個章,可以設 `platforms.email.require_authenticated_sender: false`(或 `EMAIL_TRUST_FROM_HEADER=true`)明確接受風險,代價是 `From:` 照單全收。自架 MTA 的人還要確認:你的伺服器會先剝掉外來信件中冒用該 authserv-id 的 `Authentication-Results` 標頭,再蓋自己的。

## 進階:Proton Mail Bridge / 本機 relay

Proton Mail Bridge 這類本機 relay 在 loopback 用 STARTTLS 加自簽憑證,預設的隱含 TLS(IMAP 993、驗證憑證)連不上。要在 `~/.hermes/config.yaml` 覆寫傳輸設定:

```yaml
platforms:
  email:
    enabled: true
    extra:
      imap_host: 127.0.0.1
      imap_security: starttls     # tls(預設)| starttls | plain
      imap_tls_verify: false      # Bridge 用自簽憑證
      smtp_host: 127.0.0.1
      smtp_security: starttls     # 預設:465 埠用 tls,其餘 starttls
      smtp_tls_verify: false
```

並在 `.env` 設 `EMAIL_IMAP_PORT=1143`、`EMAIL_SMTP_PORT=1025` 與 Bridge 憑證。`*_tls_verify` 只該對 loopback 主機關閉,對其他主機關閉時 Hermes 會 log 警告。

## 疑難排解

| 症狀 | 先檢查 |
|---|---|
| 啟動時「IMAP connection failed」 | `EMAIL_IMAP_HOST` / `EMAIL_IMAP_PORT` 是否正確、帳號是否啟用 IMAP(Gmail 在設定 → 轉寄和 POP/IMAP) |
| 啟動時「SMTP connection failed」 | `EMAIL_SMTP_HOST` / `EMAIL_SMTP_PORT`、密碼是否正確(Gmail 用應用程式密碼) |
| 「Authentication failed」 | Gmail 必須用應用程式密碼而非帳號密碼,且先開啟兩步驟驗證 |
| 信寄了沒回應 | `EMAIL_ALLOWED_USERS` 是否包含寄件地址;log 若寫 `authserv-id is not configured`,設定 `EMAIL_AUTHSERV_ID`;也檢查垃圾信匣,有些服務會標記自動回覆 |
| 重複回覆 | 確認只有一個 gateway 在跑:`hermes gateway status` |
| 回覆太慢 | 預設輪詢 15 秒,可調 `EMAIL_POLL_INTERVAL=5`(IMAP 連線會變多) |
| 回覆沒串在同一串 | adapter 用 In-Reply-To 標頭,有些郵件用戶端(尤其網頁版)對自動信件的串接不正確 |

## 安全清單

- 專用信箱,不用個人信箱;密碼存在 `~/.hermes/.env`,保護該檔(`chmod 600`)。
- 用應用程式密碼,不用主密碼。
- 設 `EMAIL_ALLOWED_USERS` 限制誰能跟 agent 互動。
- 設 `EMAIL_AUTHSERV_ID` 為收信 MTA 最上方 `Authentication-Results` 章的確切 id,並確認該 MTA 會剝掉冒用此 id 的外來標頭。
- 預設 IMAP 走 SSL(993)、SMTP 走 STARTTLS(587),連線加密。
