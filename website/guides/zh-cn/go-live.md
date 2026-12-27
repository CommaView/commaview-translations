---
title: "直播到 YouTube、X、Twitch、Kick、Facebook 或其他服务器"
description: "把 Live View 显示的道路和行车画面，以 720p 或 1080p 推流到YouTube、X、Twitch、Kick、Facebook或任何 RTMP 服务器。设置一次，之后从 Live View 开始直播。"
topic: screens
order: 5
kind: walkthrough
lede: "**直播** 会把 Live View 显示的内容，也就是道路及其行车画面，从您的手机以 720p 或 1080p 推流到YouTube、X、Twitch、Kick、Facebook或任何 RTMP 服务器。在“设置”中设置一次，之后从 Live View 开始。"
parked: true
updated: 2026-12-26
needs:
  - title: "Live View 可以正常使用"
    text: "您的 Android 手机、iPhone 或 iPad 上的 CommaView 已与您的 comma 配对。还没有？[设置 CommaView](/zh-cn/guides/setup)。"
  - title: "推流的去处"
    text: "使用 YouTube 登录，或从 YouTube、X、Twitch、Kick、Facebook 或其他 RTMP 服务器获取推流密钥。"
  - title: "手机能上网"
    text: "comma 的 Wi‑Fi 无法上网时，推流会使用手机的移动数据：720p 下每小时约 1.4 GB。"
howItWorks:
  - title: "您的 comma"
    text: "像平时一样把 Live View 发送到您的手机。"
  - title: "您的手机"
    text: "推流 Live View 绘制的内容：每秒 20 帧，720p 或 1080p。"
    edge: "互联网"
  - title: "YouTube、X、Twitch、Kick、Facebook 或您的服务器"
    text: "播给您允许观看的人。"
