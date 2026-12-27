---
title: "在车上的浏览器中显示 Live View"
description: "Browser View · 手机通过本地 Wi-Fi 将 Live View 传送到兼容的车载浏览器。车上无需安装任何软件。"
topic: screens
order: 2
kind: walkthrough
lede: "手机通过本地 Wi-Fi 将 Live View 传送到兼容的车载浏览器。车上无需安装任何软件。"
parked: true
updated: 2026-12-26
needs:
  - title: "Live View 可以正常使用"
    text: "您的 Android 手机、iPhone 或 iPad 上的 CommaView 已与您的 comma 配对。还没有？[设置 CommaView](/zh-cn/guides/setup)。"
  - title: "车上有浏览器"
    text: "Tesla、其他带网页浏览器的车辆，或车上的平板、笔记本电脑。"
  - title: "同一个网络"
    text: "车辆和 comma 都连接您的手机热点，或三者共同连接的任何网络。"
howItWorks:
  - title: "您的 comma"
    text: "像平时一样把 Live View 发送到您的手机。"
  - title: "您的手机"
    text: "以网页形式提供画面，需要一组八位数代码才能访问。"
    edge: "热点"
  - title: "车上的浏览器"
    text: "打开网页：每秒 20 帧，720p 或 1080p，最多四个浏览器。"
