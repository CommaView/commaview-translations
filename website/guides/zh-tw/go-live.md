---
title: "直播到 YouTube、X、Twitch、Kick、Facebook 或其他伺服器"
description: "把 Live View 顯示的道路和行車畫面，以 720p 或 1080p 串流到YouTube、X、Twitch、Kick、Facebook或任何 RTMP 伺服器。設定一次，之後從 Live View 開始直播。"
topic: screens
order: 5
kind: walkthrough
lede: "**直播** 會把 Live View 顯示的內容，也就是道路和它的行車畫面，從您的手機以 720p 或 1080p 串流到YouTube、X、Twitch、Kick、Facebook或任何 RTMP 伺服器。在「設定」中設定一次，之後從 Live View 開始。"
parked: true
updated: 2026-12-26
needs:
  - title: "Live View 可以正常使用"
    text: "您的 Android 手機、iPhone 或 iPad 上的 CommaView 已與您的 comma 配對。還沒有嗎？[設定 CommaView](/zh-tw/guides/setup)。"
  - title: "串流的目的地"
    text: "使用 YouTube 登入，或從 YouTube、X、Twitch、Kick、Facebook 或其他 RTMP 伺服器取得串流金鑰。"
  - title: "手機能上網"
    text: "comma 的 Wi‑Fi 無法上網時，串流會使用手機的行動數據：720p 每小時約 1.4 GB。"
howItWorks:
  - title: "您的 comma"
    text: "像平常一樣把 Live View 傳到您的手機。"
  - title: "您的手機"
    text: "串流 Live View 繪製的內容：每秒 20 格，720p 或 1080p。"
    edge: "網際網路"
  - title: "YouTube、X、Twitch、Kick、Facebook 或您的伺服器"
    text: "播給您允許觀看的人。"
