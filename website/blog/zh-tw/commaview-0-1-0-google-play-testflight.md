---
title: "CommaView 0.1.0：Google Play、iPhone 和 iPad 上的 TestFlight，以及您的分支版本設定"
description: "CommaView 0.1.0 把會員移至 Google Play，以及 iPhone 和 iPad 上的 TestFlight，向所有人開放分支版本設定，並修正了一直無法處理的錄影。"
date: 2026-12-06
slug: commaview-0-1-0-google-play-testflight
tags:
  - google play
  - 分支版本設定
  - iphone
  - 錄影
  - 執行環境
heroLabel: "版本說明"
draft: false
---

CommaView 0.1.0 已向 Beta 的所有成員推出。會員現在在 Android 上透過 **Google Play**、在 **iPhone 和 iPad 上透過 TestFlight** 取得 CommaView，並由商店保持更新。**您的分支版本設定** 開放給所有人，位於裝置設定中，而且可以在車輛發動時變更，與分支版本自己的畫面所允許的一致。它修正了 **一直無法處理的錄影**（「invalid source snapshot clock」），它的執行環境也會在開機時等待 openpilot 的影像編碼器穩定下來。

它搭配執行環境 `v0.0.64-beta`。請先更新 CommaView，然後在 App 提示時從 App 更新執行環境，並在 App 要求時重新啟動 comma。它包含 0.0.167 以及 0.0.168 Alpha 的所有內容。

隨著移至商店，版本號碼從 0.0.168 跳到 0.1.0。從現在起，修補版本（0.1.1、0.1.2）用來修正問題，下一個次要版本（0.2.0）會帶來新功能。

## Google Play 和 TestFlight

