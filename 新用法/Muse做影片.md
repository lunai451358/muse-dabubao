# Muse 做影片：網路上的公開分享整理

Muse 是 Meta 推出的 AI 助理。這篇整理 @Tonyaigirls、@Maynor在掘金、@kolin8624、@adocgu、@masonmosen 等人公開分享的 Muse 做影片做法。**整理者尚未實測這些做法**，下面是讀完後的歸納，細節請看原文。

原文提到的影片功能叫 Muse Video 2。怎麼開通、額度怎麼算，這幾篇分享都沒寫，以 Muse 實際畫面為準。

## 1. 先把角色和場景定下來

單一鏡頭好看不難，難的是整支片裡人物、服裝、場景、色調要一致，這是 @Tonyaigirls 長文的看法。它的解法歸納起來是：生成前先把設定寫成文字、做好參考圖，之後每個鏡頭都重新附上參考圖，不靠聊天記憶。同一位作者另一篇貼文的標題強調取材要用真實照片，不要讓模型自己猜構圖。

完整做法在這兩篇：
- @Tonyaigirls 2026-12-18 長文 https://www.facebook.com/share/p/1MscwCAGVj/
- @Tonyaigirls 2026-12-25 https://www.facebook.com/share/v/1A8fWFPREJ/

## 2. 分鏡和提示詞怎麼寫

12/18 長文主張每個鏡頭都用同一套固定欄位寫提示詞。@Maynor在掘金整理的是另一種骨架：先寫時長和畫幅，再用時間碼分段，一段只放一個主要動作和一個主要運鏡。兩套都有主體、運鏡、聲音和限制條件這幾項。另外，@adocgu 用一套統一提示詞分段生成，再合併。

原文：
- @Tonyaigirls 2026-12-18 長文（連結同上）
- @Maynor在掘金 約 2026-12-23 https://juejin.cn/post/7722119627572232218
- @adocgu 2026-12-11 https://www.threads.com/@adocgu/post/DgzuRIEEgsu

## 3. 先小量測，再量產

影片貴、分鏡圖便宜，所以 @kolin8624 先出九宮格分鏡圖確認構圖再生成影片，並建議批次前先估成本。12/18 長文則建議先跑幾個關鍵鏡頭，也建議先做 30 秒版，順了再加長。至於時長，@masonmosen 的 skill 寫明要在提示詞裡寫清楚，較長的片子拆段生成再接起來；它寫的單條上限是 30 秒，整理者沒有驗證。整理者沒有安裝或實測這個 skill，自行審過原始碼前不要裝。

細節請看：
- @kolin8624 https://www.threads.com/@kolin8624/post/DhZKkPTiJkC
- @Tonyaigirls 2026-12-18 長文（連結同上）
- @masonmosen https://github.com/masonmosen/muse-video-prompt-skill

## 4. 剪輯與聲音

剪輯時照故事節奏重排，不照生成順序，聲音分層處理，音樂用原創或有授權的，這幾點出自 12/18 長文。@adocgu 把旁白和短台詞分開處理，配音和字幕逐字核對。口型、聲音這類 AI 自己檢查不到的部分，@masonmosen 的 skill 提醒要交給人看。

延伸閱讀：
- @Tonyaigirls 2026-12-18 長文（連結同上）
- @adocgu 2026-12-11（連結同上）
- @masonmosen（連結同上）

## 5. 照著別人的影片做（選用）

@Tonyaigirls 介紹過 muse-video-replica 這個 skill，用來分析一支參考影片再寫出提示詞。依原文的介紹，它適合 10 秒上下、單人或少人的短片。

整理者的提醒：參考影片的畫面、人物、音樂都有權利人。@Maynor在掘金談提示詞庫時的建議是只學結構、不要當原創商用；做出來的片子也不要沿用別人的人物長相或原片素材。版權請自行判斷。

skill 介紹在這兩篇貼文：
- @Tonyaigirls 2026-12-30 https://www.facebook.com/share/p/1ACN1mHXxp/
- 同主題較早一篇 2026-12-26 https://www.facebook.com/share/p/1CXarpbNj7/

## 6. 常見坑

