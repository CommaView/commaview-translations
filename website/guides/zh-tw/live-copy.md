---
title: "錄製 Live View 畫面的即時副本"
description: "在 Live View 中輕觸錄影，即可將道路和行車畫面以 MP4 格式存到手機。 儲存完成後即可播放副本。"
topic: recordings
order: 2
kind: walkthrough
lede: "在 Live View 中輕觸**錄影**，即可將道路和行車畫面以 MP4 格式存到手機。 停車後若只想保留某一段，請[在「行程」中製作短片](/zh-tw/guides/record#step-make-replay)。"
parked: true
updated: 2026-12-26
needs:
  - title: "Live View 可以正常使用"
    text: "手機上的 CommaView 已與您的 comma 配對。還沒有嗎？[設定 CommaView](/zh-tw/guides/setup)。"
howItWorks:
  - title: "Live View"
    text: "和平常一樣繪製道路和行車畫面。"
    edge: "開車時"
  - title: "您的手機"
    text: "把 Live View 繪製的內容編碼成 MP4，每秒 20 格。"
  - title: "錄影"
    text: "儲存完成後即可播放副本。"
steps:
  - id: choose
    title: "設定 › 錄影 › 儲存空間"
    body: |
      輕觸 **設定**，再輕觸 **錄影**。 720p 每小時約 1.4 GB，1080p 每小時約 2.3 GB。即時副本一律會保留 500 MB 可用空間。
  - id: quality
    title: "選擇畫質和聲音"
    body: |
      **即時副本畫質** 預設為 **720p**，可以改選 **1080p**。**聲音** 預設關閉，除非您選擇一個麥克風：comma 的，或這支手機的。它和「設定 › 直播」中的「聲音」是同一項設定。

      [Browser View](/zh-tw/guides/browser-view#step-start) 一律靜音。先開始的直播或即時副本會套用所選的聲音設定。若開始時沒有聲音，請保持 Browser View 開啟，停止無聲直播和錄影，選擇麥克風後重新開始。

      使用麥克風直播時，輕觸直播計時器開啟[直播控制](/zh-tw/guides/go-live#step-go)。輕觸**靜音**可同時將直播和副本靜音。通話結束後，輕觸**取消靜音**恢復聲音。
    note: "即時副本顯示的就是 Live View 顯示的內容，**車內鏡頭** 開啟時也包括車內鏡頭子畫面。在 Live View 中關閉車內鏡頭，就不會錄進車內畫面。 [請先選擇鏡頭，開始錄影後控制項會鎖定。](/zh-tw/guides/live-view#step-controls)"
  - id: record
    title: "在 Live View 中輕觸「錄影」"
    body: |
      在車輛發動且仍打在 P 檔時，開啟 **Live View** 並輕觸 **錄影**。計時器開始計時。再輕觸一次「錄影」即可停止。

      在 Android 上，切換 App 或鎖定手機時，它會繼續錄影，並顯示 **正在錄製即時副本** 通知，裡面有計時器和 **停止**。在 iPhone 和 iPad 上，請先在 設定 › 錄影 中開啟 **關閉螢幕時繼續執行**：錄影期間 CommaView 會使用手機的位置資訊，這樣在螢幕關閉或其他 App 位於前景時也能繼續執行。關閉 Live View 會結束錄影。
    warn: "請在出發前開始錄影，或交給乘客操作。開車時請勿操作 CommaView。"
    screen: phone-live-view-save-moment
  - id: find
    title: "在「錄影」中找到它"
    body: |
      開啟**錄影**，找到行程日期。等副本儲存完成後，檢查長度和檔案大小。
    screen: phone-recordings
  - id: watch
    title: "觀看、分享或刪除"
    body: |
      輕觸副本即可觀看。它的資訊中會多出 **版本**（**即時副本**）、**畫質** 和 **聲音**。 [錄影動作](/zh-tw/guides/export-share#step-actions)
check: "副本儲存後立即可以在「錄影」中播放，觀看畫面的 **版本** 顯示 **即時副本**。"
fixes:
  - q: "即時副本的儲存空間不足"
    a: "請釋出手機空間，或在以下設定中更改儲存位置。 **設定 › 錄影 › 儲存空間**"
  - q: "「即時副本已停止：這支手機的空間快滿了。它已儲存在『錄影』中；一律會保留 500 MB 可用空間。」"
    a: "已經錄下的內容都會保留。下次開車前請釋出一些空間。"
  - q: "「即時副本已停止：一分鐘內未收到 comma 的影像。已錄下的內容保存在『錄影』中。」"
    a: "手機和 comma 斷線了一分鐘，所以副本結束了。請確認手機一直連著 comma 的 Wi‑Fi 或熱點。請看 [CommaView 找不到您的 comma](/zh-tw/guides/comma-not-found)。"
  - q: "「這個即時副本已達單一檔案上限 3.5 GB：會在『錄影』中的新副本接續。」"
    a: "不會遺失任何內容：這段行程會在第二個即時副本中繼續，它在「錄影」中自成一列。"
  - q: "這一列顯示「需要 1.2 GB 可用空間才能儲存」"
    a: "請依該列提示騰出足夠的空間。CommaView 會保留各個片段，空間足夠時自動合併。"
  - q: "它的 **儲存情形** 顯示「應用程式關閉後救回：最後一分鐘可能遺失」"
    a: "錄影時 App 關閉了，所以副本是用已寫入的內容拼起來的：除了最多最後一分鐘，其他都在。"
  - q: "「CommaView 只能在顯示於螢幕上時持續串流和錄影：Android 不允許它在背景執行。」"
    a: "這是 Android 上的訊息：Android 阻止了 CommaView 在背景執行。錄影時請讓 Live View 留在螢幕上。"
related: [record, export-share, go-live]
---

## 直播時

即時副本和[直播](/zh-tw/guides/go-live#保留每次直播的副本)共用一個編碼器。串流時開始錄影的副本會採用串流的畫質。「設定 › 錄影」中的 **儲存每次直播** 會把每次直播依照傳送時的樣子存成 MP4，不必輕觸「錄影」。 將直播靜音也會讓副本靜音。即使直播結束，副本仍可能持續靜音到錄影結束。已選取的麥克風設定會保留。

## 隱私權

CommaView 不會上傳副本，也不會與其他已配對的手機共享副本。 **傳送給 CommaView** 傳送的是 comma 自己的行程資料，絕不包括即時副本。只有您選了麥克風，副本才會有聲音；只有車內鏡頭開啟時，才會有車內鏡頭畫面。

## 安全

請在停車時選好設定並開始錄影。開車時請勿操作 CommaView：依照 openpilot 的要求，眼睛看路、雙手握住方向盤。
