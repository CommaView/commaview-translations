---
title: "CommaView 0.1.0：Google Play、iPhone 和 iPad 上的 TestFlight，以及您的分支版本设置"
description: "CommaView 0.1.0 把会员迁移到 Google Play，以及 iPhone 和 iPad 上的 TestFlight，向所有人开放分支版本设置，并修复了一直无法处理的录像。"
date: 2026-12-06
slug: commaview-0-1-0-google-play-testflight
tags:
  - google play
  - 分支版本设置
  - iphone
  - 录像
  - 运行环境
heroLabel: "版本说明"
draft: false
---

CommaView 0.1.0 已向 Beta 的所有成员推出。会员现在在 Android 上通过 **Google Play**、在 **iPhone 和 iPad 上通过 TestFlight** 获取 CommaView，并由应用商店保持更新。**您的分支版本设置** 向所有人开放，位于设备设置中，并可在车辆启动时更改，与分支版本自己的画面所允许的一致。它修复了 **一直无法处理的录像**（“invalid source snapshot clock”），它的运行环境也会在开机时等待 openpilot 的视频编码器稳定下来。

它配套运行环境 `v0.0.64-beta`。请先更新 CommaView，然后在应用提示时从应用中更新运行环境，并在应用要求时重启 comma。它包含 0.0.167 以及 0.0.168 Alpha 的全部内容。

随着迁移到应用商店，版本号从 0.0.168 跳到 0.1.0。从现在起，补丁版本（0.1.1、0.1.2）用于修复问题，下一个次版本（0.2.0）会带来新功能。

## Google Play 和 TestFlight