- 跑偏的畫面別拿來當下一鏡的參考。@Tonyaigirls 長文的理由是誤差會累積。
- 提示詞庫的案例不一定有提示詞。@Maynor在掘金寫，那個庫 1530 條裡只有 695 條有正文，其他只有標題和原帖連結。
- 案例影片屬於原作者。同一篇建議只學結構，不要當原創商用。
- 額度：@Tonyaigirls 2026-12-22 貼文的一則留言說提示詞庫都是英文、影片額度用完要等重置（https://www.facebook.com/share/p/1ATLLm35BT/）；2026-12-26 貼文的一則留言問額度怎麼算，沒看到作者回覆（https://www.facebook.com/share/p/1CXarpbNj7/）。這些是留言，沒有查證。

## 相關 skill 與提示詞庫

**以下整理者都沒有安裝或實測，自行審過原始碼前不要裝。**

| 名稱 | 原文的說法 | 連結 | 原文出處 |
|---|---|---|---|
| muse-video-replica | 分析參考影片、反推提示詞，依賴 ffmpeg | https://github.com/Jasper1277/muse-video-replica | @Tonyaigirls 2026-12-30 |
| muse-video-prompt-skill | 影片提示詞 skill（整理者沒有安裝或實測） | https://github.com/masonmosen/muse-video-prompt-skill | @masonmosen |
| awesome-muse-prompts | 生圖、生影片提示詞庫 | https://github.com/museaigen/awesome-muse-prompts | @Tonyaigirls 2026-12-27 轉貼 Auren 橘子潇 |
| awesome-muse-video-2-prompts | Muse Video 2 案例索引 | https://github.com/xianyu110/awesome-muse-video-2-prompts | @Maynor在掘金；@Tonyaigirls 2026-12-21 |
| 線上案例站 | 上一列倉庫的線上版 | https://norcanvas.com/prompts | @Maynor在掘金 |

## 懶人用法

**這段提示詞沒有實測過。** 複製貼給你的 Muse：

> 我想做一支 30 秒左右的短片。請分階段做，每個階段做完停下來，我說「核准」才進下一階段。
> 第一階段：問我影片目的、主角、風格、要發在哪個平台。然後只用文字寫企劃和分鏡表。這個階段不要生成任何圖片或影片。
> 第二階段：說明接下來哪些步驟會用到額度（分鏡圖、測試鏡頭、正式鏡頭），以及你能不能估出用量。不能估就直說，不要編數字。
> 第三階段：只生成 1 到 2 個測試鏡頭給我看（第二階段我核准的分鏡圖也在這時出）。
> 第四階段：我核准測試鏡頭後才繼續其他鏡頭。每一批開始前，先告訴我這批會用到額度的步驟，我核准才做。
> 規則：
> - 參考素材只用我自己拍的照片，不要自己找圖，也不要自己猜構圖。照片裡有人的，要先經過本人同意，或避開臉。
> - 不要使用真人肖像，不要用未經授權的圖片、影片、音樂。
> - 不要自行安裝任何 skill，也不要執行外部指令。需要的話先把名稱和來源列給我。
> - 口型、聲音這類你檢查不到的部分，直接說明，留給我看。

## 出處清單

| 作者 | 日期 | 連結 |
|---|---|---|
| @Tonyaigirls | 2026-12-18 | https://www.facebook.com/share/p/1MscwCAGVj/ |
| @Tonyaigirls | 2026-12-21 | https://www.facebook.com/share/p/1KQh8eMdb3/ |
| @Tonyaigirls | 2026-12-22 | https://www.facebook.com/share/p/1ATLLm35BT/ |
| @Tonyaigirls | 2026-12-25 | https://www.facebook.com/share/v/1A8fWFPREJ/ |
| @Tonyaigirls | 2026-12-26 | https://www.facebook.com/share/p/1CXarpbNj7/ |
| @Tonyaigirls（轉貼 Auren 橘子潇） | 2026-12-27 | https://www.facebook.com/share/p/1CszWdUwDV/ |
| @Tonyaigirls | 2026-12-30 | https://www.facebook.com/share/p/1ACN1mHXxp/ |
| @Maynor在掘金 | 約 2026-12-23（頁面未顯示確切日期） | https://juejin.cn/post/7722119627572232218 |
| @adocgu | 2026-12-11 | https://www.threads.com/@adocgu/post/DgzuRIEEgsu |
| @kolin8624 | 未記錄 | https://www.threads.com/@kolin8624/post/DhZKkPTiJkC |
| @masonmosen | 未記錄 | https://github.com/masonmosen/muse-video-prompt-skill |

整理：lun.ai58，資料截至 2026-12-30
