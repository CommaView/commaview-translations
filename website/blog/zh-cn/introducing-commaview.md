---
title: "CommaView 介绍：comma 设备的本地摄像头推流"
description: "CommaView 是一款适用于 Android、iPhone 和 iPad 的应用，用于在本地查看 comma 设备的摄像头画面，提供 MICI 风格的叠加图层、运行环境设置、录像和行程回放。"
date: 2026-05-02
updatedDate: 2026-12-13
slug: introducing-commaview
tags:
  - CommaView
  - comma 设备摄像头推流
  - Android 应用
  - openpilot 工具
heroLabel: "产品说明"
draft: false
---

做 CommaView，是因为在本地查看 comma 设备的摄像头，应该是一件像样的产品，而不是一堆粘在 SSH 会话上的脚本。

目标很简单：把您的 Android 设备、iPhone 或 iPad 与您的 comma 配对，在本地推流道路摄像头画面，显示有用的驾驶叠加图层，并让设置过程平淡无奇——这是最好的意义上的平淡。

## 为什么本地优先？

CommaView 并不想做一个云端控制台。应用通过本地连接与您的 comma 设备通信，让核心流程始终贴近硬件。

这很重要：本地优先的 comma 摄像头推流应用可以保持快速、易懂，并顾及隐私。只是想看看自己的设备看到了什么，不应该需要注册账号。

## CommaView 能做什么

当前的 Alpha 版专注于让日常测试少些麻烦的部分：

- 把道路摄像头画面在本地推流到 Android、iPhone 和 iPad
- MICI 风格的路径、车道、状态和驾驶员监控叠加图层
- 为 comma 端的 `commaviewd` 服务提供引导式运行环境设置
- 行程录像和回放导出
- 应用与运行环境的版本配对，让测试者安装相互兼容的版本

## 先做 Android，再到 iPhone 和 iPad

CommaView 从 Android 起步，因为 Android 当时是这套流程最现实的平台：手机、平板、本地网络和适合车内使用的硬件，在这里都容易配合。

从 CommaView 0.1.0 起，同一款应用也可以通过 TestFlight 在 iPhone 和 iPad 上运行，由同一套共享代码构建。

## 接下来

早期测试者的参与将帮助我们打磨安装流程、验证设备兼容性，并在更多车型和 comma 配置上改进实时叠加图层的对齐。

如果想参与，请在首页加入抢先体验名单。随着 CommaView 的成长，我们会在博客上发布版本说明、测试者动态和技术札记。
