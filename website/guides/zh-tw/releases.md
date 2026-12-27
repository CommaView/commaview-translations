---
title: "CommaView 的版本發布方式"
description: "CommaView App 和您 comma 上的執行環境如何發布：先是 Alpha，再是 Beta；來自 Google Play 和 TestFlight 的更新、相符的執行環境，以及等到打入 P 檔才進行的更新。"
topic: account
order: 2
kind: reference
lede: "請先更新 CommaView。只有在 App 提示有更新時，才需要更新 comma 的執行環境。"
updated: 2026-12-26
steps:
  - id: version
    title: "查看您使用的版本"
    body: |
      開啟設定 › **關於**，查看已安裝的版本。在 Android 上，版本號碼下方會顯示 **已是最新版本** 或可用的更新。
    screen: support-about
    pins:
      - target: version
        text: "App 的版本。"
      - target: up-to-date
        text: "**已是最新版本**，或為您準備好的新版本。"
  - id: app-update
    title: "從商店更新 App"
    body: |
      在 Android 上，當首頁頂端或 **關於** 中出現 **更新** 時，輕觸該按鈕並依照 Google Play 的指示操作。在 iPhone 或 iPad 上，開啟 TestFlight 並安裝可用的最新版 CommaView。 在較窄的螢幕上，更新按鈕可能只會顯示圖示。

      如果從我們網站安裝的舊版 Android App 提示有最後一次更新，請依照指示轉至 Google Play。已加入的 comma、設定和錄影都會保留。
  - id: runtime
    title: "在首頁查看執行環境更新"
    body: |
      如果首頁顯示 **執行環境更新已就緒**，請先確認已完成[準備工作](/zh-tw/guides/update-runtime)，再[查看更新詳情](/zh-tw/guides/update-runtime#step-open)。
related: [update-runtime, uninstall, setup]
---

## 先 Alpha，再 Beta

- 每個版本會先以一系列 Alpha 版發給少數測試人員。
- 某個 Alpha 版表現穩定後，它就成為這個版本的 Beta 版，發給所有受邀的使用者。
- Google Play 和 TestFlight 會提供適合您的版本：[my.commaview.com](https://my.commaview.com) 會顯示從哪裡取得。 [首次安裝 CommaView](/zh-tw/guides/setup#step-get-the-app)

## 簽署與相符

- 來自 Google Play 或 TestFlight 的每個 App 都是經過簽署的正式版建置，絕不是偵錯建置。
- 每個 App 版本都會指明與它一起測試過的執行環境，App 在您 comma 上安裝的就是那一個。
- 舊版 App 絕不會收到沒有和它一起測試過的執行環境。如果 comma 的執行環境比 App 會安裝的還新，App 會如實告知：請更新 CommaView，再試一次。

## 安全地更新您的 comma

- [排隊中的更新](/zh-tw/guides/update-runtime#step-queued) · [重新啟動 comma](/zh-tw/guides/update-runtime#step-reboot)
- 您隨時可以在裝置設定中移除執行環境：[移除 CommaView](/zh-tw/guides/uninstall)。

## 從哪裡得到消息

- 有新版本時，App 會通知您。
- [最新消息](/whats-new) 列出了每一項變更。
- 有重要變更時我們會寄電子郵件給您，您也隨時可以從 App 傳送意見回饋（設定 › **支援與診斷**）。
