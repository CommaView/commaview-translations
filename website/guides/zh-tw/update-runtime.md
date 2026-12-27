---
title: "更新您 comma 的執行環境"
description: "從首頁或裝置設定更新執行環境。請全程為 comma 供電。"
topic: account
order: 1
kind: walkthrough
lede: "從首頁或裝置設定更新執行環境。請全程為 comma 供電。"
updated: 2026-12-26
needs:
  - title: "手機和 comma 在一起"
    text: "和 comma 連上同一個 Wi‑Fi，或連上它的熱點。"
  - title: "車輛已發動"
    text: "請讓車輛保持發動並打入 P 檔。沒有常時供電線時，車輛熄火也會讓 comma 關機。"
howItWorks:
  - title: "CommaView"
    text: "顯示執行環境的已安裝版本和可用版本。"
  - title: "您的 comma"
    text: "請停車、排入 P 檔並解除 openpilot。保持停車狀態 10 秒。"
    edge: "重新啟動"
  - title: "Live View"
    text: "comma 重新啟動後再次開始。"
steps:
  - id: app-first
    title: "先更新 CommaView"
    body: |
      接受執行環境更新前，請先[更新 App](/zh-tw/guides/releases#step-app-update)。
    note: "更新這台 comma 的執行環境之前，請先更新每一支觀看它的手機、平板和車用螢幕上的 CommaView。"
  - id: open
    title: "開啟執行環境更新"
    tabs:
      - label: "從首頁"
        body: "比較 **已安裝** 和 **可用** 版本。在 **執行環境更新已就緒** 卡片上輕觸 **更新執行環境** 即可立即送出要求。必要時 comma 會等待。 如果首頁提示執行環境版本過舊，且顯示 **查看更新**，請輕觸該按鈕並檢查車輛狀態。準備就緒後輕觸 **更新執行環境**，需要等待時輕觸 **排入更新**。"
        screen: home-runtime-update-review
      - label: "從裝置設定"
        body: "開啟 comma 的 **裝置設定**，再輕觸 **執行環境**（有更新時會顯示 **更新**）。頁面會顯示已安裝的和可用的執行環境。輕觸 **立即更新**。"
        screen: device-runtime
        pins:
          - target: update-now
            text: "**立即更新**。"
  - id: install
    title: "安裝更新 / 排入更新"
    body: |
      **從裝置設定** · 準備就緒後輕觸 **安裝更新**。車輛移動中或狀態不明時，輕觸 **排入更新**。

      請停車、排入 P 檔並解除 openpilot。保持停車狀態 10 秒。 查看即時狀態，確認 **檔位** → **停車檔**、openpilot → **已解除**。comma 每秒檢查一次。訊號中斷時會重新倒數。車輛熄火後通常要等約一分鐘。如果確認未連接車輛，則無需等待。

      送出前，安全檢查結果每兩秒更新一次。等待時，請查看進度列和 comma 回報的剩餘秒數。
  - id: queued
    title: "在背景執行"
    body: |
      等待時輕觸 **在背景執行**，暫停時輕觸 **關閉**。輕觸首頁卡片即可重新開啟。如果關閉裝置設定的對話框，兩分鐘後可在首頁繼續查看。要求仍在佇列中。

      **更新已暫停** — 車輛訊號中斷。comma 會繼續檢查。請保持停車狀態，等待重新倒數。

      **重新連線中…** — 安裝可能仍在進行。請重新連接 comma 並查看首頁，再決定是否重試。
    screen: runtime-safe-update-countdown
  - id: progress
    title: "讓它執行"
    body: |
      **下載中** → **安裝中** → **重新啟動 comma**

      comma 會下載新版本，檢查它完整且未遭竄改，安裝後重新啟動 CommaView，App 會顯示每個步驟。在 Android 上，您可以切換 App 或鎖定手機：更新會繼續進行，它的通知會顯示進度。在 iPhone 和 iPad 上，iOS 只會讓不在螢幕上的 App 繼續執行一小段時間，所以請讓 CommaView 保持開啟；如果更新在它不在螢幕上時結束，會有通知告訴您。

      在 comma 開始安裝之前，**取消更新** 可以停止它，您 comma 上的任何東西都不會改變。
    screen: runtime-update-progress
  - id: reboot
    title: "重新啟動 comma 以完成"
    body: |
      執行環境更新後，comma 需要重新啟動，CommaView 才能再次從它串流：openpilot 只有在 comma 重新啟動時，才會載入 CommaView 新的畫面程式碼。App 絕不會自行重新啟動它。

      請在車輛熄火或打入 P 檔時，輕觸首頁卡片上的 **重新啟動 comma**，或對話方塊中的 **立即重新啟動 comma**。openpilot 會停止約一分鐘。您也可以在 comma 上重新啟動：**設定 → 裝置 → 重新啟動**。
check: "**已是最新版本** · 重新啟動後，Live View 會連同疊加圖層一起播放。"
fixes:
  - q: "「這台 comma 的執行環境比這個 App 所安裝的還新」"
    a: "請更新 CommaView，再試一次。comma 上沒有任何變更。"
  - q: "「需要更新」"
    a: "這個 App 和這台 comma 的執行環境對彼此來說都不夠新。請先更新 CommaView，再更新執行環境。"
  - q: "「comma 沒有安裝 …：它執行的是 CommaView 未列出的 …」"
    a: "原本的執行環境仍在。請查看[未列出的分支版本有哪些選項](/zh-tw/guides/forks#step-unlisted)。若要重試，請[在設定過程中選擇您的 comma](/zh-tw/guides/setup#step-choose-comma)，如果出現 **透過 SSH 重新安裝或修復**，請輕觸該選項。"
  - q: "「每次開始時車輛都再次發動，因此 comma 停止嘗試」"
    a: "如果車輛起步導致安裝啟動中斷五次，請停車後輕觸 **重試**。"
  - q: "「執行環境更新已還原」"
    a: "comma 還原了原本的執行環境。請再試一次；如果還是失敗，請[傳送支援資料包](/zh-tw/guides/support-bundle)。"
  - q: "「CommaView 已在更新或解除安裝執行環境」"
    a: "同一時間只能執行一項執行環境工作。請等它完成後再試一次。"
  - q: "更新後沒有疊加圖層或遙測資料"
    a: "comma 還沒有重新啟動。請在車輛熄火或打入 P 檔時重新啟動它。"
related: [releases, uninstall, another-phone]
---
