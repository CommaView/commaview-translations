---
title: "在平板或车载屏幕上使用 CommaView"
description: "在更大的屏幕上运行 CommaView 的 Live View：Android 车机、连接车辆原厂屏幕的 Android AI 盒子，或支架上的平板。安装、网络、配对和布局。"
topic: screens
order: 3
kind: walkthrough
lede: "comma 3X 和 comma four 的屏幕都很小。CommaView 可以把您 comma 的 Live View 显示在更大的屏幕上：Android 车机、连接车辆原厂屏幕的 Android AI 盒子，或支架上的手机或平板。车载屏幕会运行它自己的一份 CommaView，并与您的 comma 配对。"
parked: true
updated: 2026-12-26
needs:
  - title: "Android 8 或更高版本，或 iPad"
    text: "运行 Android 8 或更高版本、并允许安装应用的车机、AI 盒子、手机或平板。装在支架上的 iPad 或 iPhone 也可以。"
  - title: "您的邀请"
    text: "收到 CommaView 邀请的电子邮箱，用于登录 my.commaview.com 和应用。"
  - title: "手机上的 CommaView"
    text: "最简单的做法：先用手机设置好您的 comma，再配对车载屏幕。[设置 CommaView](/zh-cn/guides/setup)。"
howItWorks:
  - title: "您的 comma"
    text: "通过本地网络发送 Live View，不经过互联网。"
    edge: "热点或 Wi‑Fi"
  - title: "车载屏幕"
    text: "运行自己的 CommaView，并与您的 comma 配对。"
