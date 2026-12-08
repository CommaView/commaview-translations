---
title: "CommaView 的版本发布方式"
description: "CommaView 应用和您 comma 上的运行环境是如何发布的：先是 Alpha，然后是 Beta；来自 Google Play 和 TestFlight 的更新、匹配的运行环境，以及等到挂入 P 挡才进行的更新。"
topic: account
order: 2
kind: reference
lede: "CommaView 由两部分组成，它们会一起更新：应用，以及您 comma 上的小型运行环境。下面介绍一个版本如何送到您手中，以及更新如何保持安全。"
updated: 2026-12-08
steps:
  - id: version
    title: "查看您使用的版本"
    body: |
      设置 › **关于** 会显示应用的版本，以及它是 **已是最新版本**，还是有可用的更新及其版本号。在 Android 上，CommaView 会向 Google Play 查询是否有新版本，并在新版本就绪时通知您。
    screen: support-about
    pins:
      - target: version
        text: "应用的版本。"
      - target: up-to-date
        text: "**已是最新版本**，或为您准备好的新版本。"
  - id: app-update
    title: "从应用商店更新应用"
    body: |
      CommaView 在 Android 上来自 Google Play，在 iPhone 和 iPad 上来自 TestFlight，由它们安装更新。在 Android 上，当 Google Play 有更新的版本时，首页顶部和 **关于** 中会显示 **更新**，点按后会打开 Google Play 的更新页面。在 iPhone 和 iPad 上，TestFlight 会通知您有新构建并安装它。

      在 2026 年 12 月之前从我们的网站安装过 CommaView？它会提供最后一次更新，把它迁移到 Google Play，并保留您的 comma、设置和录像。
  - id: runtime
    title: "然后更新您 comma 的运行环境"
    body: |
      每个应用版本都会指明与它一起测试过的运行环境。应用更新后，首页会以 **运行环境更新已就绪** 提供那个运行环境。运行环境更新只会从应用中开始，绝不会自行进行。[更新 comma 的运行环境](/zh-cn/guides/update-runtime) 列出了每一步。
    screen: home-runtime-update
    pins:
      - target: update-card
        text: "**运行环境更新**：已安装的和可用的运行环境。"
related: [update-runtime, uninstall, setup]
---

## 先 Alpha，后 Beta

- 每个版本会先以一系列 Alpha 版发给少数测试人员。
- 某个 Alpha 版表现稳定后，它就成为该版本的 Beta 版，发给所有受邀用户。
- Google Play 和 TestFlight 会为您提供适合您的版本：[my.commaview.com](https://my.commaview.com) 会显示从哪里获取。

## 签名与匹配

- 来自 Google Play 或 TestFlight 的每个应用都是经过签名的正式构建，绝不是调试构建。
- 每个应用版本都会指明与它一起测试过的运行环境，应用会在您的 comma 上安装的正是那一个。
- 旧版应用绝不会被提供未经它测试的运行环境。如果 comma 的运行环境比应用所安装的更新，应用会如实说明：请更新 CommaView，然后重试。

## 安全地更新您的 comma

- 运行环境更新从首页或设备设置开始，绝不会自行进行。
- 更新绝不会打断行程。如果车辆正在行驶，安全更新会先安排更新，等车辆挂入 P 挡且 openpilot 未启用时，comma 再进行安装。您不需要熄火。
- 运行环境更新后，comma 需要重启，CommaView 才能再次推流。应用会提示您重启。
- 您可以随时在设备设置中移除运行环境：[移除 CommaView](/zh-cn/guides/uninstall)。

## 从哪里得到消息

- 有新版本就绪时，应用会通知您。
- [新功能](/whats-new) 列出了每一项变化。
- 有重要变化时我们会发电子邮件给您，您也可以随时从应用中发送反馈（设置 › **支持与诊断**）。