在 [my.commaview.com](https://my.commaview.com) 登入：**Get the app** 會顯示您的商店連結，也就是 Android 上的 Google Play 測試，以及 iPhone 和 iPad 上的 TestFlight，並說明各自該怎麼做。我們的網站不再提供 App 下載。

- **在 Android 上**，由 Google Play 安裝並更新 CommaView。App 的更新通知仍會出現，並會開啟 Google Play。Google Play 透過 Google 帳號邀請測試人員，所以沒有 Google 地址的帳號會先看到 **新增 Google 帳號**。
- **已經從我們的網站安裝過？** 您的 App 會從網站提供最後一次更新，並顯示 **CommaView 即將移至 Google Play**。這是同一個 App：Play 會直接更新它，您的 comma、設定和錄影都會保留。
- **在 iPhone 和 iPad 上**，由 TestFlight 安裝 CommaView。這是同一個 App，來自同一套共用程式碼，而且比 Android 版更新：請到 [Discord](https://discord.gg/UuMhz9K8ft) 或透過「回報問題」告訴我們缺少什麼或哪裡不對。
- **兩個平台都能測試。** 某個平台上的會員可以在帳號頁面申請另一個平台。
- **登入**：每個平台都可以用 Google、Apple 或電子郵件驗證碼登入。請在每支手機上用相同的方式登入：隱藏電子郵件的 Apple 登入，或電子郵件與您 Google 帳號不同的 Apple ID，會建立一個獨立的帳號。

[隱私權政策](/privacy)（英文）說明了 Google 和 Apple 為了讓您加入會取得哪些資訊。

## 您的分支版本設定

您的駕駛軟體自己的設定位於裝置設定中，以它的名稱顯示：**sunnypilot 設定**、**StarPilot 設定** 等。它們最初開放給測試人員，現在已為所有人開啟。CommaView 會依分支版本的描述顯示它們，comma 會檢查每一項變更。

- **車輛發動時也能變更。** 使用執行環境 `v0.0.64-beta` 時，設定不再於車輛發動時鎖定：每一項都跟隨分支版本自己的畫面，在分支版本鎖定的地方標示「僅限車輛熄火時」或「僅限 openpilot 關閉時」，其餘的會立即生效。
- **等待中的變更。** 車輛暫時無法接受的變更會在 comma 上等待，並在車輛允許時執行，例如在您停好車之後。一張卡片會顯示正在等待的內容，並提供復原。
- **先詢問的變更。** 涉及駕駛或隱私權的變更會開啟一個面板，在您確認之前說明它會做什麼。
- **備份。** 備份並還原您的分支版本設定，備份只保存在您的手機上。
- **大螢幕。** 在平板或車用螢幕上，選單會留在左側，旁邊是您開啟的頁面。

CommaView 列出的每個分支版本，其設定都已依這種方式分類。如果您的某個分支版本的表現和它自己的畫面不同，請到 [Discord](https://discord.gg/UuMhz9K8ft) 告訴我們。

## 無法處理的錄影

某段錄影可能每次都停在「下載中」，並顯示「invalid source snapshot clock」，最常見於 comma 重新啟動後第一次行程錄下的錄影。comma 在其中儲存車輛資訊時沒有帶上時間，App 因此拒絕整段錄影。CommaView 現在可以處理這些錄影，包括已經在您 comma 上的那些，執行環境 `v0.0.64-beta` 也不再以這種方式儲存它們。

## 更穩定的執行環境

- **開機後的影像。** 在某些開機過程中，openpilot 的影像編碼器會在啟動幾秒後落後，並在這次開機剩下的時間裡停止，所以在重新啟動之前，Live View 和 openpilot 自己的錄影都沒有影像。這種情況最常出現在執行環境更新後的第一次開機。執行環境現在會在開機時等待，直到編碼器穩定運作（或 openpilot 處於停車中，或過了 2 分鐘）才啟動。我們認為這能解決問題；如果開機後 Live View 是黑畫面，請從 設定 › 支援與診斷 傳送回報。
- **更穩定的服務。** 無法開啟的串流連接埠不再讓影像橋接器當機，失敗的遙測資料連線會單獨關閉，而不會連帶中斷所有觀看者，記錄輪替也不再遺失輪替期間寫入的內容。
- **移除最後一支手機。** 當 comma 的最後一支手機無法移除時，CommaView 現在會收到通知，而不是顯示為已移除。
- **openpilot 最新的 staging。** openpilot 的 staging 建置刻意拿掉了實驗模式的設定，所以 CommaView 在那裡會隱藏它。

## 0.1.0 的其他改進

- **Android 16。** App 以 Android 16 為目標版本，這是 Google Play 的要求。
- **回放匯出。** 沒有 HEVC 編碼器的手機會以 H.264 匯出，空間已滿的手機會顯示「可用空間不足」。
- **回報會註明是哪個建置傳送的**，以及來自哪個系統，讓我們能分辨不同的 TestFlight 建置。

## 搶先體驗

來自您自己 Mapbox 帳號的路線、直播到 X、Twitch、Kick 和 Facebook、FrogPilot 和 KisaPilot 的「僅影像」、製作疊加套件以及 Surround，仍透過功能開關開放給一小群測試者。如果您願意幫忙測試，請到我們的 [Discord](https://discord.gg/UuMhz9K8ft) 聯絡我們，並準備好告訴我們它們在您的行程中表現如何。

## 如何更新

CommaView 目前是僅限邀請的 Beta。如果您已加入，請在 [my.commaview.com](https://my.commaview.com) 登入，並依照 **Get the app** 中適用於您手機的步驟操作；從我們網站安裝的 App 會自動提供最後一次更新，並告訴您該去哪裡。接著從 App 更新 comma 的執行環境，並依提示重新啟動 comma。

## 延伸閱讀

- [CommaView 的版本發布方式](/zh-tw/guides/releases)
- [哪些 openpilot 分支版本支援 CommaView](/zh-tw/forks)
- 每個版本的[最新消息](/zh-tw/whats-new)

CommaView 是非官方軟體，與 comma.ai、Google、Apple 或文中提到的分支版本均無關聯。它是 Beta 軟體，不是安全系統：千萬別讓它分散您開車的注意力。

Google Play 和 Google Play 標誌是 Google LLC 的商標。TestFlight、iPhone 和 iPad 是 Apple Inc. 的商標。