steps:
  - id: install
    title: "选择屏幕"
    body: |
      - **Android 车机。** 运行 Android 8 或更高版本的后装车机：CommaView 可以像在手机上一样安装，行驶中在车载屏幕上运行。
      - **Android “AI 盒子”。** 一台小型 Android 电脑，插到车辆的有线 CarPlay 或 Android Auto 接口上，在那里显示自己的 Android 画面。CommaView 在盒子上运行，而不是在您的手机上。请看[在 Android AI 盒子上运行 CommaView](/zh-cn/guides/ai-box)。
      - **支架上的手机或平板。** 任何 Android 手机或平板、iPhone 或 iPad，装在不挡视线的仪表台或出风口支架上。这是最简单的方式，也是大多数人使用的方式。
      - [在车上的浏览器中显示 Live View](/zh-cn/guides/browser-view)

      **不能使用的方式及原因**

      - **从手机使用 CarPlay 和 Android Auto。** CommaView 不是 CarPlay 或 Android Auto 应用。这些平台不允许手机应用在车辆行驶时显示视频。
      - **把手机投屏到车上。** 不支持通过 CarPlay 或 Android Auto 镜像手机屏幕的适配器。请改用能自行运行 CommaView 的 Android AI 盒子或车机。
      - **Google built-in（Android Automotive）。** 这些车辆只能从自己的 Play 商店安装应用，而那里没有 CommaView。

      [获取应用并登录](/zh-cn/guides/setup#step-get-the-app)

      Android 设备需要安装 Google Play。如果已设置好 comma，完成登录即可。

      Beta 期间，它需要不时联网来续期访问通行证，所以请至少偶尔让它连上可以上网的 Wi‑Fi。
  - id: network
    title: "让它和 comma 连接同一个网络"
    body: |
      Live View 通过本地网络直接从 comma 传到车载屏幕。两者只需在同一个网络中，在车上通常是热点。请选择随车辆启动而自动开启的那个：通常最省事。
    note: "请关闭车载屏幕上的任何 VPN。有些热点会把连接的设备彼此隔开：如果车载屏幕在某个热点上找不到 comma，请换一个试试。更多内容见[在车上连接](/zh-cn/guides/connect-in-the-car#step-network)。"
  - id: pair
    title: "与您的 comma 配对"
    body: |
      如果您的 comma 已经通过手机运行 CommaView，请直接配对车载屏幕，无需重新设置。它会获得自己的密钥。

      [在手机上打开“配对其他手机”](/zh-cn/guides/another-phone#step-device-settings)

      没有摄像头时，请输入 comma 的 IP 地址和 12 位 **邀请码**。可以省略连字符。
  - id: fit
    title: "让画面适合您的屏幕"
    body: |
      在宽屏上，CommaView 会以仪表板的形式排版，导航放在侧边的侧栏中。请把设备的文字大小保持在一眼就能看清的程度：CommaView 会按照在该文字大小下可用的空间来排版。

      Live View 的控件位于驾驶员一侧。设为 **自动** 时，CommaView 会跟随您的 comma 报告的驾驶侧；如需自行设定，请选择 **设置 › 显示 › 驾驶座位置**：**自动**、**左舵** 或 **右舵**。所有画面上的控件都会随之镜像。
    tabs:
      - label: "平板"
        body: "默认布局下，如果空间足够，第一行会并排显示两个小组件，下方的领奖台占满整行。"
      - label: "车机"
        body: "空间足够时，首页会在本周汇总下方显示每天的行驶距离。"
        screen: car-home
        pins:
          - target: home-tab
            text: "**首页**"
          - target: open-live-view
            text: "**打开 Live View**。"
      - label: "通过 AI 盒子"
        body: |
          [让应用避开车辆裁掉的边缘](/zh-cn/guides/ai-box#step-edges)
  - id: live-view
    title: "打开 Live View 并确认可以播放"
    body: |
      车辆通电后，点按 **打开 Live View**。它的控件位于道路画面旁、驾驶员一侧的侧栏中，屏幕较矮时会变得紧凑。
    tabs:
      - label: "平板"
        body: "**详细信息** 会在视频旁的窗格中打开。"
        screen: tablet-live-view
        pins:
          - target: details-pane
            text: "详细信息，在视频旁。"
          - target: record-button
            text: "**录制**。"
          - target: go-live-button
            text: "**直播**。"
      - label: "车机"
        body: "侧栏中有录制、行车画面切换、车内摄像头、详细信息和退出。"
        screen: car-live-view
        pins:
          - target: record-button
            text: "**录制**。"
          - target: onroad-screen-button
            text: "行车画面切换按钮。"
          - target: driver-cam-button
            text: "**车内摄像头**。"
          - target: details
            text: "**详细信息**，在车内摄像头下方。"
          - target: exit
            text: "**退出**。"
  - id: auto
    title: "让它自行打开"
    body: |
      在 **设置 › 显示** 的 **打开 Live View** 下：

      - [连接时打开 Live View](/zh-cn/guides/live-view#step-auto)：车辆通电后，comma 一连接就自行打开 Live View。
      - **此设备启动时打开 CommaView**：适用于随车辆一起重启的车机。会进入休眠的车机可能有自己的开机自启应用列表。
      - **蓝牙连接时打开 CommaView**：在您选择的设备连接时打开，可以是您的车辆，在车机上也可以是您的手机。

      允许 **显示在其他应用的上层** 后，CommaView 就能自行打开；否则会改由通知提示您打开它。

      后两项只在 Android 上有：iOS 不允许应用自行打开。iPad 或 iPhone 在那里提供的是 **用快捷指令打开 Live View** 和 **连接时通知**。
    screen: settings-display-opening-live-view
    pins:
      - target: opening-live-view
        text: "此设备启动时打开 CommaView · 蓝牙连接时打开 CommaView"
check: "车辆通电后，车载屏幕会打开 Live View，推流状态标签显示 **实时**，所有控件都在屏幕边缘以内。"
fixes:
  - q: "车载屏幕和手机可以同时用同一台 comma 吗？"
    a: "可以：分别把它们与 comma 配对。同一时间只有一台能打开 Live View，所以请先在另一台上离开 Live View。Live View 会显示 **Live View 已在另一台设备上打开**，等您在另一台上回到首页后，它就会自行开始。"
  - q: "车载屏幕找不到 comma"
    a: "[查找 comma 的 IP 地址](/zh-cn/guides/comma-not-found#step-address)"
  - q: "更新运行环境后，车载屏幕收不到视频了"
    a: "[先更新 CommaView](/zh-cn/guides/update-runtime#step-app-first) · 宽限期仅适用于已配对的设备，且可能提前结束。 [使用旧版 CommaView 的手机](/zh-cn/guides/another-phone#使用旧版-commaview-的手机)"
related: [ai-box, browser-view, another-phone, connect-in-the-car]
---

## 已测试的硬件

CommaView 团队实际开车用过的车载屏幕。CommaView 应该能在任何 Android 8 或更高版本的设备上运行，但以下是我们检查过的：

| 设备 | 类型 | 我们检查了什么 |
| --- | --- | --- |
| **Doro 车机**（Qualcomm QCM6125，Android 13，1280 × 720） | 车机 | 城市道路行驶中的 Live View（2026 年 10 月）。 |
| **Dasaita 10.2″ 车机**（1280 × 720，装在 2013–2018 款 Toyota RAV4 上；[详情](/blog/android-head-unit-commaview)） | 车机 | 行驶中的 Live View；停车时的录像上传。 |

**帮我们测试。** 每块车载屏幕都不一样。如果您在车机或盒子上运行 CommaView，请[告诉我们效果如何](#告诉我们您的车载屏幕)，我们核实后会把它加到这里。

## 告诉我们您的车载屏幕

请直接从车载屏幕发送给我们，这样报告会带上它的型号和屏幕尺寸：

1. 在车机或盒子上的 CommaView 中，打开 **设置 › 支持与诊断**，点按 **反馈问题或提出建议**。
2. 选择 **想法**，然后开启 **这台设备的诊断数据**（选择“想法”时默认不附带）：它会告诉我们设备的品牌、型号和屏幕尺寸。
3. 在备注中写下您的车型、车机或盒子（品牌和型号）、连接方式（谁的热点，或 Wi‑Fi），以及哪些正常、哪些不正常。然后点按 **发送**。

您发送的内容和我们的回复都可以在 [my.commaview.com](https://my.commaview.com/feedback) 的 Your feedback 中找到。还没加入 Beta，或者应用无法启动？请在 [CommaView Discord](https://discord.gg/UuMhz9K8ft) 告诉我们。

## 安全

- 请在停车时完成安装、配对和布局设置。上路前确认 Live View 可以播放。
- 行驶中请勿操作 CommaView。按照 openpilot 的要求，眼睛看路，双手握住方向盘。
- comma 自己的警报和车辆的仪表始终优先。CommaView 只显示 comma 看到的内容。
- 把手机或平板装在不挡视线、不挡安全气囊的位置，并遵守当地关于车内屏幕的规定。
