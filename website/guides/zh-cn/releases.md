---
title: "CommaView 的版本发布方式"
description: "CommaView 应用和您 comma 上的运行环境是如何发布的：先是 Alpha，然后是 Beta；来自 Google Play 和 TestFlight 的更新、匹配的运行环境，以及等到挂入 P 挡才进行的更新。"
topic: account
order: 2
kind: reference
lede: "请先更新 CommaView。只有在应用提示有更新时，才需要更新 comma 的运行环境。"
updated: 2026-12-26
steps:
  - id: version
    title: "查看您使用的版本"
    body: |
      打开设置 › **关于**，查看已安装的版本。在 Android 上，版本号下方会显示 **已是最新版本** 或可用的更新。
    screen: support-about
    pins:
      - target: version
        text: "应用的版本。"
      - target: up-to-date
        text: "**已是最新版本**，或为您准备好的新版本。"
  - id: app-update
    title: "从应用商店更新应用"
    body: |
      在 Android 上，当首页顶部或 **关于** 中出现 **更新** 时，点按该按钮并按 Google Play 的提示操作。在 iPhone 或 iPad 上，打开 TestFlight 并安装可用的最新版 CommaView。 在较窄的屏幕上，更新按钮可能只显示图标。

      如果从我们的网站安装的旧版 Android 应用提示有最后一次更新，请按提示转到 Google Play。已添加的 comma、设置和录像都会保留。
  - id: runtime
    title: "在首页查看运行环境更新"
    body: |
      如果首页显示 **运行环境更新已就绪**，请先确认[准备工作](/zh-cn/guides/update-runtime)已完成，再[查看更新详情](/zh-cn/guides/update-runtime#step-open)。
related: [update-runtime, uninstall, setup]
---

## 先 Alpha，后 Beta

- 每个版本会先以一系列 Alpha 版发给少数测试人员。
- 某个 Alpha 版表现稳定后，它就成为该版本的 Beta 版，发给所有受邀用户。
- Google Play 和 TestFlight 会为您提供适合您的版本：[my.commaview.com](https://my.commaview.com) 会显示从哪里获取。 [首次安装 CommaView](/zh-cn/guides/setup#step-get-the-app)

## 签名与匹配

- 来自 Google Play 或 TestFlight 的每个应用都是经过签名的正式构建，绝不是调试构建。
- 每个应用版本都会指明与它一起测试过的运行环境，应用会在您的 comma 上安装的正是那一个。
- 旧版应用绝不会被提供未经它测试的运行环境。如果 comma 的运行环境比应用所安装的更新，应用会如实说明：请更新 CommaView，然后重试。

## 安全地更新您的 comma

- [排队中的更新](/zh-cn/guides/update-runtime#step-queued) · [重启 comma](/zh-cn/guides/update-runtime#step-reboot)
- 您可以随时在设备设置中移除运行环境：[移除 CommaView](/zh-cn/guides/uninstall)。

## 从哪里得到消息

- 有新版本就绪时，应用会通知您。
- [新功能](/whats-new) 列出了每一项变化。
- 有重要变化时我们会发电子邮件给您，您也可以随时从应用中发送反馈（设置 › **支持与诊断**）。