steps:
  - id: hotspot
    title: "同一个网络"
    body: |
      在车辆 Wi-Fi 设置中确认车辆、手机和 comma 连接到同一网络。 [不用家里的 Wi‑Fi，在车上连接](/zh-cn/guides/connect-in-the-car#step-network)
  - id: start
    title: "从 Live View 的“详细信息”中开始 Browser View"
    body: |
      [Live View](/zh-cn/guides/live-view#step-details) → **详细信息** → **Browser View**

      在 **详细信息** 中点按 **Browser View**。阅读弹出面板中的卡片，然后点按底部的 **开始**。
    screen: live-view-browser-view
  - id: vpn
    title: "等待短链接"
    body: |
      等待手机配置本地 HTTPS 证书。展开 **详细信息** 查看直连地址和连接状态。
    screen: live-view-browser-view-on
  - id: open
    title: "在车上的浏览器中输入短链接"
    body: |
      卡片会显示一个带有您八位数代码的短链接，例如 `commaview.app/48291374`。在车上的浏览器中输入它，然后点按 **打开**。只要车辆联网且 CommaView 已登录，网页就会找到您的手机，并通过安全连接打开 Live View。
    warn: "**车上没有网络？** 短链接需要联网。请改用手机自己的地址：见[车上没有网络](#车上没有网络)。"
    screen: live-view-browser-view-row
  - id: bookmark
    title: "把网页加入书签"
    body: |
      网页的地址保持不变，所以下次车辆联网时，直接打开书签即可，不必再输入短链接。 生成新代码后，旧书签会失效。
check: "确认画面在动，并在 **详细信息** 中查看浏览器数量和帧率。 `Chrome · H.264 over HTTPS via the LAN name · 20 fps`. **停止** 会结束 Browser View。"
fixes:
  - q: "显示“正在等待车上的浏览器”，但什么都打不开"
    a: "在车辆 Wi-Fi 设置中确认车辆、手机和 comma 连接到同一网络。 [不用家里的 Wi‑Fi，在车上连接](/zh-cn/guides/connect-in-the-car#step-network)"
  - q: "“开启这部手机的热点”"
    a: "手机既没有连接 Wi‑Fi，也没有开启可与车辆共享的热点。两者中任一项开启后，5 秒内就会显示地址。"
  - q: "出现无法跳过的警告"
    a: "请在车辆联网时使用短链接，或使用基本画质（[车上没有网络](#车上没有网络)）。"
  - q: "挂入 D 挡后画面停止"
    a: "车辆可能停止显示画面（`0 fps · hidden`）。请在报告中注明车型和软件版本。 [发送支持数据包](/zh-cn/guides/support-bundle#step-keep-diagnostics)"
related: [car-screens, ai-box, go-live]
blogPost: commaview-0-0-166-languages-browser-view
---

## 车上没有网络

**Browser View** → **详细信息**

只使用手机上显示的地址。HTTPS 可能会显示证书警告。HTTP 提供基础画质，不加密，请仅在可信网络中使用。

## 卡片上的选项

- **Browser View 画质：720p 或 1080p。** 1080p 更清晰，但会占用更多手机和热点资源。在您选择之前为 720p。
- **随 Live View 开始。** 每次打开 Live View 时都会启动 Browser View。手动停止后，它会保持停止，直到 Live View 再次打开。
- **新代码。** 生成新的八位数代码，让别人看到过的地址失效。请在车上打开新地址。
- **车上的控件。** 拖动右下角的菜单即可移动它。Fit 显示完整画面，Fill 可能裁掉边缘。可隐藏或恢复控件，支持时可全屏显示。启用控制后，双击画面即可保存精彩瞬间。 [从 Live View 录制行程](/zh-cn/guides/record#step-recording)
- **车内摄像头画面**：当 Live View 的 **车内摄像头** 开启时，车上也会显示。

## 运行期间

- **在 Android 上，手机锁屏后 Browser View 仍会继续运行**，切换到其他应用时也一样。它的通知会显示“正在 Browser View 中显示 Live View”，通知中的 **停止** 可结束它。
- **在 iPhone 和 iPad 上，CommaView 在屏幕上时 Browser View 才会运行。** 要让它在手机锁屏或切换到其他应用时继续运行，请在 设置 › 直播 中开启 **熄屏时继续运行**：Browser View 运行期间，CommaView 会使用手机的位置信息。
- **离开 Live View 就会结束它**，就像会结束直播和实时副本一样。
- Browser View 始终静音。新直播或实时副本可使用所选[麦克风](/zh-cn/guides/go-live#step-choices)。[如果没有声音](/zh-cn/guides/go-live#fixes)，请保持 Browser View 打开，开启声音后重新开始该直播或复制。

## 隐私与安全

- 画面只会发送到连接您手机热点或 Wi‑Fi、并且持有代码的浏览器。绝不经过移动数据，也绝不经过 CommaView 的服务器。
- 同一台设备在一分钟内输错十次代码，就会被拒绝访问一分钟，已在观看的设备不受影响。
- Browser View 运行期间，您的手机会把它的代码、端口以及热点或 Wi‑Fi 的私有地址发送给 CommaView 的账号服务，好让短链接找到您的手机。持有代码的人都能看到这些信息以及您手机的 `commaview.app` 名称，时间为 Browser View 运行期间，以及意外停止后最多 2 小时；没有您手机的热点或 Wi‑Fi，这些信息打不开任何东西。它们会在 Browser View 最后一次运行 30 天后删除。您手机的 `commaview.app` 名称及其最新证书的日期会一直保留，直到您的账号删除。证书是公开的，因此这个名称会保留在证书透明度（Certificate Transparency）日志中；它不会透露任何关于您、您的车辆或 comma 的信息。详情请见[隐私政策](/privacy)。

## 常见问题

**我需要 AI 盒子或新车机吗？** 不需要。Browser View 使用车上已有的浏览器。如果您的车辆配备的是 CarPlay 或 Android Auto，[Android AI 盒子](/blog/android-ai-box-commaview)可以直接在车载屏幕上运行 CommaView。 [在 Android AI 盒子上运行 CommaView](/zh-cn/guides/ai-box)

**会用到我的移动数据吗？** 画面不会：它通过热点从手机传到车上。短链接的网页以及车辆自己使用热点时会用到。

## 安全

请在停车时设置好 Browser View，之后就不要再操作。行驶中请勿操作 CommaView：按照 openpilot 的要求，眼睛看路，双手握住方向盘。comma 自己的警报和车辆的仪表始终优先。CommaView 只显示 comma 看到的内容。
