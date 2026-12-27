---
title: "從行程製作片段影片"
description: "停車後，在手機上選取並裁剪 comma 仍保留的行程影片。"
topic: recordings
order: 1
kind: walkthrough
lede: "停車後，在手機上選取並裁剪 comma 仍保留的行程影片。 即使沒有錄製[即時副本](/zh-tw/guides/live-copy)，也能製作片段影片。"
parked: true
updated: 2026-12-26
steps:
  - id: choose
    title: "行程"
    body: "請先停車。讓 comma 保持開機，已配對的手機連上同一網路，然後開啟**行程**。"
    screen: drives-list
  - id: start
    title: "尋找行程"
    body: "依日期和時間選取行程，拖曳時間軸查看預覽。"
    screen: drive-editor
  - id: recording
    title: "使用已儲存的時刻"
    body: "乘客可點兩下 [Live View](/zh-tw/guides/live-view#step-controls) 中的影片來標記時刻。 停車後，輕觸行程中標有**已保存**的時刻，即可製作包含該時刻前後畫面的片段影片。"
    screen: phone-live-view-save-moment
  - id: make-replay
    title: "調整起點和終點"
    body: "沒有儲存的時刻？移到想要的畫面並輕觸**從 … 新增片段影片**。拖曳選取範圍兩端的控點。若要包含 HUD，請將長度控制在 10 分鐘以內。"
    screen: clip-trim
  - id: export
    title: "匯出"
    body: "如果缺少記錄但影片仍在，請只匯出道路影片。 輕觸 **匯出 1 個片段影片**。 **畫面** → 含 HUD / 僅道路影片\n\n**檔案** → 分開儲存 / 合併成一個\n\n含 HUD 合併成一個時，片段影片最多只能來自行程中的 12 分鐘。請分開儲存匯出，或選擇僅道路影片。\n\n最後點一下 **匯出**。"
    warn: "含 HUD 的片段影片可能包含車內畫面。**車內鏡頭**會沿用 Live View 的設定。如不想包含車內畫面，請在匯出前關閉此選項。"
    screen: clip-export
  - id: watch
    title: "片段影片"
    body: "完成後，開啟**行程 › 片段影片**並輕觸影片。 [分享片段影片](/zh-tw/guides/export-share#step-actions)"
    screen: drives-clips
check: "影片會播放您選取的片段。"
fixes:
  - q: "目前還沒有行程"
    a: "若篩選條件隱藏了行程，請輕觸**顯示所有行程**。檢查連線，並依提示更新 comma 上的 CommaView。"
related: [export-share, live-copy, live-view]
---
