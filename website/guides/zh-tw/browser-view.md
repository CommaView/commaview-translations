---
title: "在車上的瀏覽器中顯示 Live View"
description: "Browser View · 手機透過區域 Wi-Fi 將 Live View 傳送至相容的車載瀏覽器。車上無須安裝任何軟體。"
topic: screens
order: 2
kind: walkthrough
lede: "手機透過區域 Wi-Fi 將 Live View 傳送至相容的車載瀏覽器。車上無須安裝任何軟體。"
parked: true
updated: 2026-12-26
needs:
  - title: "Live View 可以正常使用"
    text: "您的 Android 手機、iPhone 或 iPad 上的 CommaView 已與您的 comma 配對。還沒有嗎？[設定 CommaView](/zh-tw/guides/setup)。"
  - title: "車上有瀏覽器"
    text: "Tesla、其他有網頁瀏覽器的車輛，或車上的平板、筆電。"
  - title: "同一個網路"
    text: "車輛和 comma 都連上您的手機熱點，或三者共同連上的任何網路。"
howItWorks:
  - title: "您的 comma"
    text: "像平常一樣把 Live View 傳到您的手機。"
  - title: "您的手機"
    text: "以網頁形式提供畫面，需要一組八位數代碼才能觀看。"
    edge: "熱點"
  - title: "車上的瀏覽器"
    text: "開啟網頁：每秒 20 格，720p 或 1080p，最多四個瀏覽器。"
