---
title: "不用家裡的 Wi‑Fi，在車上連線"
description: "在車上讓手機和 comma 連上同一個網路：手機的熱點、comma 的熱點或車用螢幕的熱點，以及 CommaView 連不到 comma 時該怎麼辦。"
topic: start
order: 3
kind: walkthrough
lede: "Live View 透過區域網路直接從 comma 傳到您的手機，不經過網際網路。CommaView 不在乎是誰的網路：手機和 comma 只要在同一個網路中就行。在車上，通常是熱點。"
parked: true
updated: 2026-12-26
needs:
  - title: "已設定好 CommaView"
    text: "您的 comma 已和這支手機配對。還沒有嗎？[設定 CommaView](/zh-tw/guides/setup)。"
  - title: "車輛已發動"
    text: "車輛熄火時 comma 會進入休眠。請發動車輛並打入 P 檔。"
howItWorks:
  - title: "您的 comma"
    text: "在它所在的網路上提供 Live View 和錄影。"
    edge: "同一個熱點"
  - title: "您的手機"
    text: "切換網路後無需重新配對。"
steps:
  - id: network
    title: "讓手機和 comma 連上同一個網路"
    body: |
      選擇適合您車輛的方式：會隨車輛發動而自動開啟的那一個通常最省事。要讓 comma 連上網路，請在 comma 自己的螢幕上操作，位置是 **設定 › 網路**。
    tabs:
      - label: "手機的熱點"
        body: "開啟手機熱點，讓 comma 連上。同一支手機上的 CommaView 會透過它連到 comma，comma 也會透過它上網。"
      - label: "comma 的熱點"
        body: "開啟 comma 的熱點（openpilot 稱為網路分享：在 comma four 上是 **設定 › 網路 › 啟用網路分享**；在 comma 3X 上是 **設定 › 網路 › 進階 › 啟用網路分享**），再從手機的 Wi‑Fi 設定連上。comma 的熱點無法上網。"
      - label: "車用螢幕的熱點"
        body: "如果 AI 盒或車機可以分享熱點（很多有 SIM 卡的裝置都可以），請開啟熱點，讓 comma 連上；如果您也用手機，也讓手機連上。[車用螢幕](/zh-tw/guides/car-screens) 有更多說明。"
  - id: home
    title: "開啟 CommaView"
    body: |
      comma 在新網路上回應後，首頁會顯示它 **已連線**：CommaView 會自行找到它，即使位址改了也一樣。

      仍然離線？請[檢查連線](/zh-tw/guides/comma-not-found#step-home)。如果其他 VPN 阻擋區域網路存取，請暫停該 VPN 後再試一次。
  - id: live-view
    title: "開啟 Live View"
    body: |
      在首頁輕觸 **開啟 Live View**。

      [Live View 控制項](/zh-tw/guides/live-view#step-open) · [沒有畫面？](/zh-tw/guides/comma-not-found#step-live-view) · [其他提示](/zh-tw/guides/comma-not-found#fixes)
    screen: phone-home
    pins:
      - target: open-live-view
        text: "**開啟 Live View**，首頁的主要按鈕。"
  - id: address
    title: "如果還是找不到，請輸入它的位址"
    body: |
      如果網路阻擋自動搜尋裝置，請[輸入 comma 的 IP 位址](/zh-tw/guides/comma-not-found#step-address)。如果熱點不允許裝置互相通訊，請改用其他熱點。
check: "首頁顯示您的 comma **已連線**，Live View 播放道路畫面，上面畫著行駛路徑。"
fixes:
  - q: "CommaView 表示需要連網續期"
    a: "Beta 期間，CommaView 會不時續期存取通行證，而 comma 的熱點不算連上網路。請讓手機暫時使用行動數據或可以上網的 Wi‑Fi。"
related: [comma-not-found, car-screens, browser-view, setup-troubleshooting]
---
