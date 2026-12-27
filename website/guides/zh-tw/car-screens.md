---
title: "在平板或車用螢幕上使用 CommaView"
description: "在更大的螢幕上執行 CommaView 的 Live View：Android 車機、接在原廠螢幕上的 Android AI 盒，或架在支架上的平板。安裝、網路、配對和版面。"
topic: screens
order: 3
kind: walkthrough
lede: "comma 3X 和 comma four 的螢幕都很小。CommaView 可以把您 comma 的 Live View 顯示在更大的螢幕上：Android 車機、接在車輛原廠螢幕上的 Android AI 盒，或架在支架上的手機或平板。車用螢幕會執行自己的一份 CommaView，並與您的 comma 配對。"
parked: true
updated: 2026-12-26
needs:
  - title: "Android 8 以上版本，或 iPad"
    text: "執行 Android 8 以上版本、並允許安裝 App 的車機、AI 盒、手機或平板。架在支架上的 iPad 或 iPhone 也可以。"
  - title: "您的邀請"
    text: "收到 CommaView 邀請的電子郵件地址，用來登入 my.commaview.com 和 App。"
  - title: "手機上的 CommaView"
    text: "最簡單的做法：先用手機設定好您的 comma，再配對車用螢幕。[設定 CommaView](/zh-tw/guides/setup)。"
howItWorks:
  - title: "您的 comma"
    text: "透過區域網路傳送 Live View，不經過網際網路。"
    edge: "熱點或 Wi‑Fi"
  - title: "車用螢幕"
    text: "執行自己的 CommaView，並與您的 comma 配對。"
