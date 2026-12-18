---
title: "社群 Skill:AI 短影音企劃與分鏡(ai-short-video-storyboard)"
description: "把主題或產品變成可拍、可生成的短影音企劃:三角度鉤子、beat sheet、逐鏡分鏡表與生成提示詞、剪輯清單。來自台灣中小企業 AI 短影音教學實務。"
date: 2026-12-18
subcategory: "creative"
human_reviewed: false
upstream_refs:
  - "https://github.com/NousResearch/hermes-agent/blob/main/optional-skills/creative/ai-presenter-video/SKILL.md"
  - "https://github.com/NousResearch/hermes-agent/blob/main/optional-skills/creative/social-media-content-calendar/SKILL.md"
tags:
  - "creative"
  - "video"
  - "skills"
status: "published"
---

> 這是本站社群貢獻的 skill 草稿(作者 Hans Lin),尚未進入上游 optional-skills。它負責**企劃**:鉤子、腳本節拍、分鏡、逐鏡生成提示詞、剪輯清單;實際生成與渲染交給你 session 裡有的工具或其他 skill(如 ai-presenter-video)。企劃和生成要分清楚——沒生成出來的影片,不要宣稱已生成或已發布。

先講為什麼需要這一步。教中小企業做 AI 短影音的經驗是:大多數失敗的短影音,死在鉤子和分鏡,不是死在模型。主題想好了就直接下生成提示詞,通常得到一段畫面漂亮、但沒人看完的影片。這篇把企劃拆成六步,每步都有完成標準。

適合的情境:「幫我企劃一支 30 秒 Reels」「把這個產品變成短影音腳本和分鏡」「幫我寫每一鏡的生成提示詞」「生成前先幫我檢查企劃」。不適合:多週社群行事曆(用 social-media-content-calendar)、虛擬主播製作管線(用 ai-presenter-video)、3 分鐘以上長片結構。

## 第一步:鎖定企劃書(五列,不能再多)

寫下:平台、長度、受眾、一個訊息、一個 CTA(行動呼籲)。沒指定時的預設:直式 9:16(1080×1920)、30 秒、字幕燒進畫面、鉤子在前 2 秒。

台灣平台參考:

| 平台 | 甜蜜長度 | 注意 |
|---|---|---|
| IG Reels / FB Reels | 15–45 秒 | 封面幀重要;字幕避開安全區外 |
| YouTube Shorts | 30–58 秒 | 標題帶搜尋關鍵字;循環式結尾有效 |
| TikTok | 21–45 秒 | 第一幀就是縮圖;趨勢幾天就退燒 |
| LINE VOOM | 15–30 秒 | 受眾年齡偏高;字幕放大、剪接放慢 |

完成標準:企劃書五列寫得完,CTA 只有一個動作。

## 第二步:寫三個鉤子,選一個

鉤子是 2 秒內的承諾加張力,要同時講出來並出現在畫面上。寫三個角度:痛點、反差/懸念、數字/結果。以「台灣小吃店導入 AI 點餐」為例:

- 痛點:「客人排到門口,你還在手寫單?」
- 反差:「這家麵店沒有店員,翻桌率卻變兩倍。」
- 數字:「用 AI 點餐 30 天,出餐時間少了 40%。」

淘汰需要前情提要的、用 logo 或打招呼開場的、承諾了影片沒展示的。完成標準:選出的鉤子通過「靜音滑停」測試——關掉聲音,一眼看得懂、會停下來。

## 第三步:Beat sheet(依長度定結構)

- 15 秒:鉤子(0–2)→ 示範/證明(2–12)→ CTA(12–15)
- 30 秒:鉤子(0–2)→ 問題(2–7)→ 轉折/示範(7–22)→ 證明(22–27)→ CTA(27–30)
- 60 秒:鉤子(0–3)→ 問題(3–12)→ 故事/示範(12–45)→ 證明(45–55)→ CTA(55–60)

一個節拍一個想法;節拍需要「還有」就拆成兩支影片。

旁白字數預算:華語自然語速約每秒 4–5 字,30 秒短片旁白約 120–150 字。分鏡前先數字數——腳本太長是返工第一名原因。

## 第四步:分鏡表(交付物本體)

一列一鏡,每鏡 2–5 秒:

| # | 時間 | 畫面 | 旁白/畫面字 | 生成提示詞 | 聲音 |
|---|---|---|---|---|---|
| 1 | 0–2s | 特寫:手寫單堆積,背景排隊模糊 | 「客人排到門口,你還在手寫單?」 | vertical 9:16, close-up of handwritten order slips stacking on a Taiwanese noodle-shop counter, shallow depth of field, warm tungsten light, photorealistic, slight handheld shake | 旁白+廚房環境音 |
| 2 | 2–7s | 老闆點平板;訂單飛進廚房顯示器 | 「掃碼點餐,訂單直接進廚房。」 | over-shoulder shot, hand tapping a tablet POS, order ticket animating to kitchen screen, bright clean light, photorealistic | 旁白+UI 點擊音效 |

規則:每一列照寫就能生成或拍攝(一個動作、一個鏡頭運動);角色/產品描述跨列保持一致,畫面才連貫;標明每列是實拍、生成還是螢幕錄影。完成標準:各列秒數加總等於目標長度 ±2 秒。

## 第五步:逐鏡生成提示詞

提示詞用英文寫(模型跟得比較穩),結構:`[景別+主體+動作], [場景], [光線], [風格], [畫面比例], [鏡頭運動]`。工具支援的話加負面清單(多餘手指、變形文字、logo)。不要把可讀的品牌字放進生成畫面——字在剪輯時加。 重複出現的角色/產品用固定描述區塊重複使用,並在企劃裡明說。

生成不穩的鏡頭(手數錢、精確 UI)不要硬抽:改設計——切特寫、過肩鏡頭、或螢幕錄影。

## 第六步:剪輯清單

- 字幕:燒進畫面,每列不超過 14 個中文字,高對比,在平台安全區內(避開底部 20% UI 覆蓋)。
- 第一幀能當封面;最後一幀能循環或落在 CTA。
- 音樂有商用授權;旁白音量一致、無爆音。
- 輸出:1080×1920、H.264,另存無字幕母版供改版。
- 查核:旁白每個數字/宣稱都有你自己的來源。
- 權利:生成的人像/聲音需本人同意;平台要求時標示 AI 生成。

完成標準:清單在輸出的檔案上通過,不是在時間軸上通過。

## 常見坑

- 用品牌/打招呼開場——觀眾在鉤子前就滑走了。
- 先寫腳本、從不數字數——第三步先算。
- 一個超大提示詞生成整支影片——逐鏡生成、剪接組裝。
- 生成畫面裡放可讀文字——會變形,後製再加。
- 同一支剪接複製到所有平台——鉤子/封面/字幕逐平台重剪。
- 鉤子承諾的結果,示範從沒展示。

## 交付格式

企劃書(五列)、選定的鉤子加兩個淘汰版、beat sheet、秒數加總的分鏡表、逐鏡提示詞、剪輯清單。並明說哪些是已企劃、已生成、已發布——三者不要混為一談。

---

Skill 原始草稿:`ai-short-video-storyboard`(MIT,作者 Hans Lin)。上游相關 skill:[ai-presenter-video](https://github.com/NousResearch/hermes-agent/blob/main/optional-skills/creative/ai-presenter-video/SKILL.md)、[social-media-content-calendar](https://github.com/NousResearch/hermes-agent/blob/main/optional-skills/creative/social-media-content-calendar/SKILL.md)。有使用回饋歡迎回報本站,累積後送上游 optional-skills。
