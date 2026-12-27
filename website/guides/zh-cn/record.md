---
title: "从行程中制作短片"
description: "停车后，在手机上选择并裁剪 comma 仍保留的行程视频。"
topic: recordings
order: 1
kind: walkthrough
lede: "停车后，在手机上选择并裁剪 comma 仍保留的行程视频。 即使没有录制[实时副本](/zh-cn/guides/live-copy)，也能制作短片。"
parked: true
updated: 2026-12-26
steps:
  - id: choose
    title: "行程"
    body: "请先停车。保持 comma 开机，让已配对的手机连接同一网络，然后打开**行程**。"
    screen: drives-list
  - id: start
    title: "查找行程"
    body: "按日期和时间选择行程，拖动时间轴查看预览。"
    screen: drive-editor
  - id: recording
    title: "使用保存的时刻"
    body: "乘客可轻点两下 [Live View](/zh-cn/guides/live-view#step-controls) 中的视频来标记时刻。 停车后，点按行程中标有**已保存**的时刻，即可生成包含该时刻前后画面的短片。"
    screen: phone-live-view-save-moment
  - id: make-replay
    title: "调整起点和终点"
    body: "没有保存的时刻？移到想要的画面并点按**从 … 新建短片**。拖动选区两端的手柄。要包含 HUD，请将时长控制在 10 分钟以内。"
    screen: clip-trim
  - id: export
    title: "导出"
    body: "如果日志缺失但视频仍在，请仅导出道路视频。 点按 **导出 1 个短片**。 **画面** → 含 HUD / 仅道路视频\n\n**文件** → 分开保存 / 合并为一个\n\n含 HUD 合并为一个时，短片最多只能来自行程中的 12 分钟。请分开保存导出，或选择仅道路视频。\n\n最后点按 **导出**。"
    warn: "带 HUD 的短片可能包含车内画面。**车内摄像头**沿用 Live View 的设置。如不想包含车内画面，请在导出前关闭此选项。"
    screen: clip-export
  - id: watch
    title: "短片"
    body: "完成后，打开**行程 › 短片**并点按视频。 [分享短片](/zh-cn/guides/export-share#step-actions)"
    screen: drives-clips
check: "视频播放的是您选中的片段。"
fixes:
  - q: "暂无行程"
    a: "如果筛选条件隐藏了行程，请点按**显示所有行程**。检查连接，并按提示更新 comma 上的 CommaView。"
related: [export-share, live-copy, live-view]
---