steps:
  - id: hotspot
    title: "同一個網路"
    body: |
      在車輛的 Wi-Fi 設定中確認車輛、手機和 comma 都連上同一個網路。 [不用家裡的 Wi‑Fi，在車上連線](/zh-tw/guides/connect-in-the-car#step-network)
  - id: start
    title: "從 Live View 的「詳細資訊」開始 Browser View"
    body: |
      [Live View](/zh-tw/guides/live-view#step-details) → **詳細資訊** → **Browser View**

      在 **詳細資訊** 中輕觸 **Browser View**。閱讀開啟面板中的卡片，再輕觸底部的 **開始**。
    screen: live-view-browser-view
  - id: vpn
    title: "等待短網址"
    body: |
      等待手機設定區域網路的 HTTPS 憑證。展開 **詳細資訊** 查看直連位址和連線狀態。
    screen: live-view-browser-view-on
  - id: open
    title: "在車上的瀏覽器輸入短網址"
    body: |
      卡片會顯示一個含有您八位數代碼的短網址，例如 `commaview.app/48291374`。在車上的瀏覽器輸入它，再輕觸 **開啟**。只要車輛連上網路、CommaView 也已登入，網頁就會找到您的手機，並透過安全連線開啟 Live View。
    warn: "**車上沒有網路？** 短網址需要網路。請改用手機本身的位址：請看[車上沒有網路](#車上沒有網路)。"
    screen: live-view-browser-view-row
  - id: bookmark
    title: "把網頁加入書籤"
    body: |
      網頁的網址不會改變，所以下次車輛連上網路時，直接開啟書籤就好，不必再輸入短網址。 產生新代碼後，舊書籤會失效。
check: "確認畫面有在動，並在 **詳細資訊** 查看瀏覽器數量和影格率。 `Chrome · H.264 over HTTPS via the LAN name · 20 fps`. **停止** 會結束 Browser View。"
fixes:
  - q: "顯示「正在等待車上的瀏覽器」，但什麼都打不開"
    a: "在車輛的 Wi-Fi 設定中確認車輛、手機和 comma 都連上同一個網路。 [不用家裡的 Wi‑Fi，在車上連線](/zh-tw/guides/connect-in-the-car#step-network)"
  - q: "「開啟這支手機的熱點」"
    a: "手機既沒有連上 Wi‑Fi，也沒有開啟可以和車輛共用的熱點。只要其中一項開啟，5 秒內就會顯示位址。"
  - q: "出現無法略過的警告"
    a: "請在車輛連上網路時使用短網址，或使用基本畫質（[車上沒有網路](#車上沒有網路)）。"
  - q: "打入 D 檔後畫面停止"
    a: "車輛可能停止顯示畫面（`0 fps · hidden`）。請在回報時註明車款和軟體版本。 [傳送支援資料包](/zh-tw/guides/support-bundle#step-keep-diagnostics)"
related: [car-screens, ai-box, go-live]
blogPost: commaview-0-0-166-languages-browser-view
---

## 車上沒有網路

**Browser View** → **詳細資訊**

只使用手機上顯示的位址。HTTPS 可能顯示憑證警告。HTTP 提供基本畫質，未經加密，請僅在信任的網路使用。

## 卡片上的選項

- **Browser View 畫質：720p 或 1080p。** 1080p 比較清晰，但會占用更多手機和熱點的資源。您選擇之前預設為 720p。
- **隨 Live View 開始。** 每次開啟 Live View 時都會啟動 Browser View。手動停止後，它會保持停止，直到 Live View 再次開啟。
- **新代碼。** 產生新的八位數代碼，讓別人看過的位址失效。請在車上開啟新的位址。
- **車上的控制項。** 拖曳右下角的選單即可移動位置。Fit 顯示完整畫面，Fill 可能裁掉邊緣。可隱藏或還原控制項，支援時可切換全螢幕。啟用控制後，點兩下畫面即可儲存片刻。 [從 Live View 錄下行程](/zh-tw/guides/record#step-recording)
- **車內鏡頭畫面**：Live View 的 **車內鏡頭** 開啟時，車上也會顯示。

## 執行期間

- **在 Android 上，手機鎖定時 Browser View 仍會繼續執行**，切換到其他 App 時也一樣。它的通知會顯示「正在 Browser View 中顯示 Live View」，通知中的 **停止** 可以結束它。
- **在 iPhone 和 iPad 上，CommaView 在螢幕上時 Browser View 才會執行。** 要讓它在手機鎖定或切換到其他 App 時繼續執行，請在 設定 › 直播 中開啟 **關閉螢幕時繼續執行**：Browser View 執行期間，CommaView 會使用手機的位置資訊。
- **離開 Live View 就會結束它**，就像會結束直播和即時副本一樣。
- Browser View 一律靜音。新直播或即時副本可以使用所選的[麥克風](/zh-tw/guides/go-live#step-choices)。[如果沒有聲音](/zh-tw/guides/go-live#fixes)，請保持 Browser View 開啟，啟用聲音後重新開始該直播或複製。

## 隱私權與安全性

- 畫面只會傳給連上您手機熱點或 Wi‑Fi、而且有代碼的瀏覽器。絕不透過行動數據傳送，也絕不經過 CommaView 的伺服器。
- 同一部裝置一分鐘內輸錯十次代碼，就會被擋一分鐘，已經在觀看的裝置不受影響。
- Browser View 執行期間，您的手機會把它的代碼、連接埠以及熱點或 Wi‑Fi 的私人位址傳給 CommaView 的帳號服務，讓短網址能找到您的手機。有代碼的人都能看到這些資訊和您手機的 `commaview.app` 名稱，期間為 Browser View 執行時，以及意外停止後最多 2 小時；沒有您手機的熱點或 Wi‑Fi，這些資訊打不開任何東西。它們會在 Browser View 最後一次執行的 30 天後刪除。您手機的 `commaview.app` 名稱和最新憑證的日期會保留到您的帳號刪除為止。憑證是公開的，因此這個名稱會留在憑證透明度（Certificate Transparency）記錄中；它不會透露任何關於您、您的車輛或 comma 的資訊。詳情請看[隱私權政策](/privacy)。

## 常見問題

**我需要 AI 盒或新的車機嗎？** 不需要。Browser View 使用車上原本就有的瀏覽器。如果您的車輛配備的是 CarPlay 或 Android Auto，[Android AI 盒](/blog/android-ai-box-commaview)可以直接在車上的螢幕執行 CommaView。 [在 Android AI 盒上執行 CommaView](/zh-tw/guides/ai-box)

**會用到我的行動數據嗎？** 畫面不會：它透過熱點從手機傳到車上。短網址的網頁以及車輛本身使用熱點時會用到。

## 安全

請在停車時設定好 Browser View，之後就別再操作。開車時請勿操作 CommaView：依照 openpilot 的要求，眼睛看路、雙手握住方向盤。comma 自己的警示和車輛的儀表永遠優先。CommaView 只會顯示 comma 看到的內容。