在 [my.commaview.com](https://my.commaview.com) 登录：**Get the app** 会显示您的应用商店链接，即 Android 上的 Google Play 测试，以及 iPhone 和 iPad 上的 TestFlight，并说明每种情况该怎么做。我们的网站不再提供应用下载。

- **在 Android 上**，由 Google Play 安装并更新 CommaView。应用的更新通知仍会出现，并会打开 Google Play。Google Play 通过 Google 账号邀请测试者，因此没有 Google 地址的账号会先看到 **添加 Google 账号**。
- **已经从我们的网站安装过？** 您的应用会从网站提供最后一次更新，并显示 **CommaView 即将迁移到 Google Play**。这是同一个应用：Play 会直接更新它，您的 comma、设置和录像都会保留。
- **在 iPhone 和 iPad 上**，由 TestFlight 安装 CommaView。这是同一个应用，来自同一套共享代码，而且比 Android 版更新：请在 [Discord](https://discord.gg/UuMhz9K8ft) 上或通过“反馈问题”告诉我们缺少什么或哪里不对。
- **两个平台都可以测试。** 某个平台上的会员可以在账号页面申请另一个平台。
- **登录**：每个平台都可以使用 Google、Apple 或电子邮件验证码登录。请在每部手机上使用相同的方式登录：隐藏电子邮箱的 Apple 登录，或电子邮箱与您 Google 账号不同的 Apple ID，会创建一个单独的账号。

[隐私政策](/privacy)（英文）说明了 Google 和 Apple 为了让您加入会获得哪些信息。

## 您的分支版本设置

您的驾驶软件自己的设置位于设备设置中，以它的名称显示：**sunnypilot 设置**、**StarPilot 设置** 等。它们最初向测试者开放，现在已向所有人开启。CommaView 会按分支版本的描述显示它们，comma 会检查每一项更改。

- **车辆启动时也能更改。** 使用运行环境 `v0.0.64-beta` 时，设置不再在车辆启动时锁定：每一项都跟随分支版本自己的画面，在分支版本锁定的地方标注“仅限车辆熄火时”或“仅限 openpilot 关闭时”，其余的会立即生效。
- **等待中的更改。** 车辆暂时无法接受的更改会在 comma 上等待，并在车辆允许时执行，例如在您停好车后。一张卡片会显示正在等待的内容，并提供撤销。
- **先询问的更改。** 涉及驾驶或隐私的更改会打开一个面板，在您确认之前说明它会做什么。
- **备份。** 备份并恢复您的分支版本设置，备份仅保存在您的手机上。
- **大屏幕。** 在平板或车载屏幕上，菜单会留在左侧，旁边是您打开的页面。

CommaView 列出的每个分支版本，其设置都已按这种方式分类。如果您的某个分支版本的表现与它自己的画面不同，请在 [Discord](https://discord.gg/UuMhz9K8ft) 上告诉我们。

## 无法处理的录像

某段录像可能每次都停在“下载中”，并显示“invalid source snapshot clock”，最常见于 comma 重启后第一次行程录制的录像。comma 在其中保存车辆信息时没有带上时间，而应用会因此拒绝整段录像。CommaView 现在可以处理这些录像，包括已经在您 comma 上的那些，运行环境 `v0.0.64-beta` 也不再以这种方式保存它们。

## 更稳定的运行环境

- **开机后的视频。** 在某些开机过程中，openpilot 的视频编码器会在启动几秒后落后，并在本次开机的剩余时间里停止，因此在重启之前，Live View 和 openpilot 自己的录像都没有视频。这种情况最常出现在运行环境更新后的第一次开机。运行环境现在会在开机时等待，直到编码器稳定运行（或 openpilot 处于停车状态，或过了 2 分钟）才启动。我们认为这能解决问题；如果开机后 Live View 是黑屏，请从 设置 › 支持与诊断 发送报告。
- **更稳定的服务。** 无法打开的推流端口不再导致视频桥崩溃，失败的遥测数据连接会单独关闭，而不会连带断开所有观看者，日志轮换也不再丢失轮换期间写入的内容。
- **移除最后一部手机。** 当 comma 的最后一部手机无法移除时，CommaView 现在会得到通知，而不是显示为已移除。
- **openpilot 最新的 staging。** openpilot 的 staging 构建有意去掉了实验模式的设置，因此 CommaView 在那里会隐藏它。

## 0.1.0 的其他改进

- **Android 16。** 应用以 Android 16 为目标版本，这是 Google Play 的要求。
- **回放导出。** 没有 HEVC 编码器的手机会以 H.264 导出，空间已满的手机会提示“可用空间不足”。
- **报告会注明是哪个构建发送的**，以及来自哪个系统，以便我们区分不同的 TestFlight 构建。

## 抢先体验

来自您自己 Mapbox 账号的路线、直播到 X、Twitch、Kick 和 Facebook、FrogPilot 和 KisaPilot 的“仅视频”、制作叠加包以及 Surround，仍通过功能开关向一小部分测试者开放。如果您愿意帮忙测试，请在我们的 [Discord](https://discord.gg/UuMhz9K8ft) 上联系我们，并准备好告诉我们它们在您的行程中表现如何。

## 如何更新

CommaView 目前处于仅限邀请的 Beta 阶段。如果您已加入，请在 [my.commaview.com](https://my.commaview.com) 登录，并按照 **Get the app** 中适用于您手机的步骤操作；从我们网站安装的应用会自动提供最后一次更新，并告诉您该去哪里。然后在应用中更新 comma 的运行环境，并在提示时重启 comma。

## 延伸阅读

- [CommaView 的版本发布方式](/zh-cn/guides/releases)
- [哪些 openpilot 分支版本支持 CommaView](/zh-cn/forks)
- 每个版本的[新功能](/zh-cn/whats-new)

CommaView 是非官方软件，与 comma.ai、Google、Apple 或文中提到的分支版本均无关联。它是 Beta 软件，不是安全系统：切勿让它分散您的驾驶注意力。

Google Play 和 Google Play 徽标是 Google LLC 的商标。TestFlight、iPhone 和 iPad 是 Apple Inc. 的商标。
