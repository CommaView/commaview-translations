---
title: "不用家里的 Wi‑Fi，在车上连接"
description: "在车上让手机和 comma 连接同一个网络：手机热点、comma 的热点或车载屏幕的热点，以及 CommaView 连接不到 comma 时该怎么办。"
topic: start
order: 3
kind: walkthrough
lede: "Live View 通过本地网络直接从 comma 传到您的手机，不经过互联网。CommaView 不在乎是谁的网络：手机和 comma 只要在同一个网络中就行。在车上，通常是热点。"
parked: true
updated: 2026-12-26
needs:
  - title: "已设置好 CommaView"
    text: "您的 comma 已与这部手机配对。还没有？[设置 CommaView](/zh-cn/guides/setup)。"
  - title: "车辆已通电"
    text: "车辆熄火时 comma 会进入休眠。请让车辆通电并挂入 P 挡。"
howItWorks:
  - title: "您的 comma"
    text: "在它所在的网络中提供 Live View 和录像。"
    edge: "同一个热点"
  - title: "您的手机"
    text: "切换网络后无需重新配对。"
steps:
  - id: network
    title: "让手机和 comma 连接同一个网络"
    body: |
      选择适合您车辆的方式：随车辆启动而自动开启的那个通常最省事。让 comma 加入网络要在 comma 自己的屏幕上操作，位置是 **设置 › 网络**。
    tabs:
      - label: "手机热点"
        body: "开启手机热点，并让 comma 加入。同一部手机上的 CommaView 会通过它连接 comma，comma 也会通过它上网。"
      - label: "comma 的热点"
        body: "开启 comma 的热点（openpilot 称之为网络共享：在 comma four 上是 **设置 › 网络 › 启用 WiFi 热点**；在 comma 3X 上是 **设置 › 网络 › 高级 › 启用 WiFi 热点**），然后在手机的 Wi‑Fi 设置中加入。comma 的热点无法上网。"
      - label: "车载屏幕的热点"
        body: "如果 AI 盒子或车机可以共享热点（许多带 SIM 卡的设备都可以），请开启热点，让 comma 加入；如果您也用手机，也让手机加入。[车载屏幕](/zh-cn/guides/car-screens) 有更多说明。"
  - id: home
    title: "打开 CommaView"
    body: |
      comma 在新网络中响应后，首页会显示它 **已连接**：CommaView 会自行找到它，即使地址变了也一样。

      仍然离线？请[检查连接](/zh-cn/guides/comma-not-found#step-home)。如果其他 VPN 阻止访问本地网络，请暂停该 VPN 后重试。
  - id: live-view
    title: "打开 Live View"
    body: |
      在首页点按 **打开 Live View**。

      [Live View 控制项](/zh-cn/guides/live-view#step-open) · [没有画面？](/zh-cn/guides/comma-not-found#step-live-view) · [其他提示](/zh-cn/guides/comma-not-found#fixes)
    screen: phone-home
    pins:
      - target: open-live-view
        text: "**打开 Live View**，首页的主按钮。"
  - id: address
    title: "如果还是找不到，请输入它的地址"
    body: |
      如果网络阻止自动发现设备，请[输入 comma 的 IP 地址](/zh-cn/guides/comma-not-found#step-address)。如果热点不允许设备之间相互通信，请换用其他热点。
check: "首页显示您的 comma **已连接**，Live View 播放道路画面，上面画着行驶路径。"
fixes:
  - q: "CommaView 提示需要联网续期"
    a: "Beta 期间，CommaView 会不时续期访问通行证，而 comma 的热点不算联网。请让手机暂时使用移动数据或可以上网的 Wi‑Fi。"
related: [comma-not-found, car-screens, browser-view, setup-troubleshooting]
---
