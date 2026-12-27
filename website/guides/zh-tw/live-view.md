---
title: "在 Live View 中觀看您的 comma"
description: "開啟 Live View，在手機上看 comma 的道路鏡頭畫面和行車畫面，並認識它的控制項、詳細資訊，以及出問題時它會顯示什麼。"
topic: screens
order: 1
kind: walkthrough
lede: "**Live View** 會即時顯示您 comma 的道路鏡頭畫面，並在上面畫出行車畫面：comma four 的、comma 3X 的，或 CommaView 自己的。畫面透過您自己的網路直接從 comma 傳來，不經過網際網路。"
parked: true
updated: 2026-12-26
needs:
  - title: "已設定好 CommaView"
    text: "手機上的 CommaView 已與您的 comma 配對。還沒有嗎？[設定 CommaView](/zh-tw/guides/setup)。"
  - title: "車輛已發動"
    text: "openpilot 只在行駛狀態下傳送影像。車輛熄火時，Live View 會等待，車輛發動後自行開始。"
  - title: "同一個網路"
    text: "您的手機和 comma 連上同一個 Wi‑Fi 或熱點。在車上時，請看[在車上連線](/zh-tw/guides/connect-in-the-car)。"
steps:
  - id: open
    title: "從首頁開啟 Live View"
    body: |
      在 **首頁** 上，當您的 comma 已連線、車輛也已發動時，輕觸 **開啟 Live View**。幾秒內就會出現道路畫面，串流狀態標籤顯示 **即時**。
    screen: phone-home
    pins:
      - target: open-live-view
        text: "**開啟 Live View**，首頁的主要按鈕。"
    note: "車輛熄火時，Live View 會顯示 **您的 comma 已上線，但目前沒有在行駛**。車輛發動後它會自行開始，也可以輕觸 **重新整理** 立刻開始。"
  - id: controls
    title: "認識畫面下方的控制項"
    body: |
      直向時，影像會占滿可用寬度，控制項位於影像下方。

      - [**錄影**](/zh-tw/guides/live-copy#step-record) 會將 Live View 儲存到手機的錄影列表。
      - [**保存**](/zh-tw/guides/record#step-recording) 會在行程中標記此刻，方便稍後製作片段。點兩下影片也能標記此刻。停車時，在「詳細資訊」的「自訂控制項」中可以找回「保存」按鈕。
      - [選擇行車畫面](/zh-tw/guides/overlays#step-switch)
      - **直播** 會串流 Live View 顯示的內容，需要先完成設定。請看[直播](/zh-tw/guides/go-live#step-go)。直播時，輕觸麥克風圖示旁的計時器即可開啟直播控制面板。
      - **車內鏡頭** 會在畫面一角顯示車內鏡頭畫面。觀眾可能會看到這個小視窗，即時副本中也可能包含它。
      - **詳細資訊** 會開啟 Live View 的各項資訊。
      - 在支援子母畫面的 iPhone 和 iPad 上，輕觸 **懸浮** 即可在其他 App 上方顯示 Live View。

      以您手機的寬度和文字大小放不下的控制項會收進 **更多**。不會縮小或裁掉任何內容。
    note: "錄影進行中時，行車畫面切換按鈕和 **車內鏡頭** 會變暗：請在輕觸 **錄影** 之前選好。"
    screen: phone-live-view-save-moment
  - id: details
    title: "開啟詳細資訊"
    body: |
      輕觸 **詳細資訊**，或把螢幕底部的面板往上拉。它會顯示串流狀況、影像、執行環境、comma 的軟體和位址、以及是否正在串流。輕觸 [**Browser View**](/zh-tw/guides/browser-view#step-start) 這一列即可開啟對應的面板。其中的連結可以開啟 **錄影** 和 comma 的 **裝置設定**。

      輕觸角落地圖上的 ⓘ 即可查看地圖來源。若地圖太小，未顯示 ⓘ，請開啟 **詳細資訊 › 地圖來源**。
    screen: phone-live-view-details
  - id: turn
    title: "把手機轉成橫向，或使用更大的螢幕"
    body: |
      把手機轉成橫向，影像就會填滿螢幕，控制項位於駕駛側的側欄中。**詳細資訊** 會在畫面旁開啟，**離開** 則會離開 Live View。側欄中是同樣的控制項。螢幕較矮時會變得精簡。[在車用螢幕上使用 CommaView](/zh-tw/guides/car-screens#step-live-view)
    screen: phone-live-view-landscape
  - id: auto
    title: "讓 Live View 自動開啟"
    body: |
      如果某支手機或車機只用來顯示 Live View，請開啟 **設定 › 顯示**，在 **開啟 Live View** 底下開啟 **連線時開啟 Live View**。這樣車輛發動後，comma 一連線，Live View 就會自動開啟。手動離開後，它會保持關閉，直到下一次。

      緊接在下方的 **保留狀態列** 會在 Live View 上方顯示系統時鐘，而不是占滿整個螢幕。
    screen: settings-display-opening-live-view
    pins:
      - target: open-live-view-when-connected
        text: "**連線時開啟 Live View**。"
  - id: leave
    title: "用完後離開 Live View"
    body: |
      停好車後輕觸 **離開** 或返回。離開 Live View 也會結束直播、Browser View 和[即時副本](/zh-tw/guides/live-copy#step-choose)。同一時間只有一支手機或一台車機能開啟 Live View，所以請先在一部上離開，再到另一部上開啟。
check: "串流狀態標籤顯示 **即時**，道路畫面在動，詳細資訊中的串流狀態顯示 **良好**。"
fixes:
  - q: "「您的 comma 已上線，但目前沒有在行駛」"
    a: "車輛已熄火，或 openpilot 還沒啟動。車輛發動後 30 秒內 Live View 會自行恢復，也可以輕觸 **重新整理**。"
  - q: "「連不到這台 comma」"
    a: "您的手機必須和 comma 連上同一個 Wi‑Fi，或連上它的熱點。comma 有回應時 Live View 會重新連線，也可以輕觸 **重試**。還是不行？請看 [CommaView 找不到您的 comma](/zh-tw/guides/comma-not-found#step-network)。"
  - q: "「Live View 已在另一部裝置上開啟」"
    a: "您的 comma 一次只會串流到一支手機或一台車機。在另一部裝置的 CommaView 回到首頁，這裡的 Live View 就會自行開始。"
  - q: "「收不到車輛資料」"
    a: "影像收得到，但車速、方向燈和警示收不到。重新啟動 comma 即可解決。"
  - q: "「影像延遲」"
    a: "已經一秒沒有收到新的影格。Live View 會在畫面旁提示，如果影像沒有恢復，它會自行重新連線。"
  - q: "「無法播放這台 comma 的影像」"
    a: "手機上沒有任何影像解碼器能播放它。CommaView 會繼續嘗試。請從「設定」傳送支援回報，讓 CommaView 調查：請看[傳送支援回報](/zh-tw/guides/support-bundle)。"
related: [navigation, overlays, record, browser-view, car-screens]
---

## Live View 中的導航

[使用 CommaView 導航](/zh-tw/guides/navigation#step-where-to)

## 安全

請在停車時開啟 Live View，之後就別再操作。開車時請勿操作 CommaView：依照 openpilot 的要求，眼睛看路、雙手握住方向盤。comma 自己的警示和車輛的儀表永遠優先。CommaView 只會顯示 comma 看到的內容。
