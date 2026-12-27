---
title: "录制 Live View 画面的实时副本"
description: "在 Live View 中点按录制，即可将道路和行车画面以 MP4 格式保存到手机。 保存完成后即可播放副本。"
topic: recordings
order: 2
kind: walkthrough
lede: "在 Live View 中点按**录制**，即可将道路和行车画面以 MP4 格式保存到手机。 停车后若只想保留某一段，请[在“行程”中制作短片](/zh-cn/guides/record#step-make-replay)。"
parked: true
updated: 2026-12-26
needs:
  - title: "Live View 可以正常使用"
    text: "手机上的 CommaView 已与您的 comma 配对。还没有？[设置 CommaView](/zh-cn/guides/setup)。"
howItWorks:
  - title: "Live View"
    text: "一如既往地绘制道路和行车画面。"
    edge: "行驶时"
  - title: "您的手机"
    text: "把 Live View 绘制的内容编码成 MP4，每秒 20 帧。"
  - title: "录像"
    text: "保存完成后即可播放副本。"
steps:
  - id: choose
    title: "设置 › 录像 › 存储空间"
    body: |
      点按 **设置**，然后点按 **录像**。 720p 下每小时约 1.4 GB，1080p 下每小时约 2.3 GB。实时副本始终会保留 500 MB 可用空间。
  - id: quality
    title: "选择画质和声音"
    body: |
      **实时副本画质** 默认为 **720p**，可改选 **1080p**。**声音** 默认关闭，除非您选择一个麦克风：comma 的，或这部手机的。它与“设置 › 直播”中的“声音”是同一项设置。

      [Browser View](/zh-cn/guides/browser-view#step-start) 始终静音。先开始的直播或实时副本使用所选声音设置。如果开始时没有声音，请保持 Browser View 打开，停止无声直播和录制，选择麦克风后重新开始。

      使用麦克风直播时，点按直播计时器打开[直播控制](/zh-cn/guides/go-live#step-go)。点按**静音**可同时将直播和副本静音。通话结束后，点按**取消静音**恢复声音。
    note: "实时副本显示的就是 Live View 显示的内容，**车内摄像头** 开启时也包括车内摄像头画中画。在 Live View 中关闭车内摄像头，就不会录进车内画面。 [请先选择摄像头，开始录制后控件会锁定。](/zh-cn/guides/live-view#step-controls)"
  - id: record
    title: "在 Live View 中点按“录制”"
    body: |
      在车辆通电且仍挂在 P 挡时，打开 **Live View** 并点按 **录制**。计时器开始计时。再次点按“录制”即可停止。

      在 Android 上，切换应用或锁屏时，它会继续录制，并显示一条 **正在录制实时副本** 通知，其中有计时器和 **停止**。在 iPhone 和 iPad 上，请先在 设置 › 录像 中开启 **熄屏时继续运行**：录制期间 CommaView 会使用手机的位置信息，这样在熄屏或其他应用位于前台时也能继续运行。关闭 Live View 会结束录制。
    warn: "请在出发前开始录制，或交给乘客操作。行驶中请勿操作 CommaView。"
    screen: phone-live-view-save-moment
  - id: find
    title: "在“录像”中找到它"
    body: |
      打开**录像**，找到行程日期。等副本保存完毕后，检查时长和文件大小。
    screen: phone-recordings
  - id: watch
    title: "观看、分享或删除"
    body: |
      点按副本即可观看。它的信息中会多出 **版本**（**实时副本**）、**画质** 和 **声音**。 [录像操作](/zh-cn/guides/export-share#step-actions)
check: "副本保存后立即可以在“录像”中播放，观看页的 **版本** 显示 **实时副本**。"
fixes:
  - q: "实时副本的存储空间不足"
    a: "请释放手机空间，或在以下设置中更改存储位置。 **设置 › 录像 › 存储空间**"
  - q: "“实时副本已停止：这部手机的空间快满了。它已保存在‘录像’中；始终会保留 500 MB 可用空间。”"
    a: "已录下的内容都会保留。下次行驶前请释放一些空间。"
  - q: "“实时副本已停止：一分钟内未收到 comma 的视频。已录下的内容保存在‘录像’中。”"
    a: "手机与 comma 断开了一分钟，所以副本结束了。请确认手机一直连接 comma 的 Wi‑Fi 或热点。请看 [CommaView 找不到您的 comma](/zh-cn/guides/comma-not-found)。"
  - q: "“此实时副本已达单个文件上限 3.5 GB：会在‘录像’中的新副本中接续。”"
    a: "不会丢失任何内容：这段行程会在第二个实时副本中继续，它在“录像”中单独成为一行。"
  - q: "这一行显示“需要 1.2 GB 可用空间才能保存”"
    a: "请按该行提示腾出足够的空间。CommaView 会保留各个片段，空间足够时自动合并。"
  - q: "它的 **保存情况** 显示“应用关闭后恢复：最后一分钟可能丢失”"
    a: "录制时应用关闭了，所以副本是用已写入的内容拼合的：除了最多最后一分钟，其余都在。"
  - q: "“CommaView 只能在显示于屏幕上时持续推流和录制：Android 不允许它在后台运行。”"
    a: "这是 Android 上的提示：Android 阻止了 CommaView 在后台运行。录制时请让 Live View 保持在屏幕上。"
related: [record, export-share, go-live]
---

## 直播时

实时副本和[直播](/zh-cn/guides/go-live#保留每次直播的副本)共用一个编码器。推流时开始录制的副本采用推流的画质。“设置 › 录像”中的 **保存每次直播** 会把每次直播按发送时的样子保存为 MP4，无需点按“录制”。 将直播静音也会让副本静音。即使直播结束，副本也可能一直静音到录制结束。所选的麦克风设置会保留。

## 隐私

CommaView 不会上传副本，也不会与其他已配对的手机共享副本。 **发送给 CommaView** 发送的是 comma 自己的行程数据，绝不包括实时副本。只有您选择了麦克风，副本中才会有声音；只有车内摄像头开启时，才会有车内摄像头画面。

## 安全

请在停车时选好设置并开始录制。行驶中请勿操作 CommaView：按照 openpilot 的要求，眼睛看路，双手握住方向盘。