steps:
  - id: install
    title: "選擇螢幕"
    body: |
      - **Android 車機。** 執行 Android 8 以上版本的副廠車機：CommaView 可以像在手機上一樣安裝，開車時在車上的螢幕執行。
      - **Android「AI 盒」。** 一台小型 Android 電腦，插在車輛的有線 CarPlay 或 Android Auto 連接埠上，在那裡顯示自己的 Android 畫面。CommaView 在盒子上執行，而不是在您的手機上。請看[在 Android AI 盒上執行 CommaView](/zh-tw/guides/ai-box)。
      - **架在支架上的手機或平板。** 任何 Android 手機或平板、iPhone 或 iPad，裝在不擋視線的儀表板或冷氣出風口支架上。這是最簡單的方式，也是大多數人使用的方式。
      - [在車上的瀏覽器中顯示 Live View](/zh-tw/guides/browser-view)

      **不能使用的方式和原因**

      - **從手機使用 CarPlay 和 Android Auto。** CommaView 不是 CarPlay 或 Android Auto App。這些平台不允許手機 App 在車輛行駛時顯示影片。
      - **把手機畫面投放到車上。** 不支援透過 CarPlay 或 Android Auto 鏡像手機畫面的轉接器。請改用能自己執行 CommaView 的 Android AI 盒或車機。
      - **Google built-in（Android Automotive）。** 這些車輛只能從它自己的 Play 商店安裝 App，而那裡沒有 CommaView。

      [取得 App 並登入](/zh-tw/guides/setup#step-get-the-app)

      Android 裝置需要安裝 Google Play。如果已設定好 comma，登入即可。

      Beta 期間，它需要不時連上網路來續期存取通行證，所以請至少偶爾讓它連上可以上網的 Wi‑Fi。
  - id: network
    title: "讓它和 comma 連上同一個網路"
    body: |
      Live View 透過區域網路直接從 comma 傳到車用螢幕。兩者只要在同一個網路中就行，在車上通常是熱點。請選擇會隨車輛發動而自動開啟的那一個：通常最省事。
    note: "請關閉車用螢幕上的任何 VPN。有些熱點會把連上的裝置彼此隔開：如果車用螢幕在某個熱點上找不到 comma，請換一個試試。詳情請看[在車上連線](/zh-tw/guides/connect-in-the-car#step-network)。"
  - id: pair
    title: "與您的 comma 配對"
    body: |
      如果您的 comma 已經透過手機執行 CommaView，請直接配對車用螢幕，不必重新設定。它會取得自己的金鑰。

      [在手機上開啟「配對其他手機」](/zh-tw/guides/another-phone#step-device-settings)

      沒有相機時，請輸入 comma 的 IP 位址和 12 個字元的 **邀請碼**。可以省略連字號。
  - id: fit
    title: "讓畫面符合您的螢幕"
    body: |
      在寬螢幕上，CommaView 會以儀表板的形式排版，導覽放在側邊的側欄中。請把裝置的文字大小維持在一眼就能看清楚的程度：CommaView 會依照在這個文字大小下能用的空間來排版。

      Live View 的控制項位於駕駛側。設為 **自動** 時，CommaView 會依照您的 comma 回報的駕駛側；如要自行設定，請選擇 **設定 › 顯示 › 駕駛座位置**：**自動**、**左駕** 或 **右駕**。所有畫面上的控制項都會隨之左右對調。
    tabs:
      - label: "平板"
        body: "使用預設版面時，若空間足夠，第一列會並排顯示兩個小工具，下方的頒獎台占滿整列。"
      - label: "車機"
        body: "空間足夠時，首頁會在本週總計下方顯示每天的行駛距離。"
        screen: car-home
        pins:
          - target: home-tab
            text: "**首頁**"
          - target: open-live-view
            text: "**開啟 Live View**。"
      - label: "透過 AI 盒"
        body: |
          [讓 App 避開車輛裁掉的邊緣](/zh-tw/guides/ai-box#step-edges)
  - id: live-view
    title: "開啟 Live View 並確認能播放"
    body: |
      車輛發動後，輕觸 **開啟 Live View**。它的控制項位於道路畫面旁、駕駛側的側欄中，螢幕較矮時會變得精簡。
    tabs:
      - label: "平板"
        body: "**詳細資訊** 會在影像旁的窗格中開啟。"
        screen: tablet-live-view
        pins:
          - target: details-pane
            text: "詳細資訊，在影像旁。"
          - target: record-button
            text: "**錄影**。"
          - target: go-live-button
            text: "**直播**。"
      - label: "車機"
        body: "側欄中有錄影、行車畫面切換、車內鏡頭、詳細資訊和離開。"
        screen: car-live-view
        pins:
          - target: record-button
            text: "**錄影**。"
          - target: onroad-screen-button
            text: "行車畫面切換按鈕。"
          - target: driver-cam-button
            text: "**車內鏡頭**。"
          - target: details
            text: "**詳細資訊**，在車內鏡頭下方。"
          - target: exit
            text: "**離開**。"
  - id: auto
    title: "讓它自動開啟"
    body: |
      在 **設定 › 顯示** 的 **開啟 Live View** 底下：

      - [連線時開啟 Live View](/zh-tw/guides/live-view#step-auto)：車輛發動後，comma 一連線就自動開啟 Live View。
      - **這個裝置啟動時開啟 CommaView**：適用於隨車輛一起重新啟動的車機。會進入休眠的車機可能有自己的開機自動啟動 App 清單。
      - **藍牙連線時開啟 CommaView**：在您選擇的裝置連線時開啟，可以是您的車輛，在車機上也可以是您的手機。

      允許 **顯示在其他應用程式上層** 後，CommaView 就能自動開啟；否則會改用通知提醒您開啟。

      後兩項只有 Android 上有：iOS 不允許 App 自動開啟。iPad 或 iPhone 在那裡提供的是 **用捷徑開啟 Live View** 和 **連線時通知**。
    screen: settings-display-opening-live-view
    pins:
      - target: opening-live-view
        text: "這個裝置啟動時開啟 CommaView · 藍牙連線時開啟 CommaView"
check: "車輛發動後，車用螢幕會開啟 Live View，串流狀態標籤顯示 **即時**，所有控制項都在螢幕邊緣以內。"
fixes:
  - q: "車用螢幕和手機可以同時使用同一台 comma 嗎？"
    a: "可以：分別讓它們和 comma 配對。同一時間只有一部能開啟 Live View，所以請先在另一部上離開 Live View。Live View 會顯示 **Live View 已在另一部裝置上開啟**，等您在另一部回到首頁後，它就會自行開始。"
  - q: "車用螢幕找不到 comma"
    a: "[查詢 comma 的 IP 位址](/zh-tw/guides/comma-not-found#step-address)"
  - q: "更新執行環境後，車用螢幕收不到影像了"
    a: "[先更新 CommaView](/zh-tw/guides/update-runtime#step-app-first) · 寬限期僅適用於已配對的裝置，且可能提早結束。 [使用舊版 CommaView 的手機](/zh-tw/guides/another-phone#使用舊版-commaview-的手機)"
related: [ai-box, browser-view, another-phone, connect-in-the-car]
---

## 測試過的硬體

CommaView 團隊實際開車用過的車用螢幕。CommaView 應該能在任何 Android 8 以上版本的裝置上執行，但以下是我們確認過的：

| 裝置 | 類型 | 我們確認了什麼 |
| --- | --- | --- |
| **Doro 車機**（Qualcomm QCM6125，Android 13，1280 × 720） | 車機 | 市區行駛中的 Live View（2026 年 10 月）。 |
| **Dasaita 10.2″ 車機**（1280 × 720，裝在 2013–2018 年式 Toyota RAV4 上；[詳情](/blog/android-head-unit-commaview)） | 車機 | 行駛中的 Live View；停車時的錄影上傳。 |

**協助我們測試。** 每一款車用螢幕都不一樣。如果您在車機或盒子上執行 CommaView，請[告訴我們使用情況](#告訴我們您的車用螢幕)，我們確認後會把它加到這裡。

## 告訴我們您的車用螢幕

請直接從車用螢幕傳送給我們，這樣回報會附上它的型號和螢幕尺寸：

1. 在車機或盒子上的 CommaView 中，開啟 **設定 › 支援與診斷**，輕觸 **回報問題或提供建議**。
2. 選擇 **想法**，再開啟 **這部裝置的診斷資料**（選擇「想法」時預設不附上）：它會告訴我們裝置的廠牌、型號和螢幕尺寸。
3. 在備註中寫下您的車款、車機或盒子（廠牌和型號）、連線方式（誰的熱點，或 Wi‑Fi），以及哪些正常、哪些不正常。然後輕觸 **傳送**。

您傳送的內容和我們的回覆，都可以在 [my.commaview.com](https://my.commaview.com/feedback) 的 Your feedback 中找到。還沒加入 Beta，或 App 無法啟動？請到 [CommaView Discord](https://discord.gg/UuMhz9K8ft) 告訴我們。

## 安全

- 請在停車時完成安裝、配對和版面設定。上路前確認 Live View 能播放。
- 開車時請勿操作 CommaView。依照 openpilot 的要求，眼睛看路、雙手握住方向盤。
- comma 自己的警示和車輛的儀表永遠優先。CommaView 只會顯示 comma 看到的內容。
- 把手機或平板裝在不擋視線、不擋安全氣囊的位置，並遵守當地對車內螢幕的規定。