steps:
  - id: settings
    title: "開啟設定 › 直播"
    body: |
      開啟 **設定**，輕觸 **直播**。在您設定好之前，這一列會顯示 **需設定**。
    screen: settings-streaming-row
    pins:
      - target: live-streaming-row
        text: "**直播**。"
  - id: destination
    title: "選擇串流的目的地"
    tabs:
      - label: "使用 YouTube 登入"
        body: |
          輕觸 **使用 YouTube 登入**。Google 的登入頁面會在瀏覽器中開啟，您可以在那裡選擇帳號和頻道。登入後，每次直播都會在您的頻道上建立一場直播，並由 YouTube 自動開始：不需要串流金鑰，也不用在 YouTube 工作室中按任何按鈕。之後 **直播目的地** 卡片會顯示您的頻道，以及 **已登入**。
        screen: settings-live-streaming
        pins:
          - target: destination-row
            text: "使用 YouTube 登入"
        note: "Google 自己的登入頁面沒有附圖。"
      - label: "串流金鑰或伺服器"
        body: |
          輕觸 **使用串流金鑰**（或 **設定直播目的地**），選擇 **平台**：**YouTube**、**X**、**Twitch**、**Kick**、**Facebook** 或 **其他伺服器**，再貼上串流金鑰。如果是 YouTube：在 YouTube 工作室中依序選擇「建立 › 進行直播 › 串流」，複製串流金鑰，並在那裡開啟「自動開始」，讓每場直播都在影像送達時開始。如果是其他伺服器，還要貼上它的 `rtmp://` 或 `rtmps://` 位址。輕觸 **儲存直播目的地**。

          - **X** — 在 Media Studio Producer 中複製同一個來源的 RTMPS 網址和串流金鑰。 「開始直播」開始串流後，請在 Media Studio Producer 中開始每場直播。
          - **Twitch** — 在 Twitch 上前往 Creator Dashboard › Settings › Stream，然後複製您的主要串流金鑰。 Twitch 收到串流時就會開始直播。
          - **Kick** — 在 Creator Dashboard 中複製 Stream URL 和旁邊的串流金鑰。 Kick 收到串流時就會開始直播。
          - **Facebook** — 在 Facebook 的 Live Producer 中選擇「串流軟體」，開啟永久串流金鑰並複製。若未使用永久金鑰，每次串流後金鑰都會改變。 串流送達後，請在 Facebook 的 Live Producer 中開始直播。
        screen: settings-live-streaming-destination
        pins:
          - target: platform
            text: "**平台**。"
          - target: stream-key
            text: "串流金鑰。它只保存在這支手機上，也只會傳給它對應的伺服器。"
          - target: save
            text: "**儲存直播目的地**。"
        note: "`rtmp://` 會以未加密的方式傳送串流金鑰。如果伺服器支援，請使用 `rtmps://`。"
  - id: choices
    title: "確認誰可以觀看、畫質和聲音"
    body: |
      - **誰可以觀看**（使用 YouTube 登入時）：**公開**、**不公開** 或 **私人**。預設為 **不公開**。使用 YouTube 串流金鑰時，請在 YouTube 工作室中選擇。觀看的人都會看到您開到哪裡。 X、Twitch 或 Kick 上的任何人都能觀看。 在 Live Producer 開始直播前，請先選擇誰可以觀看。
      - **標題與說明**（使用 YouTube 登入時）：每場直播的名稱，可以用標籤插入日期、車輛等資訊。
      - **畫質**：720p 或 1080p，並顯示各自每小時大約會用掉多少行動數據。
      - **聲音**：預設關閉，除非您選擇 comma 的麥克風或這支手機的麥克風。車上每個人的聲音都會被收進去，包括乘客。聲音只會進入您的串流和即時副本，絕不會傳給 CommaView。
      - **通話時將麥克風靜音** 預設開啟。只能偵測這台裝置上的通話，也可能漏掉某些通話。只播放音樂不會讓麥克風靜音。

      **開始直播前** 會整理所有資訊：數據用量、車內鏡頭，以及串流何時停止。
    screen: settings-live-streaming
    pins:
      - target: sound-row
        text: "**聲音**。"
  - id: go
    title: "在 Live View 中輕觸「直播」"
    body: |
      開啟 [Live View](/zh-tw/guides/live-view#step-open)，輕觸 **直播**。它會顯示 **啟動中…**，接著顯示您已經直播了多久。請在出發前開始，之後就別再操作。

      查看計時器旁的麥克風狀態，輕觸計時器開啟控制選單。 私下交談或在其他裝置上通話前，請輕觸 **靜音**。同時錄製的即時副本也會靜音。如果麥克風自動靜音，請等通話結束後輕觸 **取消靜音** 恢復聲音。 小螢幕上請到 [更多](/zh-tw/guides/live-view#step-controls) 尋找。
    warn: "只要 **車內鏡頭** 開啟，串流就會顯示車內鏡頭畫面，此時 **車內鏡頭** 會顯示 **直播中**。關閉 **車內鏡頭**，車內畫面就不會出現在串流中。"
    screen: phone-live-view-go-live
  - id: share
    title: "分享觀看連結"
    body: |
      在 **詳細資訊** 中，串流那一列會顯示 **直播中** 和時長，以及傳送速率、已用數據和網路。使用 YouTube 登入時，下方的 **分享觀看連結** 會分享您這場直播的 `youtu.be` 連結。
  - id: stop
    title: "停好車後停止串流"
    body: |
      輕觸計時器，選擇 **停止直播** 並確認。 離開 Live View，或影像中斷一分鐘後，串流也會停止。在 Android 上，切換 App 或鎖定手機時串流會繼續，它的通知中有 **停止**。在 iPhone 和 iPad 上，請先在 設定 › 直播 中開啟 **關閉螢幕時繼續執行**：直播期間 CommaView 會使用手機的位置資訊，這樣在螢幕關閉或其他 App 位於前景時也能繼續執行。
check: "Live View 的 **直播** 按鈕以直播配色顯示正在計時，詳細資訊顯示 **直播中**，您的直播在 YouTube、X、Twitch、Kick、Facebook 或您的伺服器上播放。"
fixes:
  - q: "Live View 中沒有「直播」"
    a: "直播還沒設定：詳細資訊會顯示 **在『設定』中設定直播後，即可從這裡開始直播**。或者它在 **更多** 裡，因為控制項放不下。 [顯示隱藏的控制項](/zh-tw/guides/live-view#step-controls)"
  - q: "「請在『設定』›『直播』中新增串流金鑰」"
    a: "直播沒有可以串流的地方。請在 **設定 › 直播** 中使用 YouTube 登入，或新增串流金鑰。"
  - q: "使用串流金鑰時，YouTube 直播沒有開始"
    a: "使用串流金鑰時，請在 YouTube 工作室中手動開始每場直播，或在那裡開啟「自動開始」。使用 YouTube 登入時，直播會自動開始。"
  - q: "X 或 Facebook 直播沒有開始"
    a: "「開始直播」開始串流後，請在 Media Studio Producer 中開始每場直播。 串流送達後，請在 Facebook 的 Live Producer 中開始直播。"
  - q: "「這組金鑰含有空格」"
    a: "請從您的串流服務重新複製金鑰再貼上。"
  - q: "沒有聲音"
    a: "可以讓 Browser View 繼續執行。停止無聲的錄影或直播，選擇麥克風後重新開始。"
  - q: "串流自己停止了"
    a: "上傳中斷時會顯示重新連線提示。攝影機畫面中斷一分鐘後直播會結束。意外結束時警告會留在畫面上。"
  - q: "App 閃退後，YouTube 直播結束了嗎？"
    a: "登入 YouTube 後，開始或重新連線時，CommaView 會等待 YouTube 確認直播狀態。自動停止已關閉。如果 App 閃退，請在 YouTube Studio 中結束仍在進行的直播。使用金鑰時依您的設定為準。"
related: [live-view, browser-view, live-copy]
blogPost: commaview-0-0-165-go-live-send-to-commaview
---

## 保留每次直播的副本

[以直播畫質自動儲存 MP4 副本](/zh-tw/guides/live-copy#直播時)

## 串流中有什麼、沒有什麼

- **有：** 道路和畫在上面的行車畫面，以及 **車內鏡頭** 開啟時的車內鏡頭畫面。
- **沒有：** Live View 的控制項、詳細資訊和訊息。導航地圖只有在「設定」提供並開啟 **在串流中顯示地圖** 時才會出現，而且只有 CommaView 角落裡的地圖。 [Live View 中的地圖](/zh-tw/guides/navigation#live-view-中的地圖)
- 錄影和直播互不影響：您可以同時錄下和串流同一段行程。

## 安全

請在停車時設定並開始直播，之後就別再操作。開車時請勿操作 CommaView：依照 openpilot 的要求，眼睛看路、雙手握住方向盤。觀看的人都會看到您開到哪裡。