steps:
  - id: settings
    title: "打开设置 › 直播"
    body: |
      打开 **设置**，点按 **直播**。在您设置好之前，这一行会显示 **需设置**。
    screen: settings-streaming-row
    pins:
      - target: live-streaming-row
        text: "**直播**。"
  - id: destination
    title: "选择推流的去处"
    tabs:
      - label: "使用 YouTube 登录"
        body: |
          点按 **使用 YouTube 登录**。Google 的登录页会在浏览器中打开，您可以在那里选择账号和频道。登录后，每次直播都会在您的频道上创建一场直播，并由 YouTube 自动开始：无需推流密钥，也无需在 YouTube 工作室中按任何按钮。之后 **直播目的地** 卡片会显示您的频道，以及 **已登录**。
        screen: settings-live-streaming
        pins:
          - target: destination-row
            text: "使用 YouTube 登录"
        note: "Google 自己的登录页没有配图。"
      - label: "推流密钥或服务器"
        body: |
          点按 **使用推流密钥**（或 **设置直播目的地**），选择 **平台**：**YouTube**、**X**、**Twitch**、**Kick**、**Facebook** 或 **其他服务器**，然后粘贴推流密钥。对于 YouTube：在 YouTube 工作室中依次选择“创建 › 进行直播 › 直播”，复制推流密钥，并在那里开启“自动开始”，这样每场直播都会在视频到达时开始。对于其他服务器，还要粘贴它的 `rtmp://` 或 `rtmps://` 地址。点按 **保存直播目的地**。

          - **X** — 在 Media Studio Producer 中复制同一来源的 RTMPS 网址和推流密钥。 “开始直播”开始推流后，请在 Media Studio Producer 中开始每场直播。
          - **Twitch** — 在 Twitch 上前往 Creator Dashboard › Settings › Stream，然后复制您的主推流密钥。 Twitch 收到推流时就会开始直播。
          - **Kick** — 在 Creator Dashboard 中复制 Stream URL 和旁边的推流密钥。 Kick 收到推流时就会开始直播。
          - **Facebook** — 在 Facebook 的 Live Producer 中选择“直播软件”，开启永久推流密钥并复制。如果不使用永久密钥，每次推流后密钥都会改变。 推流送达后，请在 Facebook 的 Live Producer 中开始直播。
        screen: settings-live-streaming-destination
        pins:
          - target: platform
            text: "**平台**。"
          - target: stream-key
            text: "推流密钥。它只保存在这部手机上，也只会发送到它对应的服务器。"
          - target: save
            text: "**保存直播目的地**。"
        note: "`rtmp://` 会以不加密的方式发送推流密钥。如果服务器支持，请使用 `rtmps://`。"
  - id: choices
    title: "检查谁可以观看、画质和声音"
    body: |
      - **谁可以观看**（使用 YouTube 登录时）：**公开**、**不公开列出** 或 **私享**。默认为 **不公开列出**。使用 YouTube 推流密钥时，请在 YouTube 工作室中选择。观看的人都能看到您开到了哪里。 X、Twitch 或 Kick 上的任何人都能观看。 在 Live Producer 开始直播前，请先选择谁可以观看。
      - **标题与说明**（使用 YouTube 登录时）：每场直播的名称，可以用标签插入日期、车辆等信息。
      - **画质**：720p 或 1080p，并显示各自每小时大约使用多少移动数据。
      - **声音**：默认关闭，除非您选择 comma 的麦克风或这部手机的麦克风。车内所有人的声音都会被录进去，包括乘客。声音只会进入您的推流和实时副本，绝不会发送给 CommaView。
      - **通话时将麦克风静音** 默认开启。只能检测本机通话，也可能漏检。单独播放音乐不会让麦克风静音。

      **开始直播前** 汇总了所有信息：数据用量、车内摄像头，以及推流何时停止。
    screen: settings-live-streaming
    pins:
      - target: sound-row
        text: "**声音**。"
  - id: go
    title: "在 Live View 中点按“直播”"
    body: |
      打开 [Live View](/zh-cn/guides/live-view#step-open)，点按 **直播**。它会显示 **启动中…**，然后显示您已直播了多久。请在出发前开始，之后就不要再操作。

      查看计时器旁的麦克风状态，点按计时器打开控制菜单。 私下交谈或在其他设备上通话前，请点按 **静音**。同时录制的实时副本也会静音。如果麦克风自动静音，请等通话结束后点按 **取消静音** 恢复声音。 小屏幕上请在 [更多](/zh-cn/guides/live-view#step-controls) 中查找。
    warn: "只要 **车内摄像头** 开启，推流就会显示车内摄像头画面，此时 **车内摄像头** 会显示 **直播中**。关闭 **车内摄像头**，车内画面就不会出现在推流中。"
    screen: phone-live-view-go-live
  - id: share
    title: "分享观看链接"
    body: |
      在 **详细信息** 中，推流那一行会显示 **直播中** 和时长，以及发送速率、已用数据和网络。使用 YouTube 登录时，下方的 **分享观看链接** 会分享您这场直播的 `youtu.be` 链接。
  - id: stop
    title: "停车后停止推流"
    body: |
      点按计时器，选择 **停止直播** 并确认。 离开 Live View，或视频中断一分钟后，推流也会停止。在 Android 上，切换应用或锁屏时推流会继续，它的通知中有 **停止**。在 iPhone 和 iPad 上，请先在 设置 › 直播 中开启 **熄屏时继续运行**：直播期间 CommaView 会使用手机的位置信息，这样在熄屏或其他应用位于前台时也能继续运行。
check: "Live View 的 **直播** 按钮以直播配色显示正在计时，详细信息显示 **直播中**，您的直播在 YouTube、X、Twitch、Kick、Facebook 或您的服务器上播放。"
fixes:
  - q: "Live View 中没有“直播”"
    a: "直播尚未设置：详细信息会显示 **在‘设置’中设置直播后，即可从这里开始直播**。或者它在 **更多** 里，因为控件放不下。 [显示隐藏的控件](/zh-cn/guides/live-view#step-controls)"
  - q: "“请在‘设置’›‘直播’中添加推流密钥”"
    a: "直播没有可推流的地方。请在 **设置 › 直播** 中使用 YouTube 登录，或添加推流密钥。"
  - q: "使用推流密钥时，YouTube 直播没有开始"
    a: "使用推流密钥时，请在 YouTube 工作室中手动开始每场直播，或在那里开启“自动开始”。使用 YouTube 登录时，直播会自动开始。"
  - q: "X 或 Facebook 直播没有开始"
    a: "“开始直播”开始推流后，请在 Media Studio Producer 中开始每场直播。 推流送达后，请在 Facebook 的 Live Producer 中开始直播。"
  - q: "“此密钥含有空格”"
    a: "请从您的推流服务重新复制密钥并粘贴。"
  - q: "没有声音"
    a: "可以让 Browser View 继续运行。停止无声的录像或直播，选择麦克风后重新开始。"
  - q: "推流自行停止了"
    a: "上传中断时会显示重连提示。摄像头画面中断一分钟后直播会结束。意外结束时警告会留在屏幕上。"
  - q: "应用崩溃后，YouTube 直播结束了吗？"
    a: "登录 YouTube 后，开始或重新连接时，CommaView 会等待 YouTube 确认直播状态。自动停止已关闭。如果应用崩溃，请在 YouTube Studio 中结束仍在进行的直播。使用密钥时以您的设置为准。"
related: [live-view, browser-view, live-copy]
blogPost: commaview-0-0-165-go-live-send-to-commaview
---

## 保留每次直播的副本

[按直播画质自动保存 MP4 副本](/zh-cn/guides/live-copy#直播时)

## 推流中包含什么、不包含什么

- **包含：** 道路及其上绘制的行车画面，以及 **车内摄像头** 开启时的车内摄像头画面。
- **不包含：** Live View 的控件、详细信息和消息。导航地图只有在“设置”提供并开启 **在推流中显示地图** 时才会出现，而且只有 CommaView 角落里的地图。 [Live View 中的地图](/zh-cn/guides/navigation#live-view-中的地图)
- 录制和直播互不影响：您可以同时录制和推流同一段行程。

## 安全

请在停车时设置并开始直播，之后就不要再操作。行驶中请勿操作 CommaView：按照 openpilot 的要求，眼睛看路，双手握住方向盘。观看的人都能看到您开到了哪里。
